# GoodHR Assistant

GoodHR Assistant is an open-source Chrome extension for HR candidate screening workflows on Chinese recruiting platforms. It helps recruiters organize job criteria, scan candidate cards, run keyword-based matching, and optionally use an AI model to evaluate candidate fit against a written job description.

The public OSS build is local-first by default. It does not include the private sync backend, user data examples, trial logic, or production configuration from the original internal build.

## Why This Project Exists

Recruiters often repeat the same screening and outreach steps across multiple job boards. GoodHR Assistant turns those repetitive steps into a browser-side workflow:

- define job groups and screening keywords
- exclude clearly mismatched candidates
- review candidate cards faster
- optionally ask an AI model for fit decisions
- export or collect resume-related workflow data when the user explicitly enables it

The goal is to make HR automation auditable, configurable, and easier for small teams to adapt.

## Supported Sites

- Boss Zhipin
- Lagou
- Zhaopin
- Liepin
- 58.com employer pages

Site support is implemented through separate parsers under `content_scripts/sites/`, so maintainers can update one platform adapter without rewriting the whole extension.

## Features

- Chrome Extension Manifest V3 implementation
- Keyword and exclusion-keyword screening
- Per-position configuration
- Randomized delay controls for safer manual-supervised workflows
- AI-assisted candidate fit evaluation through a user-provided API key
- Platform-specific content scripts for major Chinese recruiting sites
- Optional resume download workflow
- Local browser storage for settings and logs

## Privacy Defaults

The public build defaults to local storage and disables remote backend configuration. Contact detail collection options are off by default.

Before using this extension on real recruiting data, review:

- the permissions in `manifest.json`
- the communication collection settings in the popup
- your target recruiting platform terms
- your local privacy and employment compliance obligations

See [PRIVACY.md](PRIVACY.md) for more detail.

## Installation

1. Open Chrome and go to `chrome://extensions/`.
2. Enable Developer Mode.
3. Click "Load unpacked".
4. Select this project folder.
5. Open a supported recruiting platform and use the GoodHR popup.

## AI Configuration

The extension includes a SiliconFlow-compatible default endpoint in `config.js`, but the API token is never bundled. Users must provide their own API key in the popup.

You can adapt the AI call in `popup/index.js` and `content_scripts/index.js` for any model provider with a compatible chat completion API.

## Project Structure

```text
.
├── manifest.json
├── background.js
├── config.js
├── popup/
│   ├── index.html
│   └── index.js
├── content_scripts/
│   ├── index.js
│   ├── resume_downloader.js
│   └── sites/
├── utils/
├── icons/
└── sounds/
```

## Open Source Status

This repository is prepared from an actively maintained private/Gitee codebase and cleaned for public collaboration. The original project has been maintained since 2025 and currently focuses on Chinese HR workflows.

Planned open-source work:

- add a self-hosted sync backend reference implementation
- add unit tests for parser utilities
- document site parser contracts
- add issue templates for broken platform selectors
- improve English documentation for international contributors

## License

Apache License 2.0. See [LICENSE](LICENSE).
