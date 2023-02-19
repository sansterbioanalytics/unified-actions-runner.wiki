# Unified Actions Runner

This repository provides the necessary code to build and self-host Docker images that can be used for development and automated testing using self-hosted GitHub Actions Runners. This project is built on the shoulders of [myoung34/docker-github-actions-runner](https://github.com/myoung34/docker-github-actions-runner), which maintains the core Actions Runner configuration.

## Deployment

### Required `.env` variables for CLI deployment

Create a file called `.env` and ensure that these values are set before running 
```
RUNNER_NAME_PREFIX
ACCESS_TOKEN
RUNNER_WORKDIR
RUNNER_GROUP
RUNNER_SCOPE
DISABLE_AUTO_UPDATE
ORG_NAME
```