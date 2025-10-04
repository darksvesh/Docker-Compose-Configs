# Docker Compose Stack

This repository contains a **docker-compose** setup for running a set of self-hosted services.
Currently included:

* Frigate – NVR with real-time object detection for cameras
* Jenkins – CI/CD automation server
* Gitea – Lightweight self-hosted Git service
* MariaDB – Relational database for services

Additional services will be added over time as the stack evolves.

## Features

* Unified orchestration with Docker Compose
* Persistent volumes for data
* Customizable networking between services
* Easy service scaling and extension

## Usage

### Prerequisites

* Docker & Docker Compose installed
* Adequate system resources (CPU/RAM/storage) depending on enabled services

### Running

```bash
docker-compose up -d
```

```


