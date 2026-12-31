# Patchproof

Patchproof is an evidence-first verification layer for changes made by AI coding agents. The goal is to make a run inspectable: what task was checked, what code ran, which tests passed, and whether the result can be replayed.

> **Current status: interface prototype.** The page uses illustrative sample data. It does not run repository code, connect to GitHub, or verify real agent changes.

## Preview

Open [`index.html`](index.html) in a browser. There is no build step or install required.

The prototype includes:

- A verification record with test, integrity, security, and replay checks
- An evidence bundle view with sample content hashes
- A sealed-run summary and proposed-change details
- A simulated run flow, responsive layout, and keyboard-accessible dialogs

## Direction

The first useful implementation should accept a repository snapshot and an immutable task specification, run checks in an isolated environment, and emit a machine-readable report with hashes for its inputs and outputs. See [`ROADMAP.md`](ROADMAP.md) for the proposed milestones.

## Project files

- `index.html` — self-contained interactive prototype
- `README.md` — project overview and current status
- `ROADMAP.md` — staged direction; planned items are not implemented yet

## Contributing

Issues and focused pull requests are welcome. Keep changes small, describe what the change proves, and label simulated data clearly. There is no automated test or build command yet because the current project is a static prototype.
