# FastAPI CI/CD Pipeline

A containerized FastAPI application with an automated CI/CD pipeline powered by GitHub Actions and Docker.

This project demonstrates how to validate Python code, run automated tests, perform security checks, build multi-platform Docker images, and publish container images to GitHub Container Registry (GHCR).

## Project Overview

The application provides two simple API endpoints:

- `/health` — returns the application health status.
- `/calculate` — adds two integer values and returns the result.

A GitHub Actions workflow automates code quality checks, testing, security analysis, multi-platform image builds, container smoke tests, and image publishing.

## Technologies

| Technology | Purpose |
|---|---|
| Python 3.12 | Application language |
| FastAPI | Web API framework |
| Uvicorn | ASGI application server |
| Pytest | Automated testing |
| pytest-cov | Test coverage measurement |
| Ruff | Linting and formatting checks |
| Bandit | Python security analysis |
| pip-audit | Dependency vulnerability auditing |
| Docker | Application containerization |
| Docker Buildx | Multi-platform image builds |
| QEMU | ARM64 emulation in the CI environment |
| GitHub Actions | CI/CD automation |
| GitHub Container Registry | Container image storage |

## Project Structure

```text
fastapi-ci-cd-pipeline/
├── .github/
│   └── workflows/
│       └── ci.yml
├── app/
│   └── main.py
├── tests/
│   └── test_main.py
├── .dockerignore
├── .gitattributes
├── .gitignore
├── Dockerfile
├── README.md
├── requirements.txt
└── requirements_dev.txt
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Returns `{"status": "healthy"}` |
| GET | `/calculate?a=10&b=20` | Returns `{"result": 30}` |

Interactive API documentation is available at `/docs` when the application is running.

## Running Locally

### 1. Create a virtual environment

```bash
python -m venv .venv
```

### 2. Activate the environment

Windows CMD:

```cmd
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -r requirements_dev.txt
```

### 4. Start the application

```bash
uvicorn app.main:app --reload
```

The application will be available at:

- API: http://127.0.0.1:8000
- Interactive documentation: http://127.0.0.1:8000/docs

## Running Tests and Quality Checks

Run the following commands from the project root.

### Automated tests and coverage

```bash
python -m pytest tests/ --verbose --cov=app --cov-report=term-missing
```

The CI workflow enforces a minimum test coverage threshold of 80%.

### Code quality

```bash
ruff check .
ruff format --check .
```

### Security analysis

```bash
bandit -r app/
```

### Dependency vulnerability audit

```bash
pip-audit -r requirements.txt
```

The dependency audit command checks the application dependencies listed in `requirements.txt`.

## CI/CD Pipeline

The workflow is defined in:

`.github/workflows/ci.yml`

It automates the following stages:

1. **Checkout:** Retrieves the repository source code.
2. **Python Setup:** Configures Python 3.12.
3. **Dependency Installation:** Installs application and development dependencies.
4. **Linting:** Runs Ruff checks.
5. **Formatting:** Verifies code formatting with Ruff.
6. **Testing:** Runs Pytest and checks test coverage.
7. **Security Analysis:** Runs Bandit against the application code.
8. **Dependency Auditing:** Runs pip-audit against application dependencies.
9. **Image Metadata:** Defines the container image name and commit-based tag.
10. **QEMU Setup:** Enables ARM64 emulation.
11. **Buildx Setup:** Configures Docker Buildx.
12. **Multi-Architecture Builds:** Builds separate AMD64 and ARM64 images.
13. **Container Smoke Tests:** Checks that the application can be imported from each architecture-specific image.
14. **Registry Login:** Authenticates with GHCR for eligible publishing runs.
15. **Image Publishing:** Pushes architecture-specific images to GHCR.
16. **Manifest Creation:** Creates a multi-platform image manifest.
17. **Manifest Verification:** Inspects the published image manifest.
18. **Cleanup:** Logs out of GHCR.

### Workflow Triggers

The workflow supports:

- Pushes to the `main` branch.
- Pull requests targeting `main` when opened or updated.
- Manual execution through `workflow_dispatch`.

Image publishing is restricted to eligible runs on `main`. Pull request runs execute the validation and build stages but do not publish images.

## Docker

Build the application image:

```bash
docker build -t fastapi-ci-cd-pipeline .
```

Run the container:

```bash
docker run --rm -p 8000:8000 fastapi-ci-cd-pipeline
```

Then visit:

- http://127.0.0.1:8000/health
- http://127.0.0.1:8000/docs

## Multi-Platform Support

The CI workflow builds images for:

- `linux/amd64`
- `linux/arm64`

Docker Buildx is used to build the architecture-specific images. The workflow then publishes a multi-platform manifest so Docker can select the appropriate image for the target architecture.

### Image Tags

The workflow publishes:

- A commit-specific tag based on the Git commit SHA.
- Architecture-specific tags ending in `-amd64` and `-arm64`.
- The `latest` tag.

The `latest` tag tracks the most recent eligible publication from the `main` branch. It does not represent a separately managed semantic-version release.

## Security and Quality

The pipeline includes several validation layers:

- Ruff for linting and formatting checks.
- Pytest for automated application tests.
- Coverage reporting with an 80% minimum threshold in CI.
- Bandit for static Python security analysis.
- pip-audit for known vulnerabilities in application dependencies.
- Container smoke tests for both supported architectures.

These checks improve confidence in the application but do not guarantee that the application is free of defects or security vulnerabilities.

## Current Limitations and Future Improvements

The project is an educational CI/CD implementation. Some additional hardening steps could improve it further:

- Pin GitHub Actions to full commit SHAs.
- Pin Python dependencies to specific versions and maintain a lock file.
- Pin the Docker base image by digest.
- Separate image publishing into a dedicated job with narrower permissions.
- Add full HTTP integration tests against running containers.
- Add image vulnerability scanning.
- Add release-based version tags.

These are potential improvements and should not be considered implemented features of the current workflow.

## Learning Objectives

This project provides practical experience with:

- Building a Python API using FastAPI.
- Writing and running automated tests.
- Measuring test coverage.
- Applying code quality and security checks.
- Designing GitHub Actions workflows.
- Containerizing Python applications with Docker.
- Building AMD64 and ARM64 images.
- Using QEMU and Docker Buildx.
- Publishing multi-platform images to GHCR.
- Understanding CI/CD workflow conditions and permissions.

## Project Status

This project is an educational engineering project demonstrating a working CI/CD workflow for a containerized FastAPI application.