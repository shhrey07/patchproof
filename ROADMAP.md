# Roadmap

This is a direction for the project, not a promise that the items are already implemented.

## 1. Define a verification report

- Write a versioned JSON schema for task input, repository snapshot, checks, and artifacts.
- Record hashes and tool versions so a report can be checked independently.
- Distinguish passed, failed, skipped, and unavailable checks.

## 2. Verify a local change safely

- Accept a base revision, patch, and task specification.
- Run the project’s declared checks in a disposable environment.
- Keep the task specification and base revision fixed while the candidate change runs.
- Report when tests or configuration files changed as part of the patch.

## 3. Reproduce and inspect

- Replay a run from its recorded inputs.
- Compare output and artifact hashes across runs.
- Export a portable evidence bundle that CI and humans can inspect.

## 4. Add integrations

- Start with a command-line interface and a CI integration.
- Add repository-host integrations after the local verification format is stable.
- Keep the core report format independent of any one coding agent or vendor.

## Current boundary

Only the user interface prototype exists today. It uses sample repositories, hashes, and results; it does not execute code, scan dependencies, or connect to GitHub. Each roadmap item needs implementation and independent verification before it can be described as working.
