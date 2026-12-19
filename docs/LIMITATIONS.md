# Limitations and safety boundaries

- This PWA cannot read Apple's Messages database. It processes only files the user explicitly selects.
- iOS Shortcuts action availability and output fields vary by iOS release. Find Conversations / Find Messages must be checked on the exact device. A message search result does not prove full conversation coverage.
- Do not label an archive complete unless the source workflow provides a verifiable count and range, and the user independently checks the first/last messages and thread identity.
- Attachments are represented only by metadata available in the import. This app does not fetch attachment bytes.
- Group-chat sender identity and direction must be validated from source data.
- TXT parsing is a simple best-effort fallback. JSON is recommended.
- Clipboard writes may be blocked or limited by Safari; the app falls back to a TXT download.
- PDF uses the browser print dialog; choose Save to Files / Save as PDF if offered.
- No physical iPhone validation is claimed by this repository.
