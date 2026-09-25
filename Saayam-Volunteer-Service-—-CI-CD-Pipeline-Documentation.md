# Saayam Volunteer Service — CI/CD Pipeline Documentation

# Overview:
The Saayam Volunteer Service utilizes a robust, enterprise-grade GitHub Actions CI/CD architecture designed to balance developer velocity with strict quality governance. The pipeline is split into dedicated workflows for Test and Dev/Main environments, ensuring automated builds, rigorous code coverage checks, security scanning, semantic artifact versioning, and automated deployments to AWS S3.

# Architecture Summary:

## test-pipeline.yml

- Workflow File: test-pipeline.yml
- Target Branches: test	
- Purpose & Quality Gate: Rapid feedback, unit tests, coverage reporting (informational/relaxed).	
- Artifact Output: Semantic.jar	
- Deployment Target: S3 /code/test/volunteer/

## volunteer-ci-cd-yml

- Workflow File: volunteer-ci-cd-yml
- Target Branches: dev, main, pull_request
- Purpose & Quality Gate: Strict quality gates (90% coverage), SonarQube SAST analysis, semantic packaging.	
- Artifact Output: Semantic.jar	
- Deployment Target: S3 /code/dev/volunteer/ or /code/prod/volunteer/

# Detailed Workflow Breakdowns:
## Test Pipeline (test-pipeline.yml)
Trigger: Pushes or Pull Requests targeting the test branch (plus manual workflow dispatch).

Execution Flow:
1. Build & Test: Checks out code, configures Java 17, builds the package, and runs unit tests.

2. Coverage Reporting: Executes JaCoCo to generate coverage metrics, printing a clear performance summary to the console log without failing the build if thresholds aren't met.

3. Semantic Versioning: Automatically extracts the project version from pom.xml, appending the Git short-SHA and UTC timestamp to name the .jar uniquely (e.g., volunteer-app-0.0.1-test-20260925-1300-a1b2c3d.jar).

4. AWS S3 Archival: Uploads the unique .jar archive to your private bucket under code/test/volunteer/.

5. UI Validation: Prepares Playwright for automated frontend validation against the staging site.

## Dev & Main Pipeline (volunteer-ci-cd-yml)
Trigger: Pushes or Pull Requests targeting dev or main.

Execution Flow:
1. Strict Quality Gate (build job): Runs unit tests and enforces your 90% code coverage requirement via JaCoCo. If coverage falls below 90%, the build fails to prevent technical debt from entering staging or production.

2. SonarQube Security Scan: Automatically adapts context based on the trigger:

- Pull Requests: Passes PR keys and base/head branches so code review comments show up directly inside GitHub.

- Direct Pushes: Runs full branch-level Static Application Security Testing (SAST).

3. Semantic Versioning & Build: Packages the application and applies environment-specific semantic tagging (-dev or -prod).

4. AWS S3 Deployment (deploy job): Triggers only on direct pushes to dev or main, routing builds to their respective secure S3 paths (/code/dev/ or /code/prod/).

5. UI Validation: Runs automated validation routines against the respective target environment (dev-saayam.netlify.app or help-for-everyone.org).

## Security & Best Practices Built-In
1. Zero Cross-Environment Pollution: Separate artifact namespaces (test-build-artifact vs. dev-build-artifact) and S3 subdirectories ensure environments never overwrite one another.

2. Traceable Artifacts: Timestamped and commit-hashed filenames ensure complete historical tracking in S3, making rollbacks instant and reliable.

3. Fail-Fast Compliance: Enforcing code coverage and SonarQube rules early in the PR lifecycle keeps production code secure and performant.

