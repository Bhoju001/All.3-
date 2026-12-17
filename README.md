# All.3 — Independent AI Workspace

All.3 is a mobile-friendly, provider-independent AI workspace prototype. The goal is one place for AI chat, image/video/audio creation, research, file workflows and connectors, with open-source models prioritised to keep costs controllable.

## Included in this repository

- AI Assistant interface with chat composer and starter prompts
- Image Studio prompt builder
- Video Studio prompt builder
- Voice & Audio workspace
- Research Hub
- Connector Hub (Google Drive, GitHub, Gmail, Calendar, Notion and MCP/custom API placeholders)
- Model Hub for language, image, video and audio model adapters
- AI Agents workspace for creating and managing agent profiles
- Responsive layout for mobile and desktop

## Honest implementation status

This is a **front-end prototype**, not a production AI service yet. The UI navigation works, but live model inference, generated media, research search, OAuth connections, file storage, accounts and secure chat history are not implemented. No API keys are included and no paid generation is enabled.

## Publish with GitHub Pages

A GitHub Actions workflow in `.github/workflows/deploy.yml` publishes the static site from the `main` branch. After the first workflow run succeeds, the public site should be available at:

`https://bhoju001.github.io/All.3-/`

If GitHub Pages is not enabled for the repository, enable it in **Settings → Pages → Build and deployment → GitHub Actions**. The workflow may request Pages enablement automatically; repository permissions can still require owner action.

## Architecture roadmap

1. **Backend gateway:** Node.js or Python API, provider adapters, streaming, model routing, quotas, abuse protection and request validation.
2. **GPT-style assistant layer:** conversation orchestration, tool calling, multimodal inputs, file analysis, optional memory and citations. This is a capability roadmap, not a claim of parity with proprietary models.
3. **Open-source first:** connect language/image/video/audio models through swappable inference adapters. Open weights do not make hosted GPU compute, storage or bandwidth free.
4. **Media jobs:** asynchronous job queue, progress/status polling, output storage, retention and per-user cost limits.
5. **Connectors:** OAuth authorization, encrypted server-side token storage, least-privilege scopes, revoke/disconnect and strict user/session isolation.
6. **Security:** HTTPS, HttpOnly/Secure/SameSite session cookies, CSRF protection, CORS allowlists, rate limiting, secret management, audit-safe logs and security testing.

## Privacy and security

The current front end does not require login and does not send chat prompts to a model. It has no server-backed accounts or private history. A public static website cannot securely store provider secrets. Never put API keys, passwords or OAuth tokens in HTML, JavaScript or GitHub commits. Production connectors must be authorized by the user and handled on a secure backend.

## License

No open-source license has been added. Public visibility does not by itself grant reuse rights.


## AI Agents

The AI Agents screen lets you create and delete as many agent profiles as browser storage can support. Profiles are saved locally in that browser. Each agent can be assigned a voice selected from the device/browser's available speech-synthesis voices, with a local preview. **Voice selection currently uses the device/browser's built-in speech synthesis for local previews; it is not a connected cloud voice service. Agents do not execute tasks yet**: orchestration, parallel execution, model/tool permissions, shared memory, run history and backend persistence require future backend work. There is no infinite compute; actual runs must respect provider quotas, safety limits and cost controls.
