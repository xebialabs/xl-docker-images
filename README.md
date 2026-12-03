# DevOps Platform Docker Images

Dockerfiles and build tooling for the Digital.ai DevOps Platform images: Release (`xl-release`), Deploy (`xl-deploy`), `xl-client`, `deploy-task-engine` and `central-configuration`.

Full documentation can be found by this link: 
[https://xebialabs.github.io/xl-docker-images](https://xebialabs.github.io/xl-docker-images/)

## Layout

- `applejack.py`, `applejack/` – CLI that renders Dockerfiles from templates and builds/pushes images; product config in `applejack/conf/products/`.
- `templates/` – Jinja2 Dockerfile templates and resources.
- `xl-release/`, `xl-deploy/`, `xl-client/`, `deploy-task-engine/` – generated Dockerfiles per product version and OS.
- `documentation/` – Docusaurus sources; `docs/` – built site.
- `Jenkinsfile`, `build-image.sh` – CI and local build wrapper.

## Building

Requires Python 3.12, Docker and `pipenv install`.

```shell
python applejack.py render --product xl-release --xl-version 25.3.0
python applejack.py build --product xl-release --xl-version 25.3.0 --download-source zip --zipfile /path/to/server.zip
# or
RELEASE_EXPLICIT=25.3.0 ./build-image.sh xl-release /path/to/server.zip
```

Docs: `cd documentation && yarn install && yarn start`.

## Branches

`master` is the next version; release branches are plain version numbers (`26.3`, `26.1`, ...).
