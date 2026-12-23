# AGENTS.md

Instructions and conventions for AI coding agents working in this repository.

## Overview

This repository is a **stack-agnostic template** for testing and prototyping new apps. Update the commands section below as soon as you choose a runtime or framework.

## Setup & Verification Commands

Replace these placeholders once a stack is added:

- **Install dependencies:** `_TODO: e.g., npm install / uv sync / swift package resolve_`
- **Run locally:** `_TODO: e.g., npm run dev / python -m app_`
- **Run tests:** `_TODO: e.g., npm test / pytest / swift test_`
- **Lint / format:** `_TODO: e.g., npm run lint / ruff check . / swiftlint_`

## Repository Conventions

- Keep changes minimal and scoped to the task.
- Follow the formatting rules in `.editorconfig` (UTF-8, LF line endings, final newline).
- Never commit secrets, API keys, or `.env` files. Document new environment variables in `.env.example` with blank or placeholder values.
- Put notes, architecture decisions, and specs under `docs/`.
- Keep `.github/workflows/ci.yml` passing before finishing a task.

## Workflow Checklist

1. Inspect existing files and conventions before editing.
2. Make focused changes and avoid unnecessary dependencies.
3. Run the repository's tests/checks after editing and report exact results.
4. Update `README.md`, `.env.example`, or `docs/` if behavior or setup changes.
