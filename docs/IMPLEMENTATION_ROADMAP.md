# Implementation roadmap

## Phase 1 - Recover and normalize

- Recover `app.py`, templates, styles, dependency manifest, Dockerfile, and
  Compose configuration.
- Decide between an embedded SQLite design and a separate MySQL service.
- Remove local paths and embedded credentials.

## Phase 2 - Reproducibility

- Add deterministic setup and run commands.
- Add a named volume or managed persistent store.
- Verify clean startup and restart behavior.
- Add smoke tests and a health endpoint.

## Phase 3 - Security and operations

- Run the application as a non-root user.
- Separate development and production configuration.
- Document backup, restore, logs, and failure recovery.
- Scan dependencies and container images.

