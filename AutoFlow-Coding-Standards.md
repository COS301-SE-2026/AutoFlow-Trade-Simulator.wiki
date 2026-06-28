# AutoFlow Trade Simulator — Coding Standards

## Purpose

These standards describe how we write, review, and maintain code in the AutoFlow repository. The goal is consistency, readability, and predictable behaviour across the backend and frontend.

If a local file pattern differs from these standards, prefer the pattern that matches the existing codebase and update the standard later if we decide to change direction.

## Table of Contents

1. [Repository Structure](#1-repository-structure)
2. [General Principles](#2-general-principles)
3. [Backend Standards](#3-backend-standards)
4. [Frontend Standards](#4-frontend-standards)
5. [Shared Standards](#5-shared-standards)
6. [What To Avoid](#6-what-to-avoid)
7. [Quick Checklist](#7-quick-checklist)

## 1. Repository Structure

Keep code in the area that owns the behaviour.

```
backend/
  app/
    core/            Shared backend utilities such as security helpers
    epics/           Feature modules grouped by domain
    models/          SQLModel models
    main.py          Application wiring, middleware, router registration
    database.py      Engine and session setup
    settings.py      Environment-backed configuration
  tests/             Backend tests

frontend/
  app/               Next.js App Router pages and layouts
  components/        Shared React components
  lib/               API helpers, hooks, types, and utilities
```

Use this rough ownership rule:

- Database and persistence logic belongs in backend services or model helpers.
- HTTP request parsing, response shaping, and router setup belong in controllers or app wiring.
- Shared backend helpers such as auth and token logic belong in `backend/app/core/`.
- Shared React UI belongs in `frontend/components/`.
- Data fetching and client-side state helpers belong in `frontend/lib/`.

## 2. General Principles

- Prefer small, focused changes over broad rewrites.
- Keep business logic out of controllers and UI components where possible.
- Write code for the next maintainer, not just for the compiler.
- Match the existing patterns in the surrounding file before introducing a new style.
- Prefer explicitness when it improves clarity; avoid clever shortcuts that make behaviour harder to follow.

## 3. Backend Standards

### 3.1 Naming and File Conventions

- Functions, variables, modules, and database fields use `snake_case`.
- Classes use `PascalCase`.
- Pydantic, SQLModel, service, controller, and DTO classes should be named for their role, for example `AuthService`, `AccountsController`, or `TradeRequest`.
- Backend files generally follow the existing module naming style in this repo, which often uses `PascalCase.py` for epic-specific classes and `snake_case.py` for shared modules.

### 3.2 Imports

- Group imports in this order: standard library, third-party, then local imports.
- Keep imports sorted and remove unused imports immediately.
- Import from the narrowest module that makes sense; do not pull entire packages into a file when a specific symbol is enough.

### 3.3 Types and Signatures

- Annotate public function signatures and return types.
- Prefer precise types such as `list[User]` or `dict[str, str]` over bare `list` or `dict` when the meaning is clear.
- Use `Optional` or union types explicitly when a value may be absent.
- Avoid untyped helper functions in new code.

### 3.4 Error Handling

- Do not use bare `except:` blocks.
- Catch the smallest practical exception type.
- Raise `HTTPException` in API handlers when the error should be visible to the client.
- Include a clear `detail` message that tells the caller what failed and, when useful, why.
- Let unexpected errors fail loudly during development rather than swallowing them silently.

### 3.5 Services, Controllers, and DTOs

- Controllers should handle routing, request validation, and response shaping.
- Services should contain business rules and be testable without HTTP context.
- DTOs should describe request and response payloads clearly and should not contain business logic.
- If a controller starts accumulating conditional logic, move that logic into the service layer.

### 3.6 Database and ORM Patterns

- Use `Session` as a context manager so connections are closed reliably.
- Prefer SQLModel or SQLAlchemy query builders over raw SQL strings unless there is a specific reason not to.
- Commit once per logical unit of work rather than inside tight loops.
- Roll back on failure when the operation must remain atomic.
- Keep model construction and persistence separate when that improves readability or testability.

### 3.7 Migrations and Seeding

- Treat Alembic migrations as the source of truth for schema changes.
- New schema changes should come with a migration rather than relying on manual database edits.
- Seed scripts should be repeatable and safe to run more than once.
- When seed data needs to be updated, prefer idempotent upserts or clear reset logic.

### 3.8 Testing

- Add or update tests when behaviour changes.
- Test service logic directly where possible.
- Use integration-style tests for route behaviour when request/response shape matters.
- Keep fixtures focused and reusable.

## 4. Frontend Standards

### 4.1 Naming and File Conventions

- Variables and functions use `camelCase`.
- Components use `PascalCase`.
- Hooks use `camelCase` and start with `use`.
- Types and interfaces use `PascalCase`.
- Files in `frontend/components/` follow the naming already used in the repo, which commonly uses `PascalCase.tsx` for exported components.
- Files in `frontend/lib/` should stay grouped by purpose, such as `api.ts`, `mock.ts`, `hooks/`, and `types/`.

### 4.2 Component Structure

- Keep components small and purpose-driven.
- Prefer composition over deeply nested conditionals.
- Move reusable UI into `frontend/components/` instead of repeating it in pages.
- Keep page files mostly focused on layout and orchestration.

### 4.3 Type Safety

- Do not use `any` in finished code.
- If the shape is not known yet, use `unknown` and narrow it.
- Define shared API and domain types in `frontend/lib/types/`.
- Validate external API data at the boundary when practical, especially for backend responses.

### 4.4 Hooks and State

- Put state declarations near the top of hooks.
- Keep effects focused and avoid mixing fetch logic with unrelated UI concerns.
- Return loading and error state alongside data when a hook performs asynchronous work.
- Use `useCallback` or `useMemo` only when they solve a real dependency or recomputation problem, not by default.
- Handle empty input cases early to avoid unnecessary requests.

### 4.5 API Access

- Route backend calls through the shared API helper in `frontend/lib/`.
- Do not scatter raw `fetch` calls throughout components and hooks when a shared client exists.
- Centralise auth, error handling, and base URL logic in one place.
- Keep response parsing close to the API boundary so components receive stable data.

### 4.6 Styling and UI

- Keep styling consistent with the existing design system and Tailwind setup.
- Prefer semantic markup over purely visual div structures.
- Ensure interactive elements have clear labels, focus states, and accessible hover behaviour.
- Avoid duplicating class-heavy patterns when a shared component can absorb them.

## 5. Shared Standards

### 5.1 Comments and Docstrings

- Comments should explain why something exists, not restate the code.
- Use docstrings for non-obvious functions, especially when the behaviour would not be clear from the name alone.
- Avoid long comment blocks that merely paraphrase the implementation.

### 5.2 Logging and Debugging

- Use logging for operational information that may matter in production.
- Do not leave temporary debug prints in committed code.
- Avoid logging secrets, tokens, or sensitive user data.

### 5.3 Environment and Secrets

- Never hardcode secrets, credentials, or environment-specific URLs.
- Use the existing settings and environment variable flow for backend configuration.
- Use frontend environment variables for browser-exposed configuration only when needed.

### 5.4 Git and Commit Messages

- Keep commit messages short, specific, and meaningful.
- Prefer conventional commit style when practical, such as `feat(auth): add session timeout handling`.
- Avoid vague messages like `fix stuff` or `wip` for merged work.

## 6. What To Avoid

| Pattern | Why it is a problem | Preferred approach |
|---|---|---|
| Bare `except:` blocks | Hides real failures and can catch interrupts unexpectedly | Catch the specific exception you expect |
| Business logic in controllers | Makes routes hard to test and harder to read | Move logic into services |
| `any` in finished TypeScript code | Removes type safety | Use concrete types or `unknown` |
| Raw `fetch` scattered through components | Duplicates auth and error handling | Use the shared API helper |
| Commented-out code in main branches | Creates ambiguity for future readers | Remove it or replace it with a tracked task |
| Hardcoded credentials or URLs | Breaks across environments | Use settings and environment variables |
| Large components doing everything | Hard to reuse and maintain | Split into smaller components or hooks |

## 7. Quick Checklist

Before opening a PR, check the following:

- Names match the language and existing repo conventions.
- Imports are tidy and unused code is removed.
- Types are explicit where they add value.
- Backend logic lives in services, not controllers.
- Frontend data fetching goes through the shared API layer.
- Errors are handled intentionally and not swallowed.
- New behaviour has tests or an explicit reason why it does not.
- No secrets, debug prints, or commented-out dead code remain.

## Closing Rule

When in doubt, follow the existing code around the change first, then improve the standard if the team adopts a new convention consistently.
