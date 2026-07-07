# Structured output

Getting reliably parseable output (JSON, CSV, fixed formats) out of Claude, from cheapest
trick to most robust.

## 1. Ask precisely (often enough)

- Show the exact shape: include a filled-in example of the desired JSON, not just field
  names. Examples define types, casing, and null-handling implicitly.
- Say "Output only the JSON — no markdown fences, no commentary."
- State edge rules: "if a field is unknown, use null (never omit the key); dates as
  YYYY-MM-DD; amounts as numbers, not strings."

## 2. Prefill the response (API)

Start the assistant message with `{` (or `[`) — Claude continues the JSON directly,
skipping any preamble. Close-parse-retry on failure. Cheap and very effective.
(Unavailable with extended thinking enabled.)

## 3. Force a tool call (very robust)

Define one tool whose input schema *is* your output schema, and set
`tool_choice: {"type": "tool", "name": "record_extraction"}`. Claude must respond by
"calling" the tool with schema-conforming arguments — you read the arguments and never
execute anything. This has been the standard reliable pattern for structured extraction.

## 4. Structured outputs (strict schema)

Newer API versions offer native structured outputs — pass a JSON schema and get
guaranteed-valid JSON back. Check
[docs.claude.com](https://docs.claude.com/en/docs/build-with-claude/structured-outputs)
for current availability; where supported, prefer it over pattern 3 for pure extraction.

## Schema design tips (all patterns)

- Flat beats nested; every level of nesting costs reliability.
- Enums for anything categorical — free validation and better accuracy.
- Add a `confidence` or `notes` field rather than letting uncertainty warp data fields.
- For "extract many", ask for an array of objects, and allow `[]` explicitly so empty
  input doesn't produce invented rows.
- Field *names* are prompts: `severity_1_to_5` outperforms `sev`.

## Always validate anyway

Parse, validate against the schema (pydantic/zod), and on failure retry once with the
validator error appended: "Your previous output failed validation: <error>. Return
corrected JSON only." One retry with the error message recovers the vast majority of
failures. Log the failures — they point at schema/prompt fixes.
