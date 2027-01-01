# client-app Specification

## Purpose

Shared app for Android, iOS, desktop and web: recipe list, editor and sync.
Known gap (December 2026): recipes created in the app are never uploaded, saving an edited recipe adds a copy, and a sync can bring a deleted recipe back. The requirements below describe only what works.

## Requirements

### Requirement: Signing in to a server

The app SHALL let the user enter server address, email and password. On Android, iOS and desktop it SHALL stay signed in; the web app SHALL keep the session in memory only.

#### Scenario: Missing field

- **WHEN** a field is empty
- **THEN** the app asks for it and does not contact the server

### Requirement: Recipe list

The app SHALL show the recipes stored on the device, newest first, sortable by title or date and filterable by tag.

#### Scenario: Same tag again

- **WHEN** the user taps the selected tag
- **THEN** the filter is removed

#### Scenario: Offline

- **WHEN** the server cannot be reached
- **THEN** the stored recipes are still shown

### Requirement: Downloading from the server

A sync SHALL bring the server's recipes and their tags onto the device and say when it failed.

#### Scenario: Session expired

- **WHEN** the server rejects the token during a sync
- **THEN** the user is signed out

### Requirement: Beautified view

The editor SHALL offer the beautified version of a recipe when there is one.

#### Scenario: Not enriched yet

- **WHEN** the server has no enrichment for the recipe
- **THEN** only the original text is shown

### Requirement: Title required

The editor MUST NOT save a recipe without a title.

#### Scenario: Blank title

- **WHEN** the user saves with a blank title
- **THEN** an error is shown and the editor stays open
