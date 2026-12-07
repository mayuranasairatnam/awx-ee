# AWX Execution Environments

This repository contains two Ansible Execution Environments (EEs) for AWX. Both are based on CentOS Stream 10 and built with Ansible Builder.

| Execution environment | Purpose | GitHub Container Registry image |
| --- | --- | --- |
| [Automation EE](automation_ee/execution-environment.yml) | Network automation with Fortinet, network and AWX collections | `ghcr.io/mayuranasairatnam/automation-ee` |
| [Browser EE](browser_ee/execution-environment.yml) | Test environment with Google Chrome, Selenium and WebDriver Manager | `ghcr.io/mayuranasairatnam/browser-ee` |

## Build locally

You need Python, Ansible Builder 3.x and a running Docker installation. For example, install Ansible Builder in a Python virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install 'ansible-builder>=3,<4'
```

Then build each image from its directory:

```bash
cd automation_ee
ansible-builder build --container-runtime docker --tag automation-ee:local
cd ../browser_ee
ansible-builder build --container-runtime docker --tag browser-ee:local
```

Ansible Builder automatically creates the build context and Dockerfile in the respective `context` directory.

## Publishing

The [CI workflow](.github/workflows/ci.yml) builds both execution environments for pushes and pull requests to `main` and can also be run manually. It does not publish images.

The [GitHub Actions workflow](.github/workflows/publish-ee.yml) builds and publishes both images on branch pushes. It can also be started manually for a branch under **Actions → Build and publish execution environments → Run workflow**. It authenticates to GHCR using the automatically provided `GITHUB_TOKEN` with the `packages: write` permission.

Each successfully published image receives a tag containing the full commit SHA. Builds from the default branch also receive the `latest` tag; builds from other branches receive a sanitized `branch-<name>` tag. Branch names that normalize to the same tag share that tag. The two EEs are published independently. The image namespace changes accordingly if the repository is forked or has a different owner.

The [release workflow](.github/workflows/release.yml) builds and publishes both images when a GitHub release or pre-release is published. The image tag matches the release tag, for example `v1.0.0`. Release tags must be valid Docker tags; `latest`, tags starting with `branch-` and 40-character lowercase hexadecimal commit SHA tags are reserved. The release workflow does not update `latest`.

## Use in AWX

After a successful workflow run, add an image under **Execution Environments** in AWX using its full address and a tag, for example `ghcr.io/mayuranasairatnam/automation-ee:latest` and assign it to a job template. AWX also needs suitable registry credentials for a private GHCR package. A SHA tag refers to a specific published build.
