# notification-analytics-service

Notifications and analytics service of the ShopLoc platform.

## Status

Skeleton only: the Spring Boot project builds and exposes the Actuator health endpoint. Business features will be added in later iterations.

## Tech stack

- Java 21
- Spring Boot (Web, Actuator)
- Maven (wrapper included)

## Prerequisites

- JDK 21
- Git

## Line endings (Windows)

The `.gitattributes` file fixes the line endings: `mvnw` always uses LF and `*.cmd` files always use CRLF. Without it, Git on Windows (`core.autocrlf=true`) reports `mvnw.cmd` as modified right after the clone, although its content is the same.

If `git status` still shows `mvnw.cmd` as modified after you pull a branch that contains `.gitattributes`:

1. Check `git status` first. Commit or stash any other change you want to keep separate.
2. Renormalize only the two wrapper files:

```bash
git add --renormalize mvnw mvnw.cmd
git status
```

This command stages any change in these two files. If they still appear as staged after it, their content really changed: unstage them with `git restore --staged mvnw mvnw.cmd`, and do not commit them unless you meant to change them.

## Build and test

```bash
./mvnw -B verify
```

## Run locally

```bash
./mvnw spring-boot:run
```

The service listens on port 8080 by default. Check that it is up:

```bash
curl http://localhost:8080/actuator/health
```

Expected response: `{"status":"UP"}`

## Branching and commits

- `main`: release branch only.
- `develop`: integration branch (default).
- `feature/GLOP-xx-short-description`: one branch per Jira ticket.
- Commit messages follow Conventional Commits and include the ticket, for example `feat(notification): add health check [GLOP-12]`.

All changes go through a pull request with one approval.

## Part of ShopLoc

This repository is one microservice of the ShopLoc platform, under the `shoploc-athena` organization.
