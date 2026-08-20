# Conformance Agent Instructions

Before changing this repository, read `CONTRIBUTING.md`, `plans/README.md`, and all plans relevant to the requested SDK or protocol.

- Test the Gateway as an external client through public endpoints.
- Do not import Gateway internal packages.
- Pin SDK versions and record compatibility results.
- Never place live provider credentials in fixtures, logs, or commits.
- Prefer mock providers for deterministic CI and keep optional live tests explicitly gated.
- Do not mark compatibility complete from REST-only tests when an official SDK is required.
- Implement only `accepted` or `in_progress` plans and record verification evidence.
