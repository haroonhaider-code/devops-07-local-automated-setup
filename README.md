# 07 — Automated Local Setup

[← All 17 DevOps projects](https://github.com/haroonhaider-code/devops-projects)

Set up a fresh laptop or VM for DevOps work with one repeatable script,
so the local environment matches what the pipeline and servers expect.
This is the first topic of the series: gain confidence locally before
touching real servers.

## Files

- `setup.sh` — checks and installs the base toolchain (Git, Java,
  Maven, Docker, kubectl, Ansible) on Ubuntu/Debian.
- `Makefile` — short commands for the daily local workflow.

## Prerequisites

- Ubuntu or Debian (the script checks before installing anything)
- Sudo access for the install step

## How it works

1. Run `./setup.sh --check` to see what is already installed.
2. Run `./setup.sh` to install only the missing tools.
3. Run `make verify` to print every tool version in one place.

The script is idempotent: running it twice changes nothing the second
time. Versions are printed at the end so a broken install is visible
immediately, not during a build.

## What I learned

- "Works on my machine" usually means versions differ. Printing and
  pinning versions locally removes a whole class of pipeline failures.
- A setup script is documentation that cannot go stale silently,
  because it fails loudly when a step breaks.
- Keep the local setup small. Tools you install "just in case" become
  tools you have to maintain.

## About this project

This is a hands-on learning build by **Haroon Haider** (Network &
Infrastructure Engineer @ FAST NUCES), created by following the
[techntricks/mdevops-projects](https://github.com/techntricks/mdevops-projects)
project series, with my own starter code, notes, and configuration written
from scratch. It is one of 17 projects in the
[DevOps Projects index](https://github.com/haroonhaider-code/devops-projects).

Replace every placeholder (account IDs, image names, domains, key pairs,
hostnames) with your own lab values before running anything. No real
credentials are stored in this repository.

[Portfolio](https://haroonhaider.cv/) ·
[LinkedIn](https://www.linkedin.com/in/haroonhaider-it) ·
[GitHub](https://github.com/haroonhaider-code)
