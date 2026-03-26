---
name: langchain-docs-reader
description: "Retrieve and verify the latest LangChain documentation from official sources for Python/JavaScript APIs, migrations, integrations, and release changes. Use when users ask LangChain documentation questions, including requests like latest docs, migration guides, API usage, or version-specific behavior."
---

# LangChain Docs Reader

## Goal

- Retrieve current LangChain documentation from official sources only.
- Verify "latest" claims with concrete date/version evidence.
- Return answers with source links and clear version caveats.

## Source Policy

- Use only official domains unless the user explicitly requests otherwise.
- Prioritize `docs.langchain.com` for concepts, tutorials, and release notes.
- Prioritize `reference.langchain.com` for API signatures and parameter details.
- Use `changelog.langchain.com` when release timeline context is required.
- Treat `python.langchain.com` and `js.langchain.com` as legacy fallback sources.

## Retrieval Workflow

1. Identify scope.
- Determine language target: Python, JavaScript/TypeScript, or both.
- Determine question type: API usage, migration, setup, integration, or release behavior.

2. Retrieve official pages.
- Run web search with domain filters on official LangChain domains.
- Open and inspect the best matching documentation pages.
- Prefer API reference pages for exact signatures and guides for architecture/patterns.

3. Validate recency.
- Extract explicit version/date when available (changelog entries, release headings).
- If no explicit date is shown, state that and cross-check with at least two official pages.
- Re-check live sources for any request containing "latest", "today", or "most recent".

4. Compose answer.
- Lead with the direct answer first.
- Add a minimal runnable example when implementation is requested.
- Attach 2-4 official source links.
- Call out version-sensitive behavior and migration implications.

## Search Templates

- `LangChain Python <topic> site:docs.langchain.com`
- `LangChain JavaScript <topic> site:docs.langchain.com`
- `LangChain <module> site:reference.langchain.com`
- `LangChain changelog <topic> site:docs.langchain.com`

## Output Contract

- `Answer`: concise, actionable recommendation.
- `Evidence`: official links used for verification.
- `Version/Date`: explicit date or version, or "no explicit date shown".
- `Example`: short code sample when coding help is requested.

## References

- Load `references/official-sources.md` for canonical URLs and fallback rules.
