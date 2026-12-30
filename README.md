# mastra-discord

This repo is where the `@mastra/discord` channel provider was built. It now
ships from the Mastra monorepo, so use the published package:

```bash
npm install @mastra/discord
```

- Source: [`channels/discord`](https://github.com/mastra-ai/mastra/tree/main/channels/discord) in `mastra-ai/mastra`
- Guide: [mastra.ai/integrations/channels/discord](https://mastra.ai/integrations/channels/discord)
- Package: [`@mastra/discord` on npm](https://www.npmjs.com/package/@mastra/discord)

## History

The provider was opened upstream as
[mastra-ai/mastra#21177](https://github.com/mastra-ai/mastra/pull/21177) and
merged on 2026-09-24 as
[#25002](https://github.com/mastra-ai/mastra/pull/25002), a rebase of #21177.
The original standalone build is on the `feature/discord-channel-wrapper`
branch.

## What this repo is for now

Follow-up contributions to Mastra's Discord support, tracked with beads
(`bd ready`). The open item is a `DiscordProvider` reference page for the
Mastra docs, to match the Slack and Telegram reference pages.
