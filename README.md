<h1 align="center">Forage Cloud Computing Job Simulation</h1>
<p align="center"><b>Learning exercise · Git, GitHub Actions and cloud-hosted automation</b></p>
<p align="center"><a href="https://git-scm.com/docs"><img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/></a> <a href="https://docs.github.com/en/actions"><img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/></a> <a href="https://ubuntu.com/"><img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu"/></a> <a href="https://github.com/shayantanghosh-dev/forage-cloud-computing/actions/workflows/first-workflow.yml"><img src="https://github.com/shayantanghosh-dev/forage-cloud-computing/actions/workflows/first-workflow.yml/badge.svg" alt="Workflow"/></a></p>
<p align="center"><a href="#what-is-implemented">Workflow</a> · <a href="#reproduce">Reproduce</a> · <a href="#scope">Scope</a></p>

This repository documents a virtual job simulation, not employment or a production cloud service.

## What is implemented

- [Workflow](.github/workflows/first-workflow.yml) runs on pushes to main or manual dispatch.
- A GitHub-hosted Ubuntu runner checks out the repository and prints explicitly configured project and repository metadata.
- Workflow output provides a basic demonstration of CI-style automation and environment variables.

## Reproduce

1. Open the repository's [Actions tab](../../actions).
2. Select **My First GitHub Actions Workflow** and run it manually, or push a commit to main.
3. Inspect the job log and status. Do not add secrets or dump all environment variables.

## Scope

No deployment or cloud database is required. This exercise focuses on version control and workflow execution; it is not a complete infrastructure architecture or production deployment pipeline.

Maintained by [Shayantan Ghosh](https://github.com/shayantanghosh-dev).
