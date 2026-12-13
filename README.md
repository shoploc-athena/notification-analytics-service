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

If `git status` still shows `mvnw` or `mvnw.cmd` as modified after you pull a branch that contains `.gitattributes`:

1. Look at the change before touching anything: `git diff mvnw mvnw.cmd`. If you really edited a wrapper, keep your change and stop here. If you already staged something, check it with `git diff --cached mvnw mvnw.cmd` or stash it first.
2. If the diff only shows line endings (lines identical, only `^M` differs), restore the files from Git:

```bash
git restore mvnw mvnw.cmd
git status
```

3. Only if `git ls-files --eol mvnw mvnw.cmd` shows `i/crlf` (the index itself holds CRLF), renormalize these two files and commit the result in a dedicated commit:

```bash
git add --renormalize mvnw mvnw.cmd
```

Do not use `git add --renormalize .`: it stages every tracked change, including work you did not want in the commit.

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
