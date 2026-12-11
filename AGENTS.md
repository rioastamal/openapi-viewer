# Agent Instructions & Rules

## Required Skill

* **Always load the `caveman` skill before starting any task** — never depend on a fixed filesystem path; resolve it through whatever skill mechanism your agent provides (e.g. Hermes: `skill_view(name='caveman')`).
* Treat the instructions in that skill as mandatory and apply them throughout the task.
* If the skill cannot be loaded, report the issue before proceeding.

## Context and Memory

* **Always read `.agents/CONTEXT.md`** before starting work if the file exists and has not already been read in the current session.
* **Always read `.agents/MEMORY.md`** before starting work if the file exists and has not already been read in the current session.
* **Always keep `.agents/CONTEXT.md` up to date**: Whenever fundamental changes are requested to architecture, state, layout, UI behavior, core workflows, or build/technical constraints, update `.agents/CONTEXT.md` immediately alongside the implementation (in addition to `.agents/SUMMARY.md`).

## Implementation Summary

* After completing a feature or significant implementation, update `.agents/SUMMARY.md`.
* Keep the summary **very short and concise**.
* Include only the key changes, decisions, and relevant implementation details.

## Memory

* When you learn a new, reusable fact, preference, requirement, or instruction from the user, record it in `.agents/MEMORY.md`.
* Record user instructions that are likely to be repeated or relevant to future tasks.
* Do not record temporary, task-specific, or irrelevant information.
