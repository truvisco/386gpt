# 386GPT

## Goal

386GPT is a self-hosted, DOS-inspired AI chat interface backed by the Hermes agent gateway. It gives people a private workspace where they can talk to a real AI agent, watch its tool calls, approve risky actions, and keep durable conversation history. It is for users who want local or private AI assistance with real tools, while keeping each account's files and runtime isolated.

## Existing Features

- **Retro chat UI**: A React, TypeScript, and Vite frontend using the BOOTSTRA.386 theme, with streaming replies over WebSockets and a bookmarkable `/conversations/<id>` URL for each thread.
- **Durable conversations**: Threads and messages are stored in SQLite. Messages continue on the backend when the browser disconnects, and reloading or using browser history restores the correct chat.
- **Hermes gateway integration**: A messaging channel plugin sends messages through the Hermes lifecycle, so a profile keeps its model, provider, tools, memory, skills, and commands. Commands such as `/status`, `/context`, `/new`, `/stop`, and `/sethome` are supported.
- **Agent activity panel**: Shows the real host and gateway profile, available skills, tool arguments and results, pending approvals, and controls to stop or steer an active run.
- **Google sign-in with isolated accounts**: The Go API handles Google OAuth. Each account gets private conversations and its own non-root Hermes container, state, and workspace. Health checks and capacity guards protect the host.
- **Home channel support**: The first conversation that receives a regular message becomes the account's home channel, and `/sethome` changes it.
- **Multiple runtimes**: Development configs can map conversations to a local runtime or a remote inference host, with per-conversation pinning.
- **Test coverage and smoke checks**: Go tests cover accounts, access, OAuth, runs, store, and LLM behavior. Node smoke scripts test WebSocket connectivity and a real multi-turn coding workflow against the Hermes host.
- **Deployment tooling**: Docker isolation files, systemd units, tenant broker scripts, Cloudflare Access and DNS setup scripts, and Jenkins pipeline support.

## Next Steps

- **Conversation search and organization**: Add full-text search, pinning, archiving, and bulk cleanup. The API already supports rename and delete, so extend the UI and storage to help heavy users find old threads quickly.
- **Attachments and context tools**: Let users upload files, paste screenshots, and link repositories directly in the composer. This makes the coding assistant useful for tasks that need logs, images, or documents.
- **Model and profile picker**: The API exposes runtime information, but the UI does not let users choose a model, profile, or runtime per conversation. Add a picker with clear health and capability labels.
- **Usage and capacity dashboard**: Show per-account container status, disk use, run counts, and limits. This helps operators manage capacity and lets users see why a workspace is slow or paused.
- **Reliable coding benchmark**: The README notes that one model profile failed the real coding acceptance test. Turn these checks into a scored, repeatable benchmark per profile and show the results so users can pick a dependable model.
- **Mobile-friendly PWA mode**: Add a responsive layout, installable app manifest, and offline transcript access so users can check long-running agent work from a phone.
- **Workspace onboarding and templates**: Add a guided setup for keys, provider choice, and starter prompts, plus reusable workspace templates for common coding and operations tasks.
- **Sharing and approvals for teams**: Add read-only share links, team workspaces, and approval policies so more than one person can review or resume an agent task safely.
