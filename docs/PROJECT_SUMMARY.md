# Project summary

## Problem

Deploying a small monolithic web application directly on a Linux host can lead
to version conflicts, undocumented paths, port collisions, manual dependency
installation, and fragile persistence.

## Documented solution

The academic project proposes packaging a Python and Flask application in a
container so that its runtime dependencies and configuration can be reproduced
across environments. The application records loans of laptops, tablets,
projectors, or accessories, including requester and authorized duration.

## Operating-system concepts

- process isolation;
- namespaces and control groups;
- resource and port management;
- filesystem persistence;
- host-versus-container boundaries;
- repeatable deployment environments.

## Current limitation

Only the academic report is currently available in the source archive. The
application files shown in its screenshots were not found beside the report.
For that reason, this preview does not claim that the system can currently be
built or executed from the repository.

