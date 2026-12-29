# Worre

![Worre Logo](../../logos/worre.svg)

## Overview

Worre is a Windows dashboard for Azure DevOps Services. It shows the last deployment recorded for each selected pipeline and environment, alongside builds waiting for approval. Developers can use it free, including at work.

## Key Features

- Compare deployment history across pipelines and environments.
- See which build is waiting for approval.
- Explore the dashboard with offline sample data.

## Getting Started

On Windows x64, [install the desktop preview](https://worre.dev/download/windows). On Ubuntu 24.04 or Debian 12 x64, [install the CLI](https://worre.dev/docs/cli/#install-on-ubuntu-or-debian) and run `worre-cli`. Choose a project you can access that uses YAML deployment jobs targeting Azure DevOps Environments. To check a real release, compare the latest completed deployment in Azure DevOps with the corresponding cell in Worre.

## Resources

- [Official website](https://worre.dev/)
- [Setup guide](https://worre.dev/docs/)
- [Walk through one deployment](https://github.com/binair-io/worre-packages/blob/main/deployment-check.md)
