# Codex For OSS Application Draft

Use this draft for the OpenAI Codex for Open Source application after the GitHub repository URL is created.

## Recommended Project

GoodHR Assistant

## Repository URL

TODO: paste the GitHub repository URL after publishing the cleaned public repository.

## Maintainer Role

Primary maintainer / project creator.

Evidence:

- The source project is maintained under the `xxooxx8/good-hr-ai-js` Gitee namespace.
- The Gitee repository is public, Apache-2.0 licensed, created on 2025-09-26, and was pushed recently on 2026-06-23.
- Local commit history shows ongoing platform support work, including 58.com, Liepin, and parser updates.

## Why This Project Should Be Supported

GoodHR Assistant is an open-source Chrome extension for HR candidate screening workflows on Chinese recruiting platforms. Recruiters often repeat the same manual screening, filtering, and outreach steps across multiple job boards. This project makes that workflow configurable and auditable with browser-side automation, keyword filtering, per-position settings, platform-specific parsers, and optional AI-assisted candidate fit evaluation.

The project is useful because it targets a real operational workflow used by small recruiting teams and independent HR users. The codebase already contains multiple site adapters, a Manifest V3 extension architecture, AI configuration, resume workflow support, local storage, and UI controls. Codex support would help improve parser reliability, documentation, privacy defaults, tests, and the transition from a single-maintainer project into a more maintainable public open-source project.

## How Codex / API Credits Would Be Used

I would use Codex and OpenAI API credits to:

- refactor the platform parser architecture so new recruiting sites can be added safely
- add tests for parser utilities and AI decision formatting
- improve documentation for contributors and non-technical users
- build a self-hosted sync backend reference implementation with clear privacy boundaries
- review privacy and security-sensitive code paths before wider public release
- improve AI prompt evaluation for candidate-job matching while keeping user-provided API keys and local-first defaults

## Short Version

GoodHR Assistant is a maintained Chrome extension for HR candidate screening across Chinese job boards. It combines keyword workflows, platform parsers, and optional AI fit evaluation. I am publishing a cleaned local-first OSS version and would use Codex to make the parser system more reliable, add tests/docs, and harden the privacy/security model for public contributors.
