# IRIS: Änderungen am Grafana-Quellcode (persönliche Notizen)

Alle Änderungen am Grafana-v11.0.1-Quellcode im Branch `iris`.
Reine Docker-Anpassungen (Logo, Favicon, E-Mail-Template, Tab-Titel) stehen in [README.md](README.md).

## 1. GitHub-Link in der oberen Leiste

Rechts in der oberen Leiste: GitHub-Icon + Text (Standard: `grafana-iris`), öffnet das Repo in neuem Tab.

Konfigurierbar in `grafana.ini`:

```ini
[iris]
# Leer = Link wird nicht angezeigt
github_url = https://github.com/MarxKrontalPartner/grafana-iris/tree/iris
# Leer = nur Icon
github_label = grafana-iris
```

Oder per Umgebungsvariable (Muster `GF_<SECTION>_<KEY>`):

```bash
docker run -d -p 3000:3000 \
  -e GF_IRIS_GITHUB_URL=https://github.com/MarxKrontalPartner/grafana-iris \
  -e GF_IRIS_GITHUB_LABEL=grafana-iris \
  iris:11.0.1
```

### Weg einer Einstellung durch Grafana

```text
grafana.ini / GF_* Env
   │  (Backend liest beim Start)
   ▼
pkg/setting/setting.go          → Go-Struct Cfg
   │
   ▼
pkg/api/frontendsettings.go     → füllt DTO (dtos/frontend_settings.go)
   │  (als JSON "bootData" in die HTML-Seite eingebettet)
   ▼
packages/grafana-runtime/src/config.ts  → Objekt `config` im Browser
   │
   ▼
TopSearchBar.tsx                → liest config.irisGithubUrl
```

Vorlage war die vorhandene Einstellung `[news] news_feed_enabled` → `config.newsFeedEnabled`.

### Wofür die Dateien in Grafana da sind

| Datei | Zweck in Grafana |
| --- | --- |
| `conf/defaults.ini` | Standardwerte **aller** Einstellungen. Wird immer zuerst geladen. Nicht für eigene Anpassungen gedacht, im Fork aber der Ort für neue Standardwerte. |
| `conf/sample.ini` | Vorlage/Doku für `custom.ini` bzw. `grafana.ini`. Alles auskommentiert (`;`), zeigt Nutzern welche Optionen es gibt. Hat keine Wirkung. |
| `pkg/setting/setting.go` | Backend-Konfiguration: Liest die ini-Dateien + `GF_*`-Umgebungsvariablen und speichert alles im Go-Struct `Cfg`. Der Rest des Backends greift nur auf `Cfg` zu. |
| `pkg/api/dtos/frontend_settings.go` | DTO (Data Transfer Object): Definiert, **welche** Einstellungen ans Frontend gehen und unter welchem JSON-Namen (`json:"..."`). Nur was hier steht, sieht der Browser. Schützt davor, versehentlich interne Werte (z. B. Secrets) zu leaken. |
| `pkg/api/frontendsettings.go` | Füllt das DTO mit Werten aus `Cfg`. Das Ergebnis wird beim Laden der Seite als `window.grafanaBootData.settings` eingebettet. |
| `packages/grafana-runtime/src/config.ts` | Frontend-Gegenstück: Klasse `GrafanaBootConfig`, liest `grafanaBootData` und stellt alles als `config` bereit. Hier stehen TS-Typ + Standardwert jedes Felds. |
| `public/app/core/components/AppChrome/TopBar/TopSearchBar.tsx` | React-Komponente der oberen Leiste (Logo, Suche, Hilfe, Profil). |

**Namenskonventionen:** ini `snake_case` (`github_url`) → Go `PascalCase` (`IrisGithubURL`) → JSON/TS `camelCase` (`irisGithubUrl`).

### Was genau geändert wurde

