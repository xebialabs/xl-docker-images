# xl-docker-images

Docker images for the Digital.ai DevOps Platform products. Dockerfiles are generated from Jinja2 templates by `applejack` and committed per product version.

## Layout

- `applejack.py`, `applejack/` – Python (click) CLI: `render` generates Dockerfiles, `build` downloads the product ZIP, builds (and optionally pushes) images. Product definitions: `applejack/conf/products/*.yml` (xl-release, xl-deploy, xl-client, deploy-task-engine, central-configuration).
- `templates/dockerfiles/` – Jinja2 templates (shared `*.j2`, per OS: ubuntu, redhat, rhel, centos, debian-slim, amazonlinux; plus per-product dirs); `templates/resources/` – files copied into images.
- `xl-release/`, `xl-deploy/`, `xl-client/`, `deploy-task-engine/`, `central-configuration/` – generated output, one dir per version (e.g. `xl-release/25.3/<os>/Dockerfile[.slim]`). Do not hand-edit; change templates/config and re-render.
- `build-image.sh` – wrapper around applejack (Nexus or local ZIP).
- `Jenkinsfile` – CI pipeline (parameters: product, version, branch, targetOs, releaseType, registry, pushImages, skipTests).
- `documentation/` – Docusaurus 3 sources; `docs/` – built site (published via GitHub Pages at https://xebialabs.github.io/xl-docker-images/), produced by `docBuild`.
- `openshift/`, `docker-compose-example/`, `copy_docker_images.sh` – extras/examples.
- `Pipfile` – Python 3.12 deps; `build.gradle.kts`, `gradle.properties` – Gradle used for docs (Node 24, Yarn 1.22.22).

## Build / test

- Setup: `pipenv install` (Python 3.12, Docker required).
- Render: `python applejack.py render --product xl-release --xl-version 25.3.0 [--commit]`
- Build: `python applejack.py build --product xl-deploy --xl-version 25.3.0 --download-source dist|nexus|localm2|zip [--zipfile F] [--target-os ubuntu] [--push] [--use-cache]`
- Script: `RELEASE_EXPLICIT=<ver> NEXUS_USERNAME=.. NEXUS_PASSWORD=.. ./build-image.sh <product> [local.zip]`; optional `TARGET_OS`, `JAVA_VERSION(S)` (21, 25), `DOCKER_HUB_REPOSITORY`. Use `-h` for help.
- Docs: `cd documentation && yarn install --frozen-lockfile && yarn start|build`, or `./gradlew docBuild` (rebuilds `docs/`).

## Branches

- `master` = next (27.1). Release branches are plain versions with no suffix: `26.3`, `26.1`, older ones likewise (`25.3`, ...).
- Jenkins builds from the `branch` parameter (default `master`).

## Conventions / gotchas

- Edit templates or `applejack/conf`, then re-render; generated Dockerfiles are committed (for final releases).
- Each OS yields a normal and a `.slim` Dockerfile; xl-client is alpine only.
- Nexus credentials come from env/Jenkins; never commit them.
- `docs/` is generated output; edit `documentation/` instead.
