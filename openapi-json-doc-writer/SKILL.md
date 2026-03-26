---
name: openapi-json-doc-writer
description: Generate complete OpenAPI 3.0.3 JSON API documentation from FastAPI route code, handlers, Pydantic models, service logic, and local project conventions. Use when Codex is given an interface file path, route handler, or API module and must create or update `docs/api_docs/{接口名称}.json`, infer request and response schemas plus business error branches, add complete `examples`, and validate the result with the project's OpenAPI validator.
---

# OpenAPI JSON Writer

## Overview

Generate one validated OpenAPI 3.0.3 JSON document for one API by reading the real code path end to end. Prefer evidence from local route, view, service, model, and test code over guesswork.

## Workflow

1. Locate the endpoint boundary.
- Read the target interface file plus route registration to confirm the HTTP method and final path.
- Ensure the documented path includes the `/api/v1` prefix.
- Derive the output file path as `docs/api_docs/{接口名称}.json`.

2. Reconstruct the real contract from code.
- Read the handler, request and response models, service calls, shared response helpers, constants, and related tests.
- Check decorators such as `@no_auth_required` and auth dependencies to decide whether security is required.
- Inspect `request.state`, custom headers, query parameters, path parameters, and request body parsing.
- Enumerate every reachable business branch, especially validation failures, auth failures, permission failures, not-found cases, duplicate or conflict logic, and service-level exceptions converted into business codes.

3. Build the OpenAPI document.
- Set `openapi` to `3.0.3`.
- Include `info`, `servers`, `paths`, and `components`.
- Use `components/schemas` with `$ref` for reusable request and response objects.
- If the project rule says all HTTP responses are `200`, document only `200` under `responses` and explain that business success or failure is represented by the response body's `code`.
- Keep the response envelope unified as `{"code": integer, "message": string, "data": object}`.
- Put `description` directly on every field under `schema.properties`, including nested fields inside `data`.

4. Write exhaustive examples.
- Request examples: include standard success, minimal parameters, full parameters, and boundary or special-value cases when applicable.
- Response examples: include one success example and every failure example that is supported by code.
- Use `examples`, not `example`.
- Ensure every field appearing in any example exists in the schema and has a property-level description.
- Use realistic values instead of placeholders.

5. Write and validate.
- Save strict JSON to `docs/api_docs/{接口名称}.json`.
- Run `python3 /Users/huangqiaoqi/PycharmProjects/StillVoice/scripts/validate_openapi.py <output-file>`.
- If validation fails, fix the JSON and run validation again before finishing.

## Guardrails

- Do not invent `4xx` or `5xx` HTTP statuses if the project always returns HTTP `200`.
- Do not leave field explanations only inside examples or summaries; attach them to schema properties.
- Do not omit descriptions for nested `data` fields.
- Do not document business branches that are unsupported by code.
- Do not infer authentication blindly; confirm it from decorators, dependencies, or middleware behavior.
- Do not stop at the route function if service or model code determines response shape or business codes.

## Output Contract

- Produce JSON only, never YAML.
- Prefer stable schema names such as `<InterfaceName>Request`, `<InterfaceName>Data`, and `<InterfaceName>Response`.
- In the `200` response description, state clearly that HTTP status is fixed to `200` and the business result is carried by `code`.
- When the endpoint does not require authentication, say that explicitly in the operation description.
- When the endpoint has no request body, document path, query, and header parameters only.

## References

- Load `references/openapi-rules.md` before writing the final JSON. It contains the required document skeleton, example checklist, and validation checklist.
