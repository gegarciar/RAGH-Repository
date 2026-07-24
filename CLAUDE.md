# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository status

This repository (`RAGH-Repository`) is currently empty scaffolding — there is no source code, build system, linter, or test suite set up yet. The only tracked file is `.gitattributes`. Do not assume the presence of a package manager, framework, or CI pipeline; check for one before running build/lint/test commands, since none exist as of this writing.

## Structure

The repo root contains six empty top-level folders, presumably intended as the working areas for this project:

- `Approval Flows`
- `Code`
- `Planning`
- `Reporting`
- `Rules`
- `Testing`

None of these folders have content yet. When adding new work, place it in the folder matching its purpose rather than introducing a parallel structure.

## Working in this repo

- Since there is no existing architecture, ask the user for direction on tooling/language/framework choices before scaffolding a project structure, rather than assuming one.
- Once real code is added, update this file with actual build/lint/test commands and architecture notes — do not leave stale placeholder guidance in place.
