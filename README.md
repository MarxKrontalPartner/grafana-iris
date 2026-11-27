![Grafana Logo (Light)](docs/logo-horizontal.png#gh-light-mode-only)
![Grafana Logo (Dark)](docs/logo-horizontal-dark.png#gh-dark-mode-only)

The open-source platform for monitoring and observability

[![License](https://img.shields.io/github/license/grafana/grafana)](LICENSE)
[![Drone](https://drone.grafana.net/api/badges/grafana/grafana/status.svg)](https://drone.grafana.net/grafana/grafana)
[![Go Report Card](https://goreportcard.com/badge/github.com/grafana/grafana)](https://goreportcard.com/report/github.com/grafana/grafana)

Grafana allows you to query, visualize, alert on and understand your metrics no matter where they are stored. Create, explore, and share dashboards with your team and foster a data-driven culture:

- **Visualizations:** Fast and flexible client side graphs with a multitude of options. Panel plugins offer many different ways to visualize metrics and logs.
- **Dynamic Dashboards:** Create dynamic & reusable dashboards with template variables that appear as dropdowns at the top of the dashboard.
- **Explore Metrics:** Explore your data through ad-hoc queries and dynamic drilldown. Split view and compare different time ranges, queries and data sources side by side.
- **Explore Logs:** Experience the magic of switching from metrics to logs with preserved label filters. Quickly search through all your logs or streaming them live.
- **Alerting:** Visually define alert rules for your most important metrics. Grafana will continuously evaluate and send notifications to systems like Slack, PagerDuty, VictorOps, OpsGenie.
- **Mixed Data Sources:** Mix different data sources in the same graph! You can specify a data source on a per-query basis. This works for even custom datasources.

## Get started

- [Get Grafana](https://grafana.com/get)
- [Installation guides](https://grafana.com/docs/grafana/latest/setup-grafana/installation/)

Unsure if Grafana is for you? Watch Grafana in action on [play.grafana.org](https://play.grafana.org/)!

## Documentation

The Grafana documentation is available at [grafana.com/docs](https://grafana.com/docs/).

## Contributing

If you're interested in contributing to the Grafana project:

- Start by reading the [Contributing guide](https://github.com/grafana/grafana/blob/HEAD/CONTRIBUTING.md).
- Learn how to set up your local environment, in our [Developer guide](https://github.com/grafana/grafana/blob/HEAD/contribute/developer-guide.md).
- Explore our [beginner-friendly issues](https://github.com/grafana/grafana/issues?q=is%3Aopen+is%3Aissue+label%3A%22beginner+friendly%22).
- Look through our [style guide and Storybook](https://developers.grafana.com/ui/latest/index.html).

## Get involved

- Follow [@grafana on Twitter](https://twitter.com/grafana/).
- Read and subscribe to the [Grafana blog](https://grafana.com/blog/).
- If you have a specific question, check out our [discussion forums](https://community.grafana.com/).
- For general discussions, join us on the [official Slack](https://slack.grafana.com) team.

This project is tested with [BrowserStack](https://www.browserstack.com/)

## License

Grafana is distributed under [AGPL-3.0-only](LICENSE). For Apache-2.0 exceptions, see [LICENSING.md](https://github.com/grafana/grafana/blob/HEAD/LICENSING.md).



---

# IRIS

> **Note:** This section is specific to the IRIS fork and is not part of the original Grafana README.

IRIS is a customized build of [Grafana](https://github.com/grafana/grafana) **v11.0.1**.

This repository is a fork of `grafana/grafana`. The branch `iris` is based on the tag `v11.0.1`. IRIS assets (logo, favicon, e-mail template) are in `iris-docker/`.

## Changes compared to Grafana

### Source code

| Change | File(s) |
|---|---|
| GitHub link to this repository in the top bar | `public/app/core/components/AppChrome/TopBar/TopSearchBar.tsx` |
| Browser tab and login title changed from "Grafana" to "Iris" | `public/app/core/components/Branding/Branding.tsx` |

### Docker image

| Change | File(s) |
|---|---|
| Custom favicon | `iris-docker/img/fav32.png` |
| Custom logo | `iris-docker/img/iris_icon.svg` |
| Custom alert e-mail template | `iris-docker/email/ng_alert_notification.html` |
| Additional package `libstdc++` (required for remote sessions with VS Code) | `Dockerfile` |
| Fixes so the `Dockerfile` builds from source (missing `pkg/build/wire`, `project.json`, `nx.json`, `LICENSE`; `BINGO=false`) | `Dockerfile` |

## Build

The official image `grafana/grafana:11.0.1` does not contain the source code changes of this fork, so Grafana is compiled from source.

```bash
git clone https://github.com/MarxKrontalPartner/grafana-iris.git
cd grafana-iris
git checkout iris

# Takes ~15+ minutes on the first run
docker build -t iris:11.0.1 .
```

### Plugin image (optional)

`plugin/Dockerfile` builds on top of `iris:11.0.1` and copies the compiled plugin from `plugin/dist/` into the image.

```bash
docker build -t <registry>/iris/grafana:<tag> plugin/
docker push <registry>/iris/grafana:<tag>
```

### Troubleshooting

- **`bingo@latest ... requires go >= 1.24.9`**: The tool [bingo](https://github.com/bwplotka/bingo) no longer supports the Go version used by Grafana v11.0.1 (Go 1.21). The `Dockerfile` therefore sets `BINGO=false` by default; the required Go tools are built by the `Makefile` instead.

## Run

```bash
docker run -d -p 3000:3000 --name iris iris:11.0.1
```

Open <http://localhost:3000>. The default login is `admin` / `admin` (you will be asked to change the password).

## Configuration

IRIS uses the default Grafana configuration. Settings can be overridden with environment variables in the format `GF_<SECTION>_<KEY>`, for example:

```bash
docker run -d -p 3000:3000 \
  -e GF_SERVER_ROOT_URL=https://iris.example.com \
  -e GF_USERS_DEFAULT_THEME=light \
  iris:11.0.1
```

See the [Grafana configuration documentation](https://grafana.com/docs/grafana/latest/setup-grafana/configure-grafana/) for all options.

## IRIS License

IRIS is based on Grafana, which is licensed under the [GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0). IRIS is distributed under the same license.

The IRIS name and logo files in `iris-docker/img/` are not covered by the AGPL-3.0 license and may not be used without permission.

Grafana is a trademark of Grafana Labs. IRIS is not affiliated with or endorsed by Grafana Labs.

