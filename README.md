<h1>Angular CI/CD Practice</h1>

A training project for practicing a CI/CD pipeline with GitHub Actions. The application itself is a basic Angular app (generated with Angular CLI 18.2.8). The focus of the project is the automation around it: checking, testing and packaging the app into a Docker image on every change.

## What the pipeline does

The workflow is defined in [`.github/workflows`](.github/workflows) and runs on every push and pull request to `main`.

1. **Test job**
   - Checks out the code and sets up Node.js 20
   - Installs dependencies with `npm ci`
   - Runs linting (ESLint) when a lint script is configured
   - Installs the browser needed for testing and runs the unit tests
2. **Build job** (runs only if the tests pass)
   - Sets up Docker Buildx
   - Builds the container image from the `Dockerfile` (the app is served with nginx)
   - On pushes to `main`, logs in to GitHub Container Registry (`ghcr.io`) and pushes the image tagged with the commit SHA and `latest`
   - On pull requests the image is built but not pushed
3. **Deploy job** (disabled)
   - Deployment to Azure Web App was practiced using a student Azure subscription that has since expired
   - The deploy job is kept in the workflow file as a commented-out block to document the practice

## Tech stack

- Angular 18 / TypeScript
- Karma for unit tests
- ESLint and Prettier for code quality and formatting
- Docker and nginx for packaging and serving the app
- GitHub Actions for CI/CD
- GitHub Container Registry for storing the image

## Running locally

Install dependencies:

```bash
npm ci
```

Start the development server and open `http://localhost:4200/`:

```bash
ng serve
```

Run the unit tests:

```bash
ng test
```

Build the project (output goes to `dist/`):

```bash
ng build
```

## Running with Docker

Build the image:

```bash
docker build -t angular-cicd-practice .
```

Run the container and open `http://localhost:8080/`:

```bash
docker run -p 8080:80 angular-cicd-practice
```

## Notes

- The workflow logs in to GitHub Container Registry using the built-in `GITHUB_TOKEN`, so no personal access token needs to be stored for this step. If a personal access token is used instead, it is stored as a repository secret and never committed to the code.
- This is a learning project, not a production application.
