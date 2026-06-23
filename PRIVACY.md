# Privacy Notes

GoodHR Assistant runs as a browser extension on recruiting websites. That means it may process candidate profile text, resume links, and recruiter workflow data visible in the browser.

## Public Build Defaults

- Remote sync is disabled by default because `API_BASE` is empty in `config.js`.
- Phone, WeChat, and resume collection toggles are off by default.
- API tokens are provided by the user and stored in Chrome local storage.
- No sample user profile JSON is included in this public build.

## User Responsibilities

Users should only run this extension where they have permission to process recruiting data. Before enabling contact or resume collection, confirm that the workflow complies with applicable privacy rules, platform terms, and employer policies.

## Maintainer Notes

If you enable a self-hosted backend, document:

- what data is sent to the backend
- how long data is retained
- who can access it
- how users can delete stored configuration
- how API tokens and candidate data are protected
