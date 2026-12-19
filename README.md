# Message Vault

A privacy-first, local-only Progressive Web App for importing, viewing, copying and exporting message transcript archives selected by the user.

## Important iOS boundary

The PWA does not access the Messages database and cannot read chat history from Safari. iOS Shortcuts may expose message-search actions depending on the installed iOS release, but their record fields, thread identity, result limits, attachment behavior and completeness must be verified on-device. Do not assume a Shortcut query equals a complete conversation export. The PWA accepts files supplied by the user; it never uploads message content.

No genuine Shortcut binary or mobileconfig profile is included. Create and share the Shortcut from Apple Shortcuts after checking the guide, and use Safari's Add to Home Screen for installation.

## Features

- Import JSON (preferred), CSV or TXT files locally.
- Preserve duplicate messages and sort by timestamps where available.
- View and search an imported transcript.
- Copy the complete transcript, no timestamps, no sender labels, incoming-only, outgoing-only or selected date range.
- Export TXT, CSV, JSON, HTML and PDF locally.
- Save an archive only after an explicit action (IndexedDB).
- Delete saved archives and clear the current import.
- Offline app shell after first successful load.

## Deploy to GitHub Pages

1. In repository Settings → Pages, choose **GitHub Actions** as the deployment source.
2. Push to `main` or manually run the workflow named **Deploy Message Vault to GitHub Pages**.
3. When the Pages deployment succeeds, open the deployment URL in Safari.
4. Use Share → Add to Home Screen.

The included workflow is `.github/workflows/pages.yml`.

## iPhone-first Shortcut notes

Read [shortcuts/IOS27_SHORTCUT_BUILD.md](shortcuts/IOS27_SHORTCUT_BUILD.md) and [docs/IOS27_SETUP.md](docs/IOS27_SETUP.md). Apple Shortcuts capabilities can differ by point release. Validate message fields, direction, conversation disambiguation, date boundaries, count limits and group-thread behavior against known messages before relying on an export.

## Data format

See [importer/SCHEMA.md](importer/SCHEMA.md) and [examples/synthetic-conversation.json](examples/synthetic-conversation.json). Unknown fields should be null or omitted. The example data is synthetic.

## Privacy

No analytics, advertisements, trackers, accounts, message APIs, external processing, remote message uploads or automatic sharing are included. Hosting the application on GitHub Pages means the static website itself is downloaded from GitHub; imported content is only processed in the browser unless the user explicitly chooses to save or export it. Browser storage is not Secure Enclave storage.

Read [docs/PRIVACY.md](docs/PRIVACY.md) and [docs/LIMITATIONS.md](docs/LIMITATIONS.md).

## Tests

The project uses Node's built-in test runner. On a development machine, run `npm test`. Synthetic tests are not physical-iPhone validation. See [docs/TESTING.md](docs/TESTING.md).

## Status

The PWA and its local import/copy/export behavior are implemented. The GitHub Pages deployment must still be enabled by selecting GitHub Actions in repository settings. iOS Shortcut retrieval and full-history coverage are **not claimed as verified on a physical device**.
