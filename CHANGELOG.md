# Changelog

## Unreleased

- Threads posts and replies take up to 20 images or videos, where content writes stopped at 10. The CLI needs `maeve-cli` 0.23.0 or later; older versions refuse more than 10 on a reply.
- Document time slots, the queue and evergreen posts: the `time-slots:*`, `queue:*` and `evergreen:*` commands (needs `maeve-cli` 0.23.0 or later). Pausing an account and shuffling its queue need confirmation.
- Document Instagram's AI info label (`settings.is_aigc: true`) for AI-generated posts, carousels, Reels (including trial Reels) and Stories. For notification publishing, add it in Instagram instead.
- Document auto DMs end to end. The CLI gains the `auto-dms:*` commands (needs `maeve-cli` 0.22.0 or later) and MCP the matching `inbox_automation.*` operations: create a rule off, have it wait for a scheduled post, preview it, switch it on, then read its activity, stats, skips and collected emails. Enable, delete and create with `--enable` need confirmation; collected emails are personal data, so pull them only when asked.
- TikTok photo posts take up to 35 images, where content writes stopped at 10. `contentMedia` accepts 35 attachments for `tiktok`, 20 for `instagram`, `linkedin` and `linkedin-page`, and 10 for every other platform. The CLI needs `maeve-cli` 0.21.1 or later; older versions refuse more than 20.
- Document Planning document pages: listing navigation, creating, writing, deleting and restoring pages, changing a table's configuration, and moving and reordering rows.
- Maeve no longer has Strategy bets or retros, so the skill drops the `strategy:bet*` and `strategy:retro*` commands, the bet and retro tools, and the bet confirmations. Strategy is Foundation, platforms and Goals.
- Call the Workbench "Planning", its new name in the app. The `workbench:*` commands and `workbench.*` tools keep their names.
- Meet the Claude plugin directory's policy: `AGENTS.md` is now `CONTRIBUTING.md`, `CLAUDE.md` and the Codex TOML example are gone, and the README and skill point to the maeve-cli documentation for API keys instead of naming the environment variable.
- Document video covers on every platform: one cover per video (`contentMedia[0].cover`, an image or a frame), the `videoCover` capability that says where it applies, and the `publishWarnings` entry when a cover could not be applied.
- `cover` is now a typed object, `{ coverMediaId?, thumbOffsetMs? }` or `null`. The public API still drops unknown keys inside it; MCP and the in-app agent refuse them. Saving rejects a cover that is not an image or a frame past the end of the video.
- Pinterest video Pins no longer need a cover; without one they use the video's poster or first frame.
- Document Google Ads through MCP: the `ads.google.*` reads, changing a Search or Performance Max campaign with a preview, and creating one behind an approval.
- A CLI browser login now lasts 90 days from its last use, so a terminal in regular use stays signed in. This needs `maeve-cli` 0.18.0 or later; older versions stop using a login on the date saved when it was made.
- Document LinkedIn link posts and document posts (`settings.linkedinLinkUrl`, `linkedinLinkTitle` and `linkedinDocumentTitle`), and uploading or importing PDF, Word and PowerPoint files through MCP.
- Document `analytics.get_content_performance`, which compares posts by post type, media format or taxonomy, and the post type and media format filters on post analytics. The CLI's `analytics:content-performance`, `--post-type` and `--media-format` need `maeve-cli` 0.19.0 or later.
- Document the Instagram auto DM rule fields `flow`, `trackLinkClicks` and `isDraft`, and the CLI's `analytics:import-history` and `content:versions` commands.
- Document Instagram posts and carousels of up to 20 images and videos, caption polls (`settings.pollOptions`, `pollDurationExtended`) and Story captions (`settings.storyCaption`).
- Shorten the skill: one home for each rule, playbooks reduced to the facts the command tables do not give, and CLI version requirements gathered in one section. A schedule time may omit its offset where the surface reads it in the workspace timezone, and the confirmation list matches the commands that need `--yes`.

