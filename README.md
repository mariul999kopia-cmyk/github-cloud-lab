# GitHub Cloud Lab

This repository contains hands-on exercises for learning GitHub as a cloud platform.

## Contents

- `hello.py` — A simple Python greeting and farewell script
- `src/` — Calculator module for CI tests
- `tests/` — pytest test suite for the calculator
- `webapp/` — Flask web application for Docker and Compose
- `k8s/` — Kubernetes manifests for Minikube deployment
- `.github/workflows/` — GitHub Actions workflows for CI/CD

## Running the hello script

```bash
python hello.py
```

## Running tests

```bash
pip install -r requirements.txt
python -m pytest tests/ -v
```

## Docker Compose

```bash
docker compose up -d --build
```

Then open `http://localhost:5000`.
