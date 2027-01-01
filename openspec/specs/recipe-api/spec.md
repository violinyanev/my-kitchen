# recipe-api Specification

## Purpose

REST interface through which the apps manage a user's own recipes.

## Requirements

### Requirement: Own recipes only

Every recipe route SHALL need a valid token and work only on the recipes of that user.

#### Scenario: Someone else's recipe

- **WHEN** a user updates or deletes a recipe that is not theirs
- **THEN** the answer is 404 and the recipe is unchanged

### Requirement: Create, read, update, delete

The server SHALL let users list, create, update and delete recipes, and SHALL assign the id and the timestamps itself.

#### Scenario: Blank title

- **WHEN** a recipe is created without a title
- **THEN** the answer is 400

#### Scenario: Delete

- **WHEN** a recipe is deleted
- **THEN** its beautified version is deleted with it

### Requirement: Service endpoints

The server SHALL answer health and version requests without a token.

#### Scenario: Health check

- **WHEN** the health address is requested
- **THEN** the answer is "OK"
