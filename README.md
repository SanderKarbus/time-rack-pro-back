# Time Rack Pro API

RESTful OpenAPI 3.1 specification for project-based time tracking and reporting.

## Contents

- `openapi.json` - complete API specification

## Core Features

- **Project-based logging** - create and manage users, projects, and time entries
- **Time entry lifecycle** - create, view, update, and delete tracked work records
- **Reporting** - generate summary reports by date range, project, and user
- **RESTful design** - noun-based resources, HTTP semantics, and consistent status codes

## RESTful Design Choices

- Resource-oriented URLs (`/projects/{projectId}/time-entries`)
- No verbs in endpoints; behavior comes from HTTP methods
- `201 Created` + `Location`, `204 No Content`, `400/401/404/409/422`
- Pagination with query params (`page`, `perPage`) and `X-Total-Count`
- RFC 7807 style errors (`application/problem+json`)
- JWT bearer auth for protected endpoints

## View the specification

Open `openapi.json` in Swagger Editor:

- https://editor.swagger.io/

## About

OpenAPI-first backend contract for a school project focused on time tracking.
