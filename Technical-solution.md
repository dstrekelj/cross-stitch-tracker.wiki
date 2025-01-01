This page contains the technical solution for the cross-stitch-tracker project.

## Glossary

## Introduction

### Goals

### Non-goals

### Intended audience

## System architecture

### Core Library

The core library will handle the domain and application layers in pure TypeScript.

Responsibilities:
- Domain Layer:
  - Represent domain entities such as Pattern, Stitch, and Project.
  - Implement business rules like marking stitches as stitched/unstitched and validating pattern dimensions.
- Application Layer:
  - Provide services and use cases (e.g., creating patterns, importing images).
  - Ensure consistency and enforce rules across domain entities.

Structure:
- Entities:
  - Pattern
  - Stitch

Services:
- PatternService (e.g., creating/editing patterns).
- StitchService (e.g., tracking progress).

Utilities:
- Image processing tools (e.g., converting images into stitch patterns).
- Validation helpers (e.g., for user input).

Output:
- A pure TypeScript library with no direct dependencies on the client application (framework-agnostic).

## Technologies

## System Management

## Deployment

## Technical solutions

### F1 - Pattern creation

### F2 - Pattern management

### F3 - Creating patterns from images

### F4 - Embroidery thread inventory management

### F5 - Colour chart management

### F6 - Progress tracking

## Assumptions and limitations
