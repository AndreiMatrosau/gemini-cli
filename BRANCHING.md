# Branching Strategy

This document defines the branching strategy for this project.

## Branches

*   **`main`**: This branch contains production-ready code. All development code is merged into `main` after it has been thoroughly tested.
*   **`dev`**: This is the primary integration branch for all new features. All feature branches are merged into `dev`.
*   **`feature/*`**: These branches are used for new development work. They are branched from `dev` and merged back into `dev` via Pull Requests.
*   **`release/*`**: These branches are used for preparing a new production release. They are branched from `dev`. When the release is ready, it is merged into `main` and `dev`.
*   **`hotfix/*`**: These branches are used for critical bug fixes in production. They are branched from `main`. When the hotfix is ready, it is merged into `main` and `dev`.

## Workflow

1.  Create a new `feature` branch from `dev`.
2.  Make your changes in the `feature` branch.
3.  Open a Pull Request to merge the `feature` branch into `dev`.
4.  After the Pull Request is approved and the changes are merged, the `feature` branch is deleted.
5.  When it's time for a release, a `release` branch is created from `dev`.
6.  After the release is ready, the `release` branch is merged into `main` and `dev`.
7.  If a critical bug is found in production, a `hotfix` branch is created from `main`.
8.  After the hotfix is ready, the `hotfix` branch is merged into `main` and `dev`.
