# Vault 76 Template - Agent Notes

This repo is a starter template for an Obsidian wiki, not a live personal vault.

## Intent

- Keep the template lean and opinionated.
- Prefer reusable structure, mental models, and placeholders over real personal content.
- Keep the template aligned with the current `vault-76` operating philosophy.

## Core Rules

- Obsidian is for notes: thinking, synthesis, writing, project context, and reference.
- Apple Notes is for personal records and admin material.
- Reminders is for actionable tasks.
- `8. config` is for technical/system configuration only.
- Notes carry `authored_by: human | ai-assisted | ai-generated` (omitted = unclassified). Agents never set `human` on the user's behalf.
- The vault is the single source of truth. LLM-maintained wikis live under `2. knowledge/wikis/<name>/` with their own `raw/` vs `wiki/` split; never copy vault notes into `raw/`.
- Apple Notes imports land in `0. inbox/apple-notes/` and are triaged, never imported straight into numbered folders.
- Do not reintroduce deprecated buckets like `apple-notes-loose` or `to-process`.

## What Belongs Here

- Folder structure
- Templates
- Mental models
- Minimal starter files like `TODO.md`, `Goals.md`, and `Backlog.md`
- Placeholder `.gitkeep` files where needed

## What Does Not Belong Here

- Personal records
- Credentials
- Real account inventories
- Random captured notes from the live vault
- Repo-specific clutter that only makes sense in one person's setup

## Editing Guidance

- Prefer changing the template only when the live vault philosophy has clearly changed.
- Keep docs short and directive.
- When in doubt, optimize for a cleaner starter experience rather than completeness.
