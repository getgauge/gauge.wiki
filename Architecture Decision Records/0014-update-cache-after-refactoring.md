# 14. Update cache after refactoring

This ADR has been recorded retrospectively.

## Status

Accepted

## Context

Cache maintained by gauge daemon is updated on file modify. During refactoring, there is a delay when file is saved and then the cache is updated. In this meantime older steps are shown in IDE's. 

## Decision

Refactoring should explicitly update the cache

## Consequences

