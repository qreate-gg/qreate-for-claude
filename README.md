# Qreate for Discord

**Run your Discord server from a conversation.** Tell Claude what your community needs. Qreate reads your server, shows
you the exact changes, and builds them after your yes.

[Website](https://qreate.gg) · [Documentation](https://docs.qreate.gg) · [Community](https://discord.gg/qreate) · [Support](https://qreate.gg/support)

[![The Discord plugin for Claude](https://qreate.gg/brand/claude-plugin/cover.png)](https://qreate.gg/claude-discord-plugin)

## What you can say

| You say | What happens |
| :-- | :-- |
| "Show me three naming styles for my channels." | Three looks for your sidebar, drawn with your own channel names. |
| "Set up a corner for our artists, with a gallery and a role they can pick." | A plan with every channel and role on it, ready for your yes. |
| "What are people talking about in #general?" | The mood, the themes and the questions that still wait for an answer. |
| "Write an announcement for Friday's tournament with a Join button." | A designed post with a preview, sent when you say so. |
| "Any new support tickets?" | The open ones in one line each, with a reply drafted in the member's language. |
| "Who deleted #events yesterday?" | The audit log, read for you: who, what and when. |
| "Greet every new ticket for me, day and night." | A standing order by your rules, with a receipt for every action. |

## Eight skills

| Skill | What Claude learns from it |
| :-- | :-- |
| [get-started](skills/get-started/SKILL.md) | The first visit: connect a server, add the Qreate bot, make one small change together. |
| [design-discord-server](skills/design-discord-server/SKILL.md) | Naming styles, starting layouts and role palettes, built in short approved stages. |
| [automate-community](skills/automate-community/SKILL.md) | Welcome flows, reminders, events, ticket panels, alerts and standing orders. |
| [post-announcements](skills/post-announcements/SKILL.md) | Posts that look designed, with an embed, buttons and a picture. |
| [community-pulse](skills/community-pulse/SKILL.md) | What members talk about, what went unanswered, and the ticket desk. |
| [keep-the-peace](skills/keep-the-peace/SKILL.md) | Who did what, AutoMod rules, and member actions you approve in Qreate. |
| [present-the-result](skills/present-the-result/SKILL.md) | A designer's handover: server map, role colours, what runs by itself, how to undo. |
| [talk-to-the-team](skills/talk-to-the-team/SKILL.md) | Write to the people behind Qreate and read their answer in the chat. |

## Getting started

Open [Qreate for Discord in Claude](https://claude.ai/customize/plugins/id/a9c90729-0915-4e73-acb6-fd540b3b98d1%40anthropic-plugin-directory?via=directory), add it and sign in with Discord. Then ask:
*"Show the Discord servers I can manage with Qreate."*

You need a Qreate account and a Discord server you administer. Claude walks you through adding the Qreate bot.

## You hold the keys

- **See it first.** Every channel, role, message and setting is on the list before it happens.
- **Your yes decides.** Changes wait for a separate yes. Member actions are approved by you, signed in to Qreate.
- **Put it back.** Supported settings return with one request, using the receipt of the change. Channels and roles that were created stay for you to keep or remove.

## What it sends and where

The plugin is made of readable text files and one connection: the Qreate MCP server at `https://mcp.qreate.gg/mcp`, over
HTTPS, with OAuth sign-in to your Qreate account. All work happens on that server.

- Qreate reads the Discord server you pick: its channels, roles and module settings.
- Channel messages are read when you ask for a channel, and are shown to you in the chat. Qreate keeps no copy of them.
- When you write to the Qreate team, the letter you approved is sent to our support desk.
- Approved changes are made by the Qreate bot, within your own Discord permissions.

[Privacy](https://qreate.gg/legal/privacy) · [Terms](https://qreate.gg/legal/terms) · Security reports: [qreate.gg/support](https://qreate.gg/support)

## More from Qreate

[Qreate for Discord MCP](https://github.com/qreate-gg/qreate-gg-mcp): the same connection for ChatGPT, Cursor and other clients.

Copyright 2026 Qreate Systems. Independent from Discord and Anthropic; their names and marks belong to them.
