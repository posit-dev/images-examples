# Extending Posit container images

Posit product images are published in two variants:

- **Standard** (`std`): Includes pre-installed versions of Python, R, and Quarto
- **Minimal** (`min`): A lightweight base image without pre-installed languages, intended to be extended

Product images are available on [Docker Hub](https://hub.docker.com/u/posit):

- [`posit/connect`](https://hub.docker.com/r/posit/connect): [Posit Connect](https://github.com/posit-dev/images-connect)
- [`posit/connect-content`](https://hub.docker.com/r/posit/connect-content): [Posit Connect content runtime](https://github.com/posit-dev/images-connect)
- [`posit/package-manager`](https://hub.docker.com/r/posit/package-manager): [Posit Package Manager](https://github.com/posit-dev/images-package-manager)
- [`posit/workbench`](https://hub.docker.com/r/posit/workbench): [Posit Workbench](https://github.com/posit-dev/images-workbench)
- [`posit/workbench-session`](https://hub.docker.com/r/posit/workbench-session): [Posit Workbench session runtime](https://github.com/posit-dev/images-workbench)

To upgrade, change the version in your `FROM` line and rebuild. See [Rebuild and OS policy](https://github.com/posit-dev/images#rebuild-and-os-policy).

## Built with Bakery

These use [Bakery](../bakery/) to template and manage image definitions, typically across several Posit products or several versions at once. The rendered Containerfiles are committed alongside the templates, so a build does not require Bakery: `docker build` against the rendered file works the same way the static examples do.

| Path | Example |
|:-----|:--------|
| [posit-team](./posit-team/) | Manage a fleet of customized Workbench, Connect, and Package Manager images with shared R and Python pins |

## Static image definitions

Examples are organized by product. Within each product folder, a `README.md` explains which image to customize for different goals.

| Path | Base product | Example |
|:-----|:-------------|:--------|
| [common/ca-certificates](./common/ca-certificates/) | Any | Add a custom CA certificate to the system trust store |
| [connect/server/quarto](./connect/server/quarto/) | Posit Connect | Install Quarto and TinyTeX on a minimal product image |
| [workbench/server/config](./workbench/server/config/) | Posit Workbench | Change Workbench server configuration |
| [workbench/server/pro-drivers](./workbench/server/pro-drivers/) | Posit Workbench | Install the Posit Pro Drivers (ODBC drivers) on a minimal product image |
| [workbench/server/vs-code-extensions](./workbench/server/vs-code-extensions/) | Posit Workbench (Standard) | Pre-install a list of VS Code extensions |
| [workbench/session/r-python-packages](./workbench/session/r-python-packages/) | Posit Workbench | Install R and Python packages in session images |
| [workbench/session/system-dependencies](./workbench/session/system-dependencies/) | Posit Workbench | Install system dependencies needed by session packages |
| [workbench/session-init](./workbench/session-init/) | Posit Workbench | Bundle session components into a self-contained session image |
| [common/python](./common/python/) | Any | Install specific versions of Python on a minimal product image<br/>Install a list of Python packages in each Python version |
| [common/R](./common/R/) | Any | Install specific versions of R on a minimal product image<br/>Install a list of R packages in each R version |
| [common/system-dependencies](./common/system-dependencies/) | Any | Install system dependencies required for additional libraries |

To configure a Python package index, use product admin settings rather than baking a `pip.conf` into the image: [Workbench](https://docs.posit.co/ide/server-pro/admin/python/package_installation.html#setting-a-python-package-index-for-sessions) · [Connect](https://docs.posit.co/connect/admin/python/package-management/#python-package-repositories)
