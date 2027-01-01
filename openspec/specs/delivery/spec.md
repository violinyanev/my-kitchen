# delivery Specification

## Purpose

How new versions are checked, built and published as images and apps.

## Requirements

### Requirement: Published images

Every push to the main branch SHALL publish `main` images of server and web app. Releases SHALL come from version tags and include the Android app.

#### Scenario: Merge

- **WHEN** a change lands on the main branch
- **THEN** new `main` images are available after CI

### Requirement: Required quality checks

Static analysis, tests and screenshot checks SHALL run in CI for every change.

#### Scenario: Failing check

- **WHEN** a test fails
- **THEN** the change is not considered done