| Datei | Stelle | Änderung |
| --- | --- | --- |
| `conf/defaults.ini` | nach Sektion `[news]` | Neue Sektion `[iris]` mit `github_url` und `github_label` |
| `conf/sample.ini` | nach Sektion `[news]` | Gleiche Sektion, auskommentiert |
| `pkg/setting/setting.go` | Struct `Cfg`, nach `NewsFeedEnabled` | Felder `IrisGithubURL`, `IrisGithubLabel` |
| `pkg/setting/setting.go` | nach `cfg.NewsFeedEnabled = ...` | Beide Werte aus `[iris]` lesen (`valueAsString`) |
| `pkg/api/dtos/frontend_settings.go` | nach `QueryHistoryEnabled` | Felder mit JSON-Namen `irisGithubUrl`, `irisGithubLabel` |
| `pkg/api/frontendsettings.go` | nach `QueryHistoryEnabled:` | Werte aus `Cfg` ins DTO übernehmen |
| `packages/grafana-runtime/src/config.ts` | nach `newsFeedEnabled` | Felder `irisGithubUrl`, `irisGithubLabel` (Standard `''`) |
| `public/app/core/components/AppChrome/TopBar/TopSearchBar.tsx` | nach `homeUrl` + rechte `TopSearchBarSection` | Config lesen, `LinkButton` rendern (`icon="github"`, `size="sm"`) |

### Verhalten und Sicherheit

- Button nur sichtbar, wenn `github_url` gesetzt ist.
- URL läuft durch `textUtil.sanitizeUrl` → blockiert z. B. `javascript:`-URLs (XSS).
- `target="_blank"` + `rel="noopener noreferrer"`:
  - `noopener`: neue Seite bekommt keinen Zugriff auf `window.opener` (Reverse Tabnabbing).
  - `noreferrer`: interne Grafana-URL wird nicht als `Referer` an GitHub geschickt.
- `aria-label="GitHub"` nur, wenn kein Text angezeigt wird. Sonst nutzt der Screenreader den sichtbaren Text (WCAG 2.5.3 „Label in Name").
- `packages/grafana-data/src/types/config.ts` (Interface `GrafanaConfig`) bewusst **nicht** geändert: Neue Pflichtfelder würden Mocks/Tests brechen, die das Interface nachbauen.

## 2. Fixes am Grafana-`Dockerfile` (Hauptordner)

Das Original-Dockerfile von v11.0.1 baut nicht ohne Weiteres aus dem Quellcode (Grafana baut offizielle Images mit eigener CI).

| Änderung | Grund / Fehlermeldung ohne Fix |
| --- | --- |
| `COPY pkg/build/wire/go.* pkg/build/wire/` vor `RUN go mod download` | Modul steht in `go.work`: `cannot load module pkg/build/wire listed in go.work file` |
| `project.json` + `nx.json` in erstes `COPY` der `js-builder`-Stufe | Ohne sie wählt `nx exec` das falsche Projekt: `Cannot find module .../grafana-plugin-configs/scripts/webpack/webpack.prod.js` |
| `LICENSE` in dasselbe `COPY` | Plugin-Builds kopieren die `LICENSE`: `unable to locate '/tmp/grafana/LICENSE' glob` |

Zusätzlich beim Bauen `--build-arg BINGO=false`: Das Dockerfile installiert `bingo@latest`, das braucht inzwischen Go ≥ 1.24.9, das Build-Image hat Go 1.21.10.

## 3. IRIS-Docker-Image

| Datei | Änderung |
| --- | --- |
| `iris-docker/Dockerfile` | `FROM grafana/grafana:11.0.1` → `FROM iris-grafana-base:11.0.1` (offizielles Image enthält keine Code-Änderungen) |
| `iris-docker/README.md` | Zwei-Schritt-Build, Liste der Code-Änderungen, Troubleshooting |

## Testen

```bash
# 1. Basis-Image (Hauptordner des Repos)
docker build --build-arg BINGO=false -t iris-grafana-base:11.0.1 .

# 2. IRIS-Image
docker build -t iris:11.0.1 iris-docker/

# 3. Starten und Label prüfen
docker run -d -p 3000:3000 -e GF_IRIS_GITHUB_LABEL=test --name iris iris:11.0.1
```

Erwartet: „test" neben dem GitHub-Icon auf <http://localhost:3000>. Mit `-e GF_IRIS_GITHUB_URL=` (leer) verschwindet der Link.

## Offen / Ideen

- `ARG BASE_IMAGE` in `iris-docker/Dockerfile`, damit lokal und in CI unterschiedliche Basis-Images möglich sind.
- Abschnitt zu `GF_IRIS_GITHUB_*` in `iris-docker/README.md`.
- Tab-Titel statt per `sed` direkt im Code ändern.
- Mittelfristig Update auf neuere Grafana-Version (11.0.1 hat bekannte Sicherheitslücken).
