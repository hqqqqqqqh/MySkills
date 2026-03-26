# OpenAPI Rules

## Required Structure

Every generated document must contain:

- `openapi: "3.0.3"`
- `info` with `title`, `version`, and `description`
- `servers`
- `paths`
- `components`

Prefer one file per interface. Keep the file focused on the target endpoint instead of mixing unrelated APIs into the same JSON.

## Endpoint Extraction Checklist

Read enough local code to answer all of the following before writing JSON:

- What is the final route path after router prefixes are applied
- What is the HTTP method
- Which parameters come from path, query, headers, cookies, or body
- Which Pydantic models or ORM objects define request and response fields
- Whether authentication is required
- Which business codes and error messages can be returned
- Whether `data` is an object, array, scalar wrapper, or `null`

Check route registration, handler code, called services, shared response helpers, constants, and related tests. If tests contain realistic payloads, reuse those values in examples when they still match the implementation.

## Servers

Prefer server URLs from existing project configuration or existing API docs. If no authoritative host is available, add a conservative local development server such as `http://127.0.0.1:8000` and describe it as a development server instead of inventing a production host.

## Response Rules

This project uses a fixed HTTP status code strategy:

- All success and failure responses use HTTP `200`
- Business success or failure is expressed through `code`
- The envelope must be `code`, `message`, `data`

Minimum response schema pattern:

```json
{
  "type": "object",
  "properties": {
    "code": {
      "type": "integer",
      "description": "业务状态码，1 表示成功，其他值表示不同的失败原因"
    },
    "message": {
      "type": "string",
      "description": "业务提示信息"
    },
    "data": {
      "type": "object",
      "description": "响应数据对象；错误时通常包含 detail 或 errors 等附加信息"
    }
  },
  "required": ["code", "message", "data"]
}
```

When `data` is not an object in the real code, keep the envelope shape but change the nested schema to the real type.

## Property Description Rules

- Put `description` directly on each field under `schema.properties`
- Apply the same rule to nested fields inside `data`
- Ensure every field shown in request or response examples exists in a schema with a matching description
- Add `example` to schemas when it improves readability, but never rely on `example` or `examples` to carry field documentation

## Request Body Rules

For request bodies:

- Use `requestBody` only when the endpoint really consumes a body
- Use `$ref` into `components/schemas` for non-trivial objects
- Mark required fields according to the real Pydantic model or handler validation
- Reflect defaults, formats, enums, and nullable behavior when they are visible in code

## Security Rules

- If authentication is required, define the appropriate `securitySchemes` entry in `components`
- Prefer bearer token documentation when the endpoint uses JWT-style auth
- If the endpoint is marked by `@no_auth_required` or equivalent logic, omit auth requirements and state in the operation description that the endpoint does not require authentication
- If custom headers from `request.state` or middleware are required, document them as header parameters with clear descriptions

## Example Coverage Checklist

For each endpoint, provide examples under OpenAPI `examples` fields.

Request examples:

- `success`: common successful request
- `minimal`: only required parameters
- `full`: all supported parameters
- `boundary`: special values, empty collections, or edge-format values when applicable

Response examples:

- `success`: successful business response
- One example for each code-backed failure branch found in the implementation, such as:
  - `validation_error`
  - `auth_error`
  - `permission_denied`
  - `not_found`
  - `duplicate`
  - `rate_limited`
  - `service_error`

Do not fabricate failure branches. Only include examples supported by the code.

## Writing Checklist

Before saving the JSON, verify:

- The path starts with `/api/v1`
- The method matches the real route
- All request parameters are documented in the correct location
- All response example fields are described in schemas
- Nested `data` fields are fully described
- Only HTTP `200` is documented when the project rule requires it
- `components/schemas` names are stable and readable
- JSON is strict and valid

## Validation

Run the project validator after writing the file:

```bash
python3 /Users/huangqiaoqi/PycharmProjects/StillVoice/scripts/validate_openapi.py docs/api_docs/{接口名称}.json
```

If the validator fails, fix the JSON and rerun until it passes.
