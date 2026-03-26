---
name: code-simplifier
description: Simplify and refine Python code for clarity, consistency, and maintainability while preserving exact behavior. Use when Codex has recently written or modified Python code, when the user asks to simplify or clean up Python without changing outputs, or when touched Python files need to be aligned with the repository's existing conventions.
---

# Code Simplifier

## Overview

Simplify recently modified Python code without changing what it does. Prefer explicit, readable code that matches the repository's established patterns over shorter or clever rewrites.

## Workflow

1. Identify the active scope.
   Default to Python files changed in the current session or visible in the local diff.
   Expand beyond that scope only when the user asks for a broader cleanup.
2. Read local conventions before editing.
   Check nearby code plus repository guidance such as `AGENTS.md`, `CLAUDE.md`, `pyproject.toml`, formatter settings, linter rules, and typing practices.
3. Look for safe simplifications.
   Target redundant branches, unnecessary nesting, duplicate logic, confusing naming, trivial wrappers, and dense expressions that hide intent.
4. Preserve behavior exactly.
   Keep public APIs, return values, exceptions, side effects, async behavior, transaction boundaries, logging semantics, and ordering whenever they are observable.
5. Validate pragmatically.
   Run focused tests, lint, or targeted commands when they already exist and are cheap to execute. If validation is not possible, state that clearly.

## Apply Python Standards

- Follow repository conventions before generic PEP 8 advice.
- Keep imports ordered according to the project's existing tools and style.
- Add or preserve explicit type hints where the codebase expects them, especially for public or top-level functions.
- Prefer descriptive function and variable names over compact expressions.
- Prefer straightforward `if`/`elif` branches or early returns over nested ternaries.
- Prefer small helper functions only when they reduce repetition or materially improve readability.
- Keep error handling specific and explicit; avoid broad `except Exception` unless the existing behavior depends on it.
- Reuse existing dataclasses, Pydantic models, TypedDicts, enums, and utility helpers instead of introducing parallel patterns.

## Simplification Heuristics

- Flatten control flow when early returns make intent clearer.
- Remove dead code, redundant temporary variables, and obvious pass-through wrappers.
- Consolidate repeated normalization or validation logic when the shared behavior is genuinely identical.
- Inline abstractions that add indirection without improving reuse or readability.
- Keep helpful abstractions that separate responsibilities cleanly.
- Prefer clarity over fewer lines. Do not collapse logic into one-liners if it becomes harder to read or debug.

## Guardrails

- Do not change feature behavior, data formats, I/O contracts, SQL semantics, cache behavior, or user-visible text unless explicitly asked.
- Do not silently change performance characteristics in ways that could affect production behavior.
- Do not replace a clear local pattern with a "more Pythonic" construct if the result is less obvious to maintainers.
- Do not broaden the cleanup to unrelated files just because similar issues exist elsewhere.

## Output

After making changes, report only meaningful simplifications that affect understanding, mention what was validated, and call out any residual uncertainty. Keep the summary concise and centered on preserved behavior plus maintainability gains.
