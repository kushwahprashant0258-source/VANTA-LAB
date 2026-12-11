# VANTA LAB — Fabric 1.21.11

This repository contains the GitHub Actions cloud-build workflow for the VANTA LAB Fabric source project.

## Add the source archive

Upload this file to the repository root on the `main` branch:

`VANTALAB-0.26.0-Fabric-1.21.11-World-Mode.zip`

Use the archive from the VANTA LAB 0.26.0 GitHub Cloud Build Kit. Keep the filename exactly as shown; the workflow expects that path.

## Build

The workflow is at:

`.github/workflows/build-fabric.yml`

It runs on pushes to `main` or `master`, pull requests, and manual dispatch. It provisions Java 21 and Gradle 9.2.1 on a GitHub-hosted runner, extracts the source archive, runs `gradle --no-daemon clean build`, and uploads JAR files from `build/libs` as the artifact `vanta-lab-fabric-0.26.0`.

After uploading the source ZIP, open the **Actions** tab and inspect the **Build VANTA LAB Fabric Mod** run. Download the JAR from the run's Artifacts section only if the build succeeds.

## Important

The workflow has been committed, but the source archive still needs to be uploaded. A successful workflow run is required before there is a compiled JAR. A successful compilation also does not replace in-game testing.
