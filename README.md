# Jenkins Pipeline with Trivy High-Severity Vulnerability Gate & Artifact Publishing

## Overview
This repository demonstrates a Jenkins Declarative Pipeline that builds a Dockerized Python Flask API and runs a **Trivy** container image scan to block builds with **HIGH** severity vulnerabilities while publishing the scan report as a Jenkins build artifact[cite: 21, 22].

## Implementation Steps Covered
1. **Run Trivy & Capture Exit Code:** Executes `trivy image --severity HIGH --exit-code 1` against the newly built Docker image and captures the exit status (`returnStatus: true`)[cite: 21, 22].
2. **Fail Pipeline on High-Severity Findings:** Checks the captured exit code and calls `error(...)` to fail the build whenever high-severity vulnerabilities are detected[cite: 21, 22].
3. **Publish Scan Report as Build Artifact:** Archives `trivy-report.txt` and `trivy-report.json` via `archiveArtifacts` in the `post { always { ... } }` block so reviewers can inspect findings even when the build fails[cite: 21, 22].
