# Cisco Security Cloud Control Firewall Manager (SCCFM) DevKit

![CI](https://github.com/CiscoDevNet/sccfm-devkit/actions/workflows/ci.yml/badge.svg)

A Python toolkit for working with Cisco Security Cloud Control Firewall Manager (SCCFM). It ships the `sccfm-cli` command line tool, an interactive menu version of the same tool, a reusable `cisco_sccfm_core` Python library, and an Ansible collection. The shared SCCFM logic lives in `cisco_sccfm_core`, so the CLI, scripts, and collection all talk to the same software development kit (SDK) integration.

**Documentation:** [Generated CLI and Ansible reference](https://ciscodevnet.github.io/sccfm-devkit/)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Table of Contents

- [What is in the repository](#what-is-in-the-repository)
- [Prerequisites](#prerequisites)
- [Getting started from a source checkout](#getting-started-from-a-source-checkout)
- [Installing the CLI](#installing-the-cli)
- [Commands](#commands)
- [Python library](#python-library)
- [Ansible collection](#ansible-collection)
- [Development](#development)
- [Troubleshooting](#troubleshooting)
- [License](#license)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## What is in the repository

| Path | Contents |
|------|----------|
| `cisco_sccfm_cli/` | The `sccfm-cli` and `sccfm-cli-interactive` commands. Each command is a subclass of `BaseCommand` and is registered in `cisco_sccfm_cli/cli.py`. |
| `cisco_sccfm_core/` | The Python automation library used by the CLI and the collection. |
| `sccfm-ansible/` | The `cisco.sccfm` Ansible collection source, including its inventory plugin and examples. |
| `cisco_sccfm_scripts/` | Environment setup and activation scripts for contributors. |
| `devtools/` | Development helper package installed with the project dependencies. |
| `docs/` | Documentation sources and generated reference output. |
| `tests/` | Test suite run by pytest. |

## Prerequisites

- Git, and a POSIX shell (Linux or macOS) or an equivalent shell on Windows.
- Python 3.12 or newer, below 4.0. This is the range declared in `pyproject.toml`.
- Network access to your SCCFM tenant.
- An SCCFM API token and the region your tenant lives in. You need both before `sccfm-cli configure` can do anything useful.

## Getting started from a source checkout

```bash
cisco_sccfm_scripts/setup_environment.sh   # installs pyenv, Python, and Poetry dependencies
source cisco_sccfm_scripts/activate.sh     # activates the project virtualenv
sccfm-cli --help                           # the main SCCFM CLI
sccfm-cli-interactive                      # interactive menu for profiles and commands
```

The setup script keeps the project runtime and its dependencies isolated from your system Python. If an existing `.venv/` directory was created by an older version of the script, remove it once and rerun the setup script.

## Installing the CLI

Contributors normally use the source checkout described above. End users can install the published package named `cisco-sccfm-devkit` on PyPI (the Python package index). `pipx` keeps the tool in its own environment while putting `sccfm-cli` and `sccfm-cli-interactive` on your `PATH`:

```bash
pipx install cisco-sccfm-devkit
```

Installing into a virtual environment with `pip` also works:

```bash
python -m pip install cisco-sccfm-devkit
```

Both need Python 3.12 or newer, below 4.0. See [INSTALL.md](INSTALL.md) for installation options and shell completion.

## Commands

Run `sccfm-cli --help`, or the `--help` of any subcommand, for the current list of options. The published [CLI reference](https://ciscodevnet.github.io/sccfm-devkit/) is generated from the same help output.

- `sccfm-cli configure`: Stores an SCCFM region and API token in a profile file so later commands can reuse them. The token is read from `SCCFM_API_TOKEN` or from a hidden prompt. Passing the token as a command line option still works for compatibility, but it can end up in shell history and in the process list.
- `sccfm-cli status`: Shows the current profile and SCCFM connectivity as Rich tables.
- `sccfm-cli inventory devices list`: Lists device inventory, with pagination and optional name filtering.
- `sccfm-cli inventory manager list`: Lists manager inventory with the same filters.
- `sccfm-cli inventory devices asa change-boot-image`: Changes the configured boot image for an ASA (Adaptive Security Appliance) so it applies on the next reload. The image has to already exist on the device; the command does not upload a file or reboot. ASA disk listing commands can help you find a likely image path first.

Select a profile with the global option, for example `sccfm-cli --profile lab status`.

By default the configuration is stored in `~/.sccfm-cli/config.json`. On POSIX systems the CLI requires mode `0700` on `~/.sccfm-cli` and `0600` on the file. Read-only commands fail without changing metadata when those modes are unsafe; `sccfm-cli configure` repairs them while updating a profile. Custom configuration files must also use mode `0600`, but the CLI does not change an existing custom parent directory. On Windows, keep the configuration in your user profile and rely on the filesystem's per-user access control list (ACL).

`sccfm-cli-interactive` gives you shortcuts to configure or manage profiles and to find and run `sccfm-cli` commands.

From an activated source checkout, generated CLI reference docs can be previewed locally:

```bash
generate-cli-docs
generate-cli-man-docs
```

Markdown output is written under `docs/cli/` and man pages (manual pages for the `man` command) under `docs/man/man1/`. To install the man pages for local `man sccfm-cli` lookup:

```bash
install-cli-man-docs
```

See [docs/README.md](docs/README.md) for generation details.

## Python library

Installing the `cisco-sccfm-devkit` package also exposes `cisco_sccfm_core`, a Python library that wraps the `scc-firewall-manager-sdk` dependency.

```python
from cisco_sccfm_core import InventoryService
from cisco_sccfm_core.services import ProfileService

profile = ProfileService().load("default")
if profile is None:
    raise RuntimeError("Configure the default profile with sccfm-cli configure")

inventory = InventoryService(profile)
devices = inventory.get_devices(limit=10, offset=0, query=None)
```

The package root exports the supported service classes and response models through `cisco_sccfm_core.__all__`. Modules outside that list may change between releases.

## Ansible collection

### Install Ansible

Ansible is a separate install. On macOS, `brew install ansible` works and includes `ansible-galaxy`; check with `ansible-galaxy --version`. On other platforms, install Ansible with the method your environment uses, for example `python -m pip install "ansible-core"`.

### Build and install the collection

From an activated source checkout, build the collection and then install the artifact that was just built:

```bash
build-ansible-collection
ansible-galaxy collection install \
  "dist/cisco-sccfm-$(poetry version --short).tar.gz" --force
```

### Configure profiles

Run `sccfm-cli-interactive` and select **configure-profile**. Ansible modules and the inventory plugin read the same named SCCFM profile, so you do not duplicate the region or API token in environment variables, playbooks, or Ansible Vault. Keep Ansible Vault for playbook-specific secrets such as managed-device passwords.

### Use it

Ansible finds its default collection install directory automatically. For a custom install, pass `--collections-path <root>` to `ansible-galaxy` and set `ANSIBLE_COLLECTIONS_PATH` to the same root. Point IDEs and `MYPYPATH` at the installed root as needed; the raw `sccfm-ansible` source directory does not provide the `ansible_collections/cisco/sccfm` package layout.

Point Ansible at an inventory file that uses the plugin, for example:

```bash
ansible-inventory -i sccfm-ansible/examples/inventory.sccfm.yml --graph
```

The inventory plugin consumes its API token only during refresh and never exports it as a host or group variable. Avoid inventory output modes that render vars when your own `group_vars` or `host_vars` contain secrets.

A starter playbook is in `sccfm-ansible/examples/show_devices.yml`; it runs against the SCCFM devices discovered by the inventory plugin.

From an activated source checkout, generate Ansible reference docs with `generate-ansible-docs`; see [docs/README.md](docs/README.md) for details.

## Development

Common development tasks are available through the repository-only interactive menu:

```bash
source cisco_sccfm_scripts/activate.sh
sccfm-devkit
```

This presents a selector with the following tasks:

| Task | Description |
|------|-------------|
| **configure-profile** | Create or replace an SCCFM profile |
| **manage-profiles** | Update or remove SCCFM profiles |
| **run-cli** | Find and run an `sccfm-cli` command interactively |
| **import-legacy-vault** | Copy profiles from the former vault token store without modifying it (source only) |
| **run-ansible** | Select and run an example playbook |
| **build-collection** | Build the cisco.sccfm Ansible collection tarball |
| **generate-ansible-docs** | Generate Ansible reference docs from ansible-doc output |
| **generate-cli-docs** | Generate CLI reference docs from Click help output |
| **generate-cli-man-docs** | Generate CLI man pages from Click metadata |
| **install-cli-man-docs** | Install generated CLI man pages for local man lookup |
| **setup-env** | Bootstrap environment (pyenv, venv, Poetry deps) |
| **test** | Run the test suite (pytest), with optional filter and verbose output |
| **run-e2e** | Run Ansible end to end (e2e) tests against a real SCCFM tenant |
| **lint** | Run black + isort + mypy |
| **format** | Auto-format code with black + isort |

After a task completes you are returned to the menu; select **Exit** when done.

The underlying tools are also available directly:

```bash
source cisco_sccfm_scripts/activate.sh
pytest
mypy cisco_sccfm_cli
black .
```

The CLI is built on Click (a command line argument library) with `click-option-group`, and uses Rich for terminal output. `pytest`, `coverage`, `mypy`, `black`, `isort`, and `pre-commit` cover testing and formatting.

To add a command, add a file under `cisco_sccfm_cli/commands/`, subclass `BaseCommand`, and register it in `cisco_sccfm_cli/cli.py`. SDK integrations live in `cisco_sccfm_core/` so external dependencies stay in one place for both the CLI and Ansible.

See [CONTRIBUTING.md](CONTRIBUTING.md) for commit guidelines (Commitizen) and contribution expectations. The setup script also installs a local `git cz` alias that runs `./cisco_sccfm_scripts/cz.sh commit`, so you can use `git cz` for conventional commits with visible pre-commit output.

## Troubleshooting

### Tests fail with "No such command" errors

If tests fail with messages like `Usage: group inventory devices asa [OPTIONS] COMMAND [ARGS]...` instead of executing commands, you likely have stale Python bytecode caches.

```bash
source cisco_sccfm_scripts/activate.sh
poetry install   # reinstall the package in editable mode
find . -type d -name "__pycache__" -exec rm -rf {} +   # clear bytecode caches
pytest
```

When you change command structure or add commands, `__pycache__` directories can keep old `.pyc` files that do not match your source, so tests run against the cached version. Reinstall and clear caches after changing command registrations.

## License

Distributed under the Apache 2.0 License. See [LICENSE](LICENSE) for more information.
