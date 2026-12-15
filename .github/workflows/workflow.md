# GitHub Actions CI

The `CI` workflow in [`ci.yml`](ci.yml) checks that the project can be installed and built.

## When it runs

The workflow runs automatically on every push and pull request. You can also start it manually with the `workflow_dispatch` trigger.

## What it does

The `validate` job runs on `ubuntu-latest` and:

1. Checks out the repository.
2. Sets up Node.js 22 and enables npm dependency caching.
3. Installs dependencies with `npm ci`.
4. Runs `npm run build`.

The workflow does not deploy the application or run lint checks.

## Workflow chart

```mermaid
flowchart TD
    A[Push or pull request] --> C[GitHub Actions starts CI]
    B[Manual run from Actions tab] --> C
    C --> D[Ubuntu runner]
    D --> E[Check out repository]
    E --> F[Set up Node.js 22 and npm cache]
    F --> G[Install dependencies: npm ci]
    G --> H{Install succeeds?}
    H -- No --> X[CI fails]
    H -- Yes --> I[Build: npm run build]
    I --> J{Build succeeds?}
    J -- Yes --> K[CI passes]
    J -- No --> X
```

## Viewing or rerunning a run

Open the repository's **Actions** tab, select **CI**, then choose **Run workflow**. Select the branch and confirm to start a manual run. To repeat a completed run, open it and choose **Re-run jobs**.

## Running the checks locally

Run these commands from the repository root:

```sh
npm ci
npm run build
```
