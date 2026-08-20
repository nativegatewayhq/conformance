# Contributing to Conformance

This repository follows Plan First development. Read `plans/README.md`, create plans from `plans/TEMPLATE.md`, and implement only accepted plans.

Every SDK compatibility change must specify:

- SDK package and pinned version;
- runtime and language version;
- required Gateway version or contract;
- mock versus live-provider coverage;
- expected request path, authentication form, response, error, and cancellation behavior;
- reproducible test commands.

Live credentials must be injected only through protected CI secrets and must never appear in recorded fixtures.
