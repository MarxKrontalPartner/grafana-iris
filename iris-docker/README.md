# IRIS

IRIS is a customized build of [Grafana](https://github.com/grafana/grafana) **v11.0.1**.

This repository is a fork of `grafana/grafana`. The branch `iris` is based on the tag `v11.0.1`. All IRIS-specific changes are in this folder (`iris-docker/`); the Grafana source code is unchanged.

## Changes compared to Grafana

The Docker image is built on top of the official image `grafana/grafana:11.0.1` and applies the following changes:

| Change | File(s) |
|---|---|
| Custom favicon | `img/fav32.png` |
| Custom logo | `img/iris_icon.svg` |
| Custom alert e-mail template | `email/ng_alert_notification.html` |
| Browser tab title changed from "Grafana" to "iris" | `Dockerfile` (`sed` on the frontend build) |
| Additional package `libstdc++` | `Dockerfile` |

## Build

Requirements: [Docker](https://docs.docker.com/get-docker/)

```bash
git clone https://github.com/MarxKrontalPartner/grafana-iris.git
cd grafana-iris
git checkout iris
docker build -t iris:11.0.1 iris-docker/
```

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
