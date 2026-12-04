---
name: repokickoff
description: Set up a new repository customized to a project idea. Use when the user wants to start, scaffold or bootstrap a project or repo, or asks whether to use a monorepo or polyrepo.
---

# RepoKickoff

Turn a project idea into a starter repository.

## 1. Interview

Ask only what the user's prompt left unanswered, a few questions at a time, in plain language. Offer a recommended answer for each.

- What does the product do, and who uses it?
- Which parts does it need (web, mobile, API, workers, shared library)?
- Who works on it (solo, one team, several teams)?
- Do the parts release together or independently?
- Preferred language and framework?
- Public or private? Which license?

## 2. Recommend a layout

| Signal | Layout |
|---|---|
| A single deployable part | Single repo: use only `templates/common` |
| Parts share code, or one person or team owns them | Monorepo |
| Separate teams, access rules or release cycles | Polyrepo |

Give the recommendation and the reason in two or three sentences.

## 3. Confirm

Show the target folder and the full file tree. Wait for approval before writing any file.

## 4. Generate

- Copy `templates/common` (see its `RENAME.md`), then follow `STRUCTURE.md` for the chosen layout. Paths are relative to this skill's folder.
- Replace every `{{placeholder}}`.
- Create only the parts the user named.
- Use the stack's official scaffolding tool for application code.
- Never overwrite an existing file without asking.
- Never write secrets. Put variable names in `.env.example`.
- If the target is not already in a Git repository, initialize it with `git init --initial-branch=main`. If the user requested a different initial branch, pass that branch instead. Leave existing repositories and their branches alone.

## 5. Verify and hand over

Search for leftover `{{` placeholders and run the stack's install and build commands if present. Report what passed, what failed and the next steps.

Create a remote repository or push only when the user asks.
