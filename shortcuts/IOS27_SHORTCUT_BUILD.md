# iOS 27 Shortcut validation guide

## Important
Shortcuts search actions are not equivalent to a documented, guaranteed full-thread export API. The names and output properties below must be confirmed in the Shortcuts action picker on the installed iOS point release. Do not treat this guide as proof of complete-history retrieval.

## Inspect actions first
1. Open Shortcuts → + → Add Action.
2. Search for **Find Conversations**. If present, inspect its filters and output variables. Record whether it exposes stable conversation identity, participant list, group status, and last-message data.
3. Search for **Find Messages**. Inspect its filters and output fields. Determine whether the action can be constrained to the exact conversation object returned by Find Conversations, rather than merely matching participant names or message text.
4. Check whether results expose sender, date, body, direction, attachment metadata, reactions, and unique IDs. If a field is absent, leave it unknown; never infer it.
5. Create a test thread with unique phrases and known first/last messages, then compare results manually.

## Safe validation workflow
- Use a unique, unambiguous conversation match if the action supports it.
- If only participant-based filtering is available, do not claim exact thread identity when multiple threads share participants.
- Apply date bounds only if the action supports them and test inclusive/exclusive boundary behavior.
- Sort results by date only if a supported sorting control exists; otherwise inspect order and sort in the PWA after export.
- Export only fields that actually exist in the action output. Keep original body text unchanged.
- Record returned count, requested date interval, earliest/latest timestamp, any limit warnings, and whether the user manually checked source coverage.
- If the result list indicates more results, an execution error, or a cap, mark the archive incomplete.

## Save JSON
Use available Dictionary / Text / file actions only after inspecting their actual input types in Shortcuts. Build a JSON object matching [the schema](../importer/SCHEMA.md), then save it through a supported Files action to an on-device folder. If the action output cannot be serialized without loss, export a simpler CSV or TXT and do not invent metadata.

## Import into Message Vault
Open Message Vault in Safari or its Home Screen web app, choose Import Messages, and select the exported file from Files.

## Not supplied
A genuine .shortcut binary is intentionally not included. Create and share a Shortcut from Apple's Shortcuts app if your own action catalog and tests confirm it works.
