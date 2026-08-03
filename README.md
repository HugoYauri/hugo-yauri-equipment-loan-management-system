# Containerized Equipment Loan Management System

[Versión en español](README.es.md)

> **Status:** `v0.1 documentation-only preview`. The application source,
> Dockerfile, and Compose configuration are scheduled for a later release.

An academic systems project that documents how a small Flask application for
recording equipment loans can be packaged and deployed with containers.

## Intended capabilities

- Register the requester, equipment, and authorized loan period.
- Run the web application in a controlled and reproducible environment.
- Isolate runtime dependencies from the host operating system.
- Persist application data without embedding credentials in the image.
- Document ports, volumes, networks, startup, and recovery procedures.

## Architecture under review

```mermaid
flowchart LR
    U["User browser"] -->|HTTP| W["Flask web application"]
    W --> D["Persistent data store"]
    W -. packaged as .-> C["Application container"]
    D -. persisted through .-> V["Volume or managed storage"]
```

The source report contains inconsistent references to SQLite and MySQL. The
implementation release will select one documented architecture and align the
application, Compose file, persistence model, and diagrams with that decision.

## Repository map

```text
docs/
  PROJECT_SUMMARY.md
  IMPLEMENTATION_ROADMAP.md
PROVENANCE.md
CHANGELOG.md
CITATION.cff
LICENSE
LICENSE-DOCS.md
```

## Definition of done for the code release

- [ ] Recover or rebuild the Flask source.
- [ ] Add `requirements.txt` or `pyproject.toml` with pinned dependencies.
- [ ] Add a non-root production-oriented Dockerfile.
- [ ] Add a validated `compose.yaml` and persistent storage.
- [ ] Add `.env.example` without real credentials.
- [ ] Add health checks, startup instructions, and basic tests.

## Maintainer

**Hugo Matias Yauri Santaria** — portfolio edition lead and repository
maintainer.

Developed in the context of *Operating Systems* at Universidad de Lima,
supervised by Professor George Romero. See [PROVENANCE.md](PROVENANCE.md).

