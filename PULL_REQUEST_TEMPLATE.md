<!-- Thank you! Small PRs are easiest to review. English, 日本語 or 中文 are all fine. -->

**What and why**

<!-- What does this change, and why is it needed? Link the issue if there is one (Fixes #123). -->

**How I checked it**

- [ ] Biz AI: `pnpm test` and `pnpm validate` pass
- [ ] biz-ai-agent: `npm test` passes (and `npm run e2e` if it touches DSH, the gateway or chat)
- [ ] Docs only (no code change)

**The rules every change keeps** (see `CONTRIBUTING.md` in the repository)

- [ ] The AI still never confirms, approves or pays: its only write is a proposal a person accepts
- [ ] No personal data in events, notifications, tests or examples (fictional data only)
