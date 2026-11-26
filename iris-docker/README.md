# IRIS

IRIS is a customized build of [Grafana](https://github.com/grafana/grafana) **v11.0.1**.

This repository is a fork of `grafana/grafana`. The branch `iris` is based on the tag `v11.0.1`. IRIS-specific Docker customizations are in this folder (`iris-docker/`). A few changes are made directly in the Grafana source code (see below).

## Changes compared to Grafana

### Source code

| Change | File(s) |
|---|---|
| GitHub link to this repository in the top bar | `public/app/core/components/AppChrome/TopBar/TopSearchBar.tsx` |
| Fixes so the Grafana `Dockerfile` builds from source (missing `pkg/build/wire`, `project.json`, `nx.json`, `LICENSE`) | `Dockerfile` (repository root) |

### Docker image

The IRIS image is built on top of a base image compiled from this fork (`iris-grafana-base:11.0.1`) and applies the following changes:

| Change | File(s) |
|---|---|
| Custom favicon | `img/fav32.png` |
| Custom logo | `img/iris_icon.svg` |
| Custom alert e-mail template | `email/ng_alert_notification.html` |
| Browser tab title changed from "Grafana" to "iris" | `Dockerfile` (`sed` on the frontend build) |
| Additional package `libstdc++` | `Dockerfile` |

## Build

Requirements: [Docker](https://docs.docker.com/get-docker/) with at least 8 GB of memory available to Docker.

The build has two steps. The official image `grafana/grafana:11.0.1` does not contain the source code changes of this fork, so Grafana has to be compiled from source first.

```bash
git clone https://github.com/MarxKrontalPartner/grafana-iris.git
cd grafana-iris
git checkout iris

# Step 1: build the Grafana base image from source (takes ~15+ minutes on the first run)
docker build --build-arg BINGO=false -t iris-grafana-base:11.0.1 .

# Step 2: build the IRIS image on top of it
docker build -t iris:11.0.1 iris-docker/
```

### Troubleshooting

- **`bingo@latest ... requires go >= 1.24.9`**: The Grafana `Dockerfile` installs the latest version of the tool [bingo](https://github.com/bwplotka/bingo), which no longer supports the Go version used by Grafana v11.0.1 (Go 1.21). Pass `--build-arg BINGO=false` to skip this step (see step 1).
- **`pull access denied for iris-grafana-base`** in step 2: Step 1 has not been run yet, or the image tag does not match.
- **`port is already allocated`** when starting: Port 3000 is in use. Use another host port, e.g. `-p 3001:3000`.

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

## License

IRIS is based on Grafana, which is licensed under the [GNU Affero General Public License v3.0](../LICENSE) (AGPL-3.0). IRIS is distributed under the same license.

The IRIS name and logo files in `img/` are not covered by the AGPL-3.0 license and may not be used without permission.

Grafana is a trademark of Grafana Labs. IRIS is not affiliated with or endorsed by Grafana Labs.
