# All.3 — AI Workspace

All.3 is an independent, mobile-friendly AI workspace prototype with a public interface for AI chat, image generation, video generation, voice/audio, research and connectors.

## Current status

The current commit contains a **front-end prototype**. Navigation and demo interactions work, but live AI inference, image/video/audio generation, web research and third-party connectors are not connected yet. The interface clearly labels these as not configured.

## Front-end files

- `index.html` — workspace structure and views
- `styles.css` — responsive dark interface
- `app.js` — navigation and prototype interactions

## Publish the front end with GitHub Pages

1. Open repository **Settings → Pages**.
2. Under Build and deployment, choose **Deploy from a branch**.
3. Select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the site.

GitHub Pages hosts only this static front end. It does not run the AI backend or protect provider secrets.

## Next engineering milestones

1. **Backend + model gateway:** server-side API for chat, streaming, model selection, provider adapters, quotas and abuse protection. Never put API keys in browser JavaScript or public repository files.
2. **Anonymous session privacy:** cryptographically random session cookies with HttpOnly, Secure and SameSite settings. Enforce ownership on every conversation, file and connector request. Add rate limits, retention controls and safe logging. Clearing browser data may end an anonymous session; this is not a promise of absolute privacy.
3. **Image/video/audio providers:** server-side adapters, job status, file storage and cost controls. Generation may incur costs.
4. **Connectors:** OAuth flows, encrypted server-side token storage, least-privilege scopes, disconnect/revoke flows and per-session/account isolation. Planned: Google Drive, Gmail, Google Calendar, GitHub, Notion and MCP-compatible tools.
5. **Research + files:** search provider, citations, secure uploads, document parsing and permission checks.
6. **Production readiness:** HTTPS, CSRF protections, CORS allowlists, validation, content safety, monitoring, backups and security review.

## Privacy

The current UI runs in the visitor's browser and has no account login. It does not yet provide server-backed chat history or account connectors. A production no-signup product still needs secure session management and strict isolation between visitors. Do not claim private account data is protected until the backend and authorization tests exist.

## License

No license has been added yet. Repository visibility does not automatically grant permission to reuse the code.
