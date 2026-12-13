# Agent Guide

## Repository overview

This repository contains Linux dotfiles and utility scripts, organized as GNU
Stow packages:

- `bash/` contains `.bashrc` and files loaded from `.bash.d/`.
- `git/` contains Git configuration.
- `scripts/` contains user commands installed under `.local/bin/`.
- `install/` contains standalone setup scripts; these files are not Stow packages.
- `deploy.sh` Stows the `bash`, `scripts`, and `git` packages into the home
  directory by default. An optional first argument selects a different target.

The project has been tested on Ubuntu Server 24.04. Avoid assuming that
distribution-specific commands or package managers work elsewhere.

## Making changes

- Keep changes focused and follow existing Bash conventions. Shell scripts use
  Bash and generally enable `set -euo pipefail`.
- Keep private credentials and machine-specific settings outside the
  repository. Interactive Bash can load
  `~/.config/dotfiles/env.sh`; Git configuration can include
  `~/.gitconfig.local`.
- Treat `deploy.sh` as a system-changing operation: it creates symlinks in its
  target directory and can fail when files already exist. Do not run it unless
  deployment is explicitly needed.
- Review install scripts before running them. For example,
  `install/install-uv.sh` downloads and executes the `uv` installer.

## Validation

Use the repository's pre-commit hooks for changes:

```bash
uvx pre-commit run --all-files
```

For a focused check, pass changed paths:

```bash
uvx pre-commit run --files path/to/file
```

Shell scripts are checked by ShellCheck through pre-commit. Markdown is checked
with markdownlint. There is no separate test suite configured in the
repository.
