# Next Steps: GitHub Publish + OpenAI Application

This file is the handoff checklist for publishing the cleaned OSS build and completing the OpenAI Codex for Open Source application.

## 1. Create The GitHub Repository

Open this URL in the logged-in Chrome browser:

```text
https://github.com/new?name=goodhr-oss-public&description=Open-source%20Chrome%20extension%20for%20HR%20candidate%20screening%20workflows&visibility=public
```

Use these settings:

- Repository name: `goodhr-oss-public`
- Description: `Open-source Chrome extension for HR candidate screening workflows`
- Visibility: Public
- README: Do not add
- .gitignore: Do not add
- License: Do not add

After clicking "Create repository", copy the final repository URL. It should look like:

```text
https://github.com/<your-github-username>/goodhr-oss-public
```

## 2. Push The Local Repository

After the empty GitHub repository exists, run this from the project folder:

```bash
git remote add origin https://github.com/<your-github-username>/goodhr-oss-public.git
git branch -M main
git push -u origin main
```

If GitHub asks for authentication, use the same logged-in GitHub account or a GitHub personal access token with repository push access.

Prepared local paths:

- Project folder: `/Users/langlixiaobaitiao/Documents/goodhr-oss-public`
- Clean publish archive: `/Users/langlixiaobaitiao/Documents/goodhr-oss-public.zip`

The Git push route is preferred because it preserves commit history. The zip archive is a clean fallback package if you need to inspect or upload the files manually.

## 3. OpenAI Application Fields

Application URL:

```text
https://openai.com/ja-JP/form/codex-for-oss/
```

Recommended answers:

### GitHub Username

Use the username from the new repository URL.

### Repository URL

```text
https://github.com/<your-github-username>/goodhr-oss-public
```

### Maintainer Role

```text
Primary maintainer / project creator
```

### Project Description / Why This Project Should Be Supported

```text
GoodHR Assistant is an open-source Chrome extension for HR candidate screening workflows on Chinese recruiting platforms. Recruiters often repeat the same manual screening, filtering, and outreach steps across multiple job boards. This project makes that workflow configurable and auditable with browser-side automation, keyword filtering, per-position settings, platform-specific parsers, and optional AI-assisted candidate fit evaluation.

The project targets a real operational workflow used by small recruiting teams and independent HR users. The codebase already includes multiple site adapters, a Manifest V3 extension architecture, AI configuration, resume workflow support, local storage, and UI controls. Codex support would help improve parser reliability, documentation, privacy defaults, tests, and the transition from a single-maintainer project into a more maintainable public open-source project.
```

### How Codex / API Credits Would Be Used

```text
I would use Codex and OpenAI API credits to refactor the platform parser architecture, add tests for parser utilities and AI decision formatting, improve contributor documentation, build a self-hosted sync backend reference implementation with clear privacy boundaries, review privacy/security-sensitive code paths, and improve AI prompt evaluation for candidate-job matching while keeping the project local-first by default.
```

### Existing Evidence

```text
This GitHub repository is a cleaned public OSS release prepared from an actively maintained Gitee project: xxooxx8/good-hr-ai-js. The source project is public, Apache-2.0 licensed, created on 2025-09-26, and was pushed recently on 2026-06-23. The local code history includes ongoing platform support work for 58.com, Liepin, Boss Zhipin, and other recruiting sites.
```

### OpenAI Organization ID / API Credits

Use the organization ID from the user's OpenAI Platform account if the form requires it. If no API org exists yet, create or select the default organization in the OpenAI Platform account before submitting.
