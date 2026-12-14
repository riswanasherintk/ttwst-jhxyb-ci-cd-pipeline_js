# Counter Service – CI/CD Pipeline

## Project name
Counter Service

## Project description
This project demonstrates a Continuous Integration and Continuous Deployment (CI/CD) workflow for a JavaScript/Node.js counter API service. The application uses Express.js and is validated with automated linting and unit tests before deployment.

## Technology stack
- JavaScript and Node.js
- Express.js
- ESLint for code quality checks
- Jest for unit testing
- GitHub Actions for continuous integration
- Tekton for pipeline task orchestration
- Red Hat OpenShift for pipeline execution and application deployment

## CI workflow
The GitHub Actions workflow installs project dependencies, runs ESLint, and executes the Jest unit test suite with coverage.

## Tekton tasks
The Tekton task definitions include workspace cleanup and Jest unit-test execution. The project labs also contain the pipeline, persistent-volume-claim, image-build, and deployment examples used throughout the course.

## Run locally
```bash
npm ci
npm run lint
npm test -- --coverage
npm start
``

## Repository structure
- `.github/workflows/workflow.yml` – GitHub Actions CI workflow
- `.tekton/tasks.yml` – Tekton cleanup and Jest tasks
- `service/` – Express application source
- `tests/` – Jest tests
- `labs/` – Course lab manifests and exercises