## 1.1.3

- Match the canonical skill to the current server and `maeve-cli` 0.16.0, including the review request and decision shapes, reaction values and label group deletion.
- Note that `content.create_draft` schedules when given `scheduledAt`, and that creating a Meta ad with `ACTIVE` status or deleting Meta ad entities needs confirmation.
- Correct platform rules: LinkedIn accepts up to 20 attachments through MCP and the API, published caption edits cover Facebook, LinkedIn and LinkedIn Page, TikTok posts are always public, and Instagram product lookup is not available outside the app.
- Explain times without an offset: MCP uses the workspace timezone, and the CLI and public API require an offset.
- State each rule once and read platform settings from live capability fields instead of copied tables.

## 1.1.2

- Explain stateless MCP reconnection and retain saved resource IDs when recovering uncertain writes.
- Align CLI command and confirmation references with maeve-cli 0.13.2.
- Clarify the separate four-tool and OpenAI connections, and use the maevesocial GitHub organization in installation references.

## 1.1.1

- Note that X Article images, inline and cover, must be 5 MB or less, which is the most X accepts.

## 1.1.0

- Document X Articles: the `articles.*` MCP operations and `articles:*` CLI commands for creating and updating long-form X posts with a cover and inline Media Room images, running their lifecycle through the content operations, and sending them to X drafts.
- Require `maeve-cli` 0.13.0, which adds the `articles:*` and `ads:*` command groups.
- Match the canonical skill, including TikTok Commercial Music Library clips on Business photo posts.

## 1.0.0

- Add one portable Agent Plugins v1 package for Cursor, Grok Build, Qwen Code, Codex and compatible clients.
- Add a native Gemini CLI extension manifest and installation guidance for every supported agent.
- Move the shared Maeve skill to the repository root so each package uses one maintained source.
- Describe the current four-tool hosted MCP catalog and Maeve Social workflows across content, media, analytics, tasks, reviews, strategy and inbox automation.

## 0.7.6

- Align the CLI reference with the canonical `maeve-cli` 0.12.4 root command surface, including Calendar, content-root and Strategy workflows.
- Remove retired archive and restore commands, and document the current deletion, Bin and scheduling-reversal semantics.
- Require CLI 0.12.4 for CLI workflows, add the Strategy Retro reads, and document the current confirmation-gated commands.

## 0.7.5

- Publish the scheduler skill rewrite for the four-tool MCP catalog. The 0.7.4 artifact shipped before that rewrite landed, so installed copies still told agents to call the retired `list_workspaces`, `create_draft_content` and `get_integration_options` tool names. The server returns `not_found` for those as tool names and `validation` as operation IDs, so an agent following the old skill failed on its first MCP call.
- The skill now describes the actual surface: four generic tools, `maeve_search`, `maeve_details`, `maeve_read` and `maeve_write`, with read and write executed as `{ operationId, input }`.
- Document catalog discovery as a two-step flow. Searching without a workspace returns almost nothing, because operations whose catalog entry requires workspace context are filtered out. Resolve `workspace.list` first, then search again with the selected workspace.
## 0.7.4

- Refresh content-model guidance through Google Business Profile, including caption overrides, clearing and replacement, thread identities, trial reels, TikTok music and delivery modes.
- Require CLI 0.12.0 for the updated content workflows.

- When the hosted MCP server is configured but not yet connected, point the user at the client's own connect step (`/mcp` in Claude Code, `codex mcp login maeve` in Codex) instead of pasting authorization URLs or falling back to the CLI.
- Only run CLI auth checks when no MCP server is configured.

## 0.7.3

- Correct Codex manifest metadata and align public Maeve Social naming.
- Bring platform capability and installation documentation up to date.
- Add confirmation guidance for inbox automation enablement and task-comment mentions.
- Document the countries where Maeve Social accounts are currently available.
