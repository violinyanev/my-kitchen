# recipe-beautification Specification

## Purpose

Adds a summary, tags, links and a picture to each recipe, using a language model on the owner's own hardware.

## Requirements

### Requirement: Automatic enrichment

A background worker SHALL enrich every recipe that has no enrichment or was edited after its last one, one at a time and oldest first.

#### Scenario: Edited recipe

- **WHEN** a recipe is changed after it was enriched
- **THEN** it is enriched again

### Requirement: Outages

When the model is unreachable the worker SHALL wait and retry, and the rest of the server SHALL keep working.

#### Scenario: Model down

- **WHEN** the model server does not answer
- **THEN** recipes stay available and the enrichment follows later

### Requirement: Safe results

Links SHALL be built from a fixed list of recipe sites, never from addresses the model writes. Unreadable output SHALL be kept as a plain-text summary.

#### Scenario: Unknown site

- **WHEN** the model names a site that is not on the list
- **THEN** that link is left out

### Requirement: Optional pictures

Pictures SHALL come from Unsplash with credit, and only when an access key is configured.

#### Scenario: No key

- **WHEN** no Unsplash key is configured
- **THEN** the recipe is enriched without a picture
