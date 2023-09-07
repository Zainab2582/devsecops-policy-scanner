![Project Banner](docs/images/readme-banner.svg)

# DevSecOps Policy Scanner

A Python security policy scanning project for checking infrastructure and application configuration against reusable policy files.

## Project Type

Backend/API and CLI security tool

## Tech Stack

- Python
- CLI tooling
- Docker
- pytest
- YAML policies
- MkDocs

## Key Features

- Policy-driven scanning code under src/
- Reusable YAML security policies
- Docker and docker-compose support
- pytest test suite and Makefile automation
- Documentation and contribution files for a more complete open-source style project

## Folder Structure

- src/ - scanner, policy engine, CLI, and reporting code
- policies/ - security policy definitions
- tests/ - pytest test suite
- docs/ - user and policy documentation
- Dockerfile and docker-compose.yml - container workflow

## Installation

- python -m venv .venv
- On Windows: .venv\Scripts\Activate.ps1
- On macOS/Linux: source .venv/bin/activate
- pip install -r requirements.txt or pip install -e .

## Run Command

- Check pyproject.toml and Makefile for the preferred CLI entry points.
- pytest can be used to run the test suite.

## Build Command

docker build -t devsecops-policy-scanner .

## Usage

Use this repository as a focused project workspace. Start with the files listed in the folder structure section, then follow any project-specific notes in nested README files or configuration files.

## Screenshots

No verified screenshots are included yet. Add real application or notebook screenshots under `docs/images/` when available.

## Deployment Notes

Run locally, in CI, or as a containerized scanner. Configure policies and targets carefully before using in automation.

## Credits and Attribution

The README banner is an original local SVG created for this repository at `docs/images/readme-banner.svg`. No external image assets were used.

## Disclaimer

Security scanner results should be reviewed by a human before remediation decisions are made.

