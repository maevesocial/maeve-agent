# Command reference

Curated from the `maeve-cli` 0.23.0 command surface. Use root `maeve --help` to verify that a command exists; do not use subcommand help as an existence probe. Commands shown with `--yes` need it; [safety-policy.md](safety-policy.md#cli-enforced---yes) has the complete list.

## Contents

- Discovery
- Safe reads
- Task board
- Planning
- Draft and low-risk mutations
- Scheduling and publishing
- Auto DMs
- Destructive or broad actions
- Approvals and client reviews
- Analytics, reports and history imports
- Instagram competitor research
- Older CLI versions

## Discovery

Start here before any mutation:

```bash
maeve auth:status
maeve auth:login
maeve auth:whoami
maeve auth:logout
maeve workspaces:list
maeve workspaces:members --workspace <workspaceId>
maeve integrations:list --workspace <workspaceId>
maeve integrations:capabilities --workspace <workspaceId> --integration <integrationId>
maeve integrations:options --workspace <workspaceId> --integration <integrationId> --key <optionKey>
```

If the user named no workspace, choose one only when a single workspace is clearly the target; otherwise ask. Option bodies for `integrations:options --json <file>` are in [integration-capabilities.md](integration-capabilities.md#commands).

## Safe reads

These commands read state and are usually safe to run after auth/workspace discovery:

```bash
maeve content:list --workspace <workspaceId>
maeve content:get --workspace <workspaceId> --id <contentId>
maeve content:versions --workspace <workspaceId> --id <contentId>
maeve content:roots:list --workspace <workspaceId>
maeve content:roots:get --workspace <workspaceId> --id <rootId>
maeve articles:list --workspace <workspaceId>
maeve articles:get --workspace <workspaceId> --id <contentId>
maeve content:failed-count --workspace <workspaceId>
maeve media:list --workspace <workspaceId>
maeve media:list --workspace <workspaceId> --state deleted
maeve media:get --workspace <workspaceId> --id <mediaId>
maeve media:download-url --workspace <workspaceId> --id <mediaId>
maeve media:view-url --workspace <workspaceId> --id <mediaId>
maeve media:folders:list --workspace <workspaceId> --parent-id root
maeve media:folders:get --workspace <workspaceId> --id <folderId>
maeve media:folders:path --workspace <workspaceId> --id <folderId>
maeve media:labels:list --workspace <workspaceId>
maeve taxonomy:labels --workspace <workspaceId>
maeve taxonomy:pillars --workspace <workspaceId>
maeve taxonomy:formats --workspace <workspaceId>
maeve hashtags:list --workspace <workspaceId>
maeve analytics:summary --workspace <workspaceId> --days 30
maeve analytics:health --workspace <workspaceId> --integration <integrationId>
maeve analytics:posts --workspace <workspaceId> --integration <integrationId> [--post-type post,reel] [--media-format video,carousel]
maeve analytics:posts-aggregate --workspace <workspaceId> [--post-type reel] [--media-format video]
maeve analytics:content-performance --workspace <workspaceId> --integration-ids <ids> --dimension mediaFormats --days 30 [--post-type post,reel] [--media-format image,video,carousel]
maeve analytics:post --workspace <workspaceId> --id <contentId>
maeve analytics:demographics --workspace <workspaceId> --integration <integrationId>
maeve analytics:import-history:status --workspace <workspaceId> --integration <integrationId>
maeve competitors:list --workspace <workspaceId>
maeve competitors:posts --workspace <workspaceId> --competitor <igUserId|@username> --sort views --format reels --limit 50
maeve competitors:benchmark --workspace <workspaceId> --competitor <igUserId|@username> --days 90
maeve inbox:threads --workspace <workspaceId>
maeve inbox:messages --workspace <workspaceId> --thread <threadId>
maeve inbox:stats --workspace <workspaceId>
maeve inbox:tags --workspace <workspaceId>
maeve grid:list --workspace <workspaceId> --integration <integrationId>
maeve media:usage-history --workspace <workspaceId> --id <mediaId>
maeve media:labels:usage --workspace <workspaceId>
maeve media:labels:health --workspace <workspaceId>
maeve media:label-groups:list --workspace <workspaceId>
maeve campaigns:list --workspace <workspaceId> --include-phases
maeve campaigns:get --workspace <workspaceId> --id <campaignId>
maeve campaigns:content --workspace <workspaceId> --id <campaignId>
maeve campaigns:phases:list --workspace <workspaceId> --id <campaignId>
maeve calendar:feed --workspace <workspaceId> --start "2026-05-01T00:00:00+10:00" --end "2026-06-01T00:00:00+10:00"
maeve calendar:notes:list --workspace <workspaceId> --start 2026-05-01 --end 2026-05-31
maeve calendar:snapshots:list --workspace <workspaceId>
maeve calendar:snapshots:preview --workspace <workspaceId> --json calendar-snapshot.json
maeve strategy:foundation --workspace <workspaceId>
maeve strategy:platforms --workspace <workspaceId>
maeve strategy:platform:history --workspace <workspaceId> --platform instagram
maeve strategy:goals --workspace <workspaceId>
maeve strategy:goals:metrics --workspace <workspaceId>
maeve strategy:goal --workspace <workspaceId> --id <goalId>
maeve strategy:goal:progress --workspace <workspaceId> --id <goalId>
maeve boosts:list --workspace <workspaceId>
maeve boosts:get --workspace <workspaceId> --id <boostId>
maeve boosts:performance --workspace <workspaceId> --id <boostId>
maeve boosts:ad-accounts --workspace <workspaceId> --integration <integrationId>
maeve boosts:boosted-content-ids --workspace <workspaceId>
maeve boosts:by-content --workspace <workspaceId> --content <contentId>
maeve tasks:list --workspace <workspaceId>
maeve tasks:get --workspace <workspaceId> --id <taskId> --include-comments --include-activity
maeve tasks:for-post --workspace <workspaceId> --post-id <contentId>
maeve tasks:linkable-posts --workspace <workspaceId> --query "launch" --stage drafting
maeve tasks:comments --workspace <workspaceId> --id <taskId>
maeve tasks:activity --workspace <workspaceId> --id <taskId> --limit 50
```

Campaigns and strategy reads are general workspace context. The `boosts:*` reads require the Basic plan, and the CLI leaves the `/v1/boosts` writes off because they spend ad budget. Paid ads, including Meta boosts, run through the `ads:*` group, generated from the shared ads operations: `ads:meta:boosts:create` returns a pending approval and its review URL and creates nothing until the user approves on the Maeve review page; repeat the same request with the approval ID afterwards. `ads:meta:boosts:activate`, `:pause`, `:resume`, `:reconcile` and `:cleanup` manage a created boost. Use root `maeve --help` for the full `ads:*` list.

Standard plan reads:

```bash
maeve content:pending-approval-count --workspace <workspaceId>
maeve approval-workflows:list --workspace <workspaceId>
maeve reviews:list --workspace <workspaceId> --status active
maeve reviews:inbox --workspace <workspaceId> --group your_turn
maeve reviews:summary --workspace <workspaceId>
maeve reviews:get --workspace <workspaceId> --review <reviewId>
maeve reviews:history --workspace <workspaceId>
maeve reviews:history:content --workspace <workspaceId> --content <contentId>
maeve reviews:history:get --workspace <workspaceId> --review <reviewId>
maeve reviews:items:activity --workspace <workspaceId> --review <reviewId> --item <itemId>
```

## Task board

```bash
maeve tasks:create --workspace <workspaceId> --json task.json
maeve tasks:update --workspace <workspaceId> --id <taskId> --json task-update.json
maeve tasks:move --workspace <workspaceId> --id <taskId> --json task-move.json
maeve tasks:delete --workspace <workspaceId> --id <taskId> --yes
maeve tasks:comments:create --workspace <workspaceId> --id <taskId> --json task-comment.json
maeve tasks:checklist:create --workspace <workspaceId> --id <taskId> --json checklist-item.json
maeve tasks:checklist:update --workspace <workspaceId> --id <taskId> --item <itemId> --json checklist-update.json
maeve tasks:checklist:move --workspace <workspaceId> --id <taskId> --item <itemId> --json checklist-move.json
maeve tasks:checklist:delete --workspace <workspaceId> --id <taskId> --item <itemId> --yes
```

- Task mutations require an Editor-or-higher workspace role. Deleted tasks cannot be restored.
- Update payloads carry only changed fields. Assignee and label arrays are full replacement sets. `dueAt` is a `YYYY-MM-DD` date.
- Link a task to content with `postId` on create or update; `tasks:linkable-posts` finds content that can be linked.

## Planning

Planning pages and content tables, such as a monthly plan:

```bash
maeve workbench:navigation:list --workspace <workspaceId> --limit 100
maeve workbench:pages:list --workspace <workspaceId> --type document
maeve workbench:pages:get --workspace <workspaceId> --page <pageId>
maeve workbench:pages:create --workspace <workspaceId> --type document --title "Launch plan" --file plan.md
maeve workbench:pages:update --workspace <workspaceId> --page <pageId> --expected-version <version> --title "Updated plan"
maeve workbench:pages:write --workspace <workspaceId> --page <pageId> --expected-document-version <version> --file plan.md
maeve workbench:pages:delete --workspace <workspaceId> --page <pageId> --expected-version <version> --yes
maeve workbench:pages:restore --workspace <workspaceId> --page <pageId> --expected-version <version>
maeve workbench:tables:update-config --workspace <workspaceId> --page <pageId> --expected-version <version> --json config.json
maeve workbench:rows:list --workspace <workspaceId> --page <pageId> --limit 50
maeve workbench:rows:add --workspace <workspaceId> --page <pageId> --post <postId>
maeve workbench:rows:set-cells --workspace <workspaceId> --page <pageId> --row <placementId> --expected-version <version> --json cells.json
maeve workbench:rows:move --workspace <workspaceId> --page <pageId> --row <placementId> --destination-page <destPageId> --expected-version <version>
maeve workbench:rows:reorder --workspace <workspaceId> --page <pageId> --json entries.json
maeve workbench:rows:remove --workspace <workspaceId> --page <pageId> --row <placementId> --expected-version <version> --yes
maeve workbench:posts:rows --workspace <workspaceId> --post <postId>
```

- Writes require Planning manage access. `workbench:pages:create` defaults to `content_table`; pass `--type document` (with optional `--markdown`, `--html`, or `--file`) to create a document page.
- `workbench:pages:write` replaces a document body using `documentVersion` from `workbench:pages:get`. `workbench:pages:delete` requires `--yes` and moves the page to Trash; `workbench:pages:restore` restores it.
- `workbench:rows:add --post` takes the root `postId` from `content:roots:list`, not the content ID from `content:create`. A post can be on a table once.
- Shared writes take the `version` (or `documentVersion`) from the latest read; on a 409, read again and resend with the new version.
- `workbench:rows:set-cells` replaces the whole cell map keyed by column ID from `workbench:pages:get`.
- `workbench:rows:remove` cannot be undone and keeps the post.

## Draft and low-risk mutations

Prefer draft creation unless the user explicitly asks to schedule or publish:

```bash
maeve content:create --workspace <workspaceId> --json create-content.json
maeve content:update --workspace <workspaceId> --id <contentId> --json update-content.json
maeve content:versions:restore --workspace <workspaceId> --id <contentId> --version-number <number> --expected-version-id <versionId> --expected-updated-at <timestamp>
maeve content:roots:update --workspace <workspaceId> --id <rootId> --json root-update.json
maeve articles:create --workspace <workspaceId> --integration <xIntegrationId> --title "Title" --body article.html [--cover <mediaId>]
maeve articles:update --workspace <workspaceId> --id <contentId> [--title "Title"] [--body article.html --body-version <bodyVersion>] [--cover <mediaId> | --remove-cover]
maeve content:metadata --workspace <workspaceId> --id <contentId> --json content-metadata.json
maeve content:notes --workspace <workspaceId> --id <contentId> --notes "<p>Planning notes</p>"
maeve media:inspect-audio --workspace <workspaceId> --id <mediaId>
maeve media:upload ./image.png --workspace <workspaceId>
maeve media:update --workspace <workspaceId> --id <mediaId> --json media-update.json
maeve media:restore --workspace <workspaceId> --id <mediaId>
maeve media:bulk-restore --workspace <workspaceId> --json media-ids.json
maeve media:folders:create --workspace <workspaceId> --json media-folder.json
maeve media:folders:update --workspace <workspaceId> --id <folderId> --json media-folder.json
maeve media:folders:move --workspace <workspaceId> --id <folderId> --json media-folder-move.json
maeve media:labels:create --workspace <workspaceId> --json media-label.json
maeve media:labels:update --workspace <workspaceId> --id <labelId> --json media-label.json
maeve media:labels:attach --workspace <workspaceId> --id <mediaId> --json media-label-ids.json
maeve media:labels:detach --workspace <workspaceId> --id <mediaId> --json media-label-ids.json
maeve media:labels:merge --workspace <workspaceId> --id <sourceLabelId> --json media-label-merge.json
maeve media:label-groups:create --workspace <workspaceId> --json label-group.json
maeve media:label-groups:update --workspace <workspaceId> --id <groupId> --json label-group.json
maeve media:label-groups:reorder --workspace <workspaceId> --json label-group-order.json
maeve media:label-groups:add-labels --workspace <workspaceId> --id <groupId> --json label-ids.json
maeve media:label-groups:ungroup-labels --workspace <workspaceId> --json label-ids.json
maeve campaigns:create --workspace <workspaceId> --json campaign.json
maeve campaigns:update --workspace <workspaceId> --id <campaignId> --json campaign.json
maeve campaigns:phases:create --workspace <workspaceId> --id <campaignId> --json campaign-phase.json
maeve campaigns:phases:replace --workspace <workspaceId> --id <campaignId> --json campaign-phases.json
maeve campaigns:phases:update --workspace <workspaceId> --id <campaignId> --phase-id <phaseId> --json campaign-phase.json
maeve calendar:notes:create --workspace <workspaceId> --json calendar-note.json
maeve calendar:notes:update --workspace <workspaceId> --id <noteId> --json calendar-note.json
maeve calendar:notes:move --workspace <workspaceId> --id <noteId> --json calendar-note-move.json
maeve strategy:platform:upsert --workspace <workspaceId> --platform instagram --json platform-strategy.json
maeve strategy:goal:estimate --workspace <workspaceId> --json goal.json
maeve strategy:goal:create --workspace <workspaceId> --json goal.json
maeve strategy:foundation:update --workspace <workspaceId> --json foundation-update.json
maeve strategy:goal:update --workspace <workspaceId> --id <goalId> --json goal-update.json
maeve strategy:goal:log-progress --workspace <workspaceId> --id <goalId> --json goal-progress.json
maeve strategy:goal:complete --workspace <workspaceId> --id <goalId>
maeve strategy:goal:reopen --workspace <workspaceId> --id <goalId>
maeve hashtags:create --workspace <workspaceId> --json hashtags.json
maeve hashtags:update --workspace <workspaceId> --id <hashtagGroupId> --json hashtags.json
maeve inbox:note --workspace <workspaceId> --thread <threadId> --json inbox-note.json
maeve inbox:tags:create --workspace <workspaceId> --name "VIP" --color "#2563eb"
maeve inbox:tags:update --workspace <workspaceId> --tag <tagId> --name "New name"
maeve inbox:tags:reorder --workspace <workspaceId> --json inbox-tag-ids.json
maeve inbox:tag-thread --workspace <workspaceId> --thread <threadId> --tag <tagId>
maeve inbox:read --workspace <workspaceId> --thread <threadId>
maeve inbox:unread --workspace <workspaceId> --thread <threadId>
maeve inbox:resolve --workspace <workspaceId> --thread <threadId>
maeve inbox:reopen --workspace <workspaceId> --thread <threadId>
maeve grid:create --workspace <workspaceId> --json grid-item.json
maeve grid:update --workspace <workspaceId> --item <itemId> --json grid-update.json
maeve grid:replace-media --workspace <workspaceId> --item <itemId> --json grid-media.json
maeve grid:set-cover --workspace <workspaceId> --item <itemId> --json grid-cover.json
```

`strategy:foundation:update` replaces whole parts (`audience`, `objective`, `positioning`, `voice`) and leaves out parts as saved. Read with `strategy:foundation` first, edit the part, then send every field of that part; a part missing a field is rejected.

There is no CLI command to set a content workflow status (idea, drafting, and so on); that is set in the app. The CLI only filters by it, with `content:list --workflow-status` / `--workflow-statuses`.

## Scheduling and publishing

These need explicit user intent. Scheduling also needs date, time, and timezone:

```bash
maeve content:schedule --workspace <workspaceId> --id <contentId> --scheduled-at "2026-05-01T10:00:00+10:00"
maeve content:intended-time --workspace <workspaceId> --id <contentId> --scheduled-at "2026-05-01T10:00:00+10:00"
maeve content:intended-time --workspace <workspaceId> --id <contentId> --clear
maeve content:publish --workspace <workspaceId> --id <contentId> --yes
maeve content:published-caption --workspace <workspaceId> --id <contentId> --json published-caption.json --yes
maeve content:retry --workspace <workspaceId> --id <contentId>
maeve content:resolve-publishing-result --workspace <workspaceId> --id <contentId> --json publishing-result.json --yes
maeve content:revert-to-draft --workspace <workspaceId> --id <contentId>
maeve articles:send-to-x-drafts --workspace <workspaceId> --id <contentId> --yes
```

`articles:send-to-x-drafts` writes a draft to the account's X drafts, which X's API cannot delete. Article bodies are HTML files whose images reference Media Room IDs; see the X section of [platform-content.md](platform-content.md).

`content:published-caption` edits already-published provider content. `content:resolve-publishing-result` records only an outcome already verified on the connected platform; it does not publish or retry. `content:retry` can publish externally, so confirm it even though the CLI does not ask for `--yes`. `content:revert-to-draft` cancels scheduling for every scheduled edition of the same root; use its optional JSON scope preconditions when the affected editions need to be fixed explicitly. `content:schedule` and `content:intended-time` take the same optional `--json` preconditions, and `--clear` instead of `--scheduled-at` removes the time. `content:schedule`, `content:publish` and `content:retry` send an idempotency key; after a timeout, retry with the same `--idempotency-key` so the action runs once.

`content:schedule`, `content:intended-time` and `content:create` read a time without an offset in the workspace timezone; the public API rejects a `scheduledAt` without one. Use `content:intended-time` only for a planned publish time that does not schedule the content.

## Auto DMs

An auto DM (an inbox automation rule) answers comments, DMs or story replies on one Instagram account or Facebook Page with public replies and DMs. These commands need the Standard plan and `maeve-cli` 0.22.0 or later. Rule bodies are in [content-payloads.md](content-payloads.md#auto-dms), and what each platform allows in [platform-content.md](platform-content.md#auto-dms).

Reads:

```bash
maeve auto-dms:list --workspace <workspaceId>
maeve auto-dms:get --workspace <workspaceId> --rule <ruleId>
maeve auto-dms:accounts --workspace <workspaceId>
maeve auto-dms:posts:scheduled --workspace <workspaceId> --integration <integrationId>
maeve auto-dms:posts --workspace <workspaceId> --integration <integrationId> [--type reels] [--search "spring menu"] [--cursor <nextCursor>]
maeve auto-dms:posts --workspace <workspaceId> --integration <integrationId> --ids <postId>,<postId>
maeve auto-dms:posts:resolve --workspace <workspaceId> --integration <pageIntegrationId> --link <facebookPostLink>
maeve auto-dms:members --workspace <workspaceId> --integration <integrationId>
maeve auto-dms:activity --workspace <workspaceId> --rule <ruleId> [--status failed] [--limit 50] [--offset 0]
maeve auto-dms:stats --workspace <workspaceId> [--period 7d] [--rules <ruleId>,<ruleId>]
maeve auto-dms:skips --workspace <workspaceId> --rule <ruleId>
maeve auto-dms:emails --workspace <workspaceId> [--integration <integrationId>] [--rule <ruleId>] [--limit 50] [--cursor <nextCursor>]
maeve auto-dms:emails --workspace <workspaceId> --all --csv <file> [--force]
```

Changes that need no `--yes`. None of them starts sending: a rule is created off, an update leaves it on or off as it was, and the preview saves nothing.

```bash
maeve auto-dms:preview --workspace <workspaceId> --json auto-dm.json
maeve auto-dms:preview --workspace <workspaceId> --rule <ruleId> --json auto-dm-update.json
maeve auto-dms:create --workspace <workspaceId> --json auto-dm.json [--idempotency-key <key>]
maeve auto-dms:update --workspace <workspaceId> --rule <ruleId> --json auto-dm-update.json
maeve auto-dms:disable --workspace <workspaceId> --rule <ruleId>
```

Changes that start sending or delete, which need `--yes` once the person has agreed:

```bash
maeve auto-dms:enable --workspace <workspaceId> --rule <ruleId> --yes
maeve auto-dms:create --workspace <workspaceId> --json auto-dm.json --enable --yes
maeve auto-dms:delete --workspace <workspaceId> --rule <ruleId> --yes
```

To set up an auto DM on a post that is not out yet, work in this order:

1. Schedule the post with `content:create` or `content:schedule`.
2. Run `auto-dms:accounts` and read the account's `sendsLinkButtons` and `checksFollows`, so the rule asks only for what the account can send.
3. Run `auto-dms:posts:scheduled --integration <integrationId>` and take the post's `contentId`.
4. Write the rule with `postWaiting: "scheduled"` and that `contentId` as `scheduledContentId`, and run `auto-dms:preview`. Fix every issue it lists.
5. Run `auto-dms:create` with `enabled` left out of the file. The rule is created off.
6. Show the person the rule: the account, the words it answers, every message it sends as the preview gave them, and the post it waits for.
7. Once they agree, run `auto-dms:enable --yes`, before the post publishes. Comments that arrive while the rule is off are never answered later.
8. Afterwards, follow it with `auto-dms:activity` and `auto-dms:stats`.

For a post that is already out, skip step 1, find the post with `auto-dms:posts` in step 3, and send its `platformPostId` in `postIds` with `postScope: "specific"` instead of `postWaiting`.

- The reads of rules, activity, stats, skips, emails and accounts need inbox read access. `auto-dms:posts:scheduled`, `auto-dms:posts`, `auto-dms:posts:resolve` and `auto-dms:preview` need the access that changes a rule (Editor or higher) and the account itself, as the writes do. `auto-dms:members` needs that access too, though not the account, since it names members and their email addresses.
- `auto-dms:accounts` gives each account's `mode`, read only here and changed in Maeve. When `sendsLinkButtons` is false, a DM's links go in its text and a reminder is kept but never sends. When `checksFollows` is false, a follow check is skipped and the person gets the link.
- `auto-dms:posts` lists the posts a rule can watch, newest first, and `--ids` reads back the ones a rule's `postIds` name. `--search` reads only the captions of posts published through Maeve. When `metaUnavailable` is true, Meta did not answer and posts made outside Maeve may be missing, so ask again. `auto-dms:posts:resolve` finds a Facebook Page post by its link. These three read from Meta, so each takes 30 calls a minute.
- `auto-dms:members` lists who a rule on the account can assign (`assignToUserId`), and `inbox:tags` the tags it can apply (`applyTagIds`).
- `status` is `draft`, `off`, `paused`, `waiting` or `on`. A waiting rule whose `scheduledPost` is null or `unavailable` will never get its post: choose another.
- `auto-dms:create` fills the parts of `flow` the file leaves out with their empty values. `auto-dms:update` keeps the fields its file leaves out, but a `flow` sent to it replaces the whole flow and is refused if a part is missing, so read the rule with `auto-dms:get` and send its whole flow back with the change. A file in the reply is sent as `{ "mediaId": "<id>" }` alone on either.
- `auto-dms:create` refuses a file that sets `enabled: true` unless `--enable --yes` is passed. `auto-dms:update` refuses `enabled: true` and changes a rule that is on without asking; use `auto-dms:enable` to switch one on.
- `auto-dms:disable` says on stderr that links the rule already sent stop opening, for good, even if it is switched on again; tell the person. `auto-dms:delete` deletes the rule and its activity; the emails it collected stay.
- `auto-dms:create` sends an idempotency key it makes up unless `--idempotency-key` gives one. After a timeout, retry with the same `--idempotency-key` so only one rule is made.
- `auto-dms:preview` returns `valid`, every `issue` a save would refuse, each message as the account sends it with its `length`, `limit` and `unit`, and `notes`, such as links going as text on this account or another rule answering the same words first. It reads Maeve's own records only: it does not call Meta, and it saves and sends nothing.
- `auto-dms:activity` lists firings newest first, 50 a page unless `--limit` says otherwise (up to 100). Each firing that started a conversation has a `run`: its state, each step and the address the person sent (`capturedEmail`). The person (`participant`) and their Inbox thread are named only for someone who can reply on the account.
- `auto-dms:stats` counts `sends`, `trackedDeliveries`, `visitedDeliveries` and `emails` over `--period` (`7d`, `30d` by default, or `all`), for every rule in the workspace when `--rules` is left out. `auto-dms:skips` says why a rule skipped messages over the last 7 days, by day and reason; it is best effort, so an empty answer does not prove nothing was skipped.
- `auto-dms:emails` lists the collected email addresses, newest first, 50 a page unless `--limit` says otherwise (up to 100). They are personal data: see [safety-policy.md](safety-policy.md). For a full list, write a file with `--all --csv <file>` rather than printing pages; `--all` and `--force` work only with `--csv`. The CLI refuses to replace an existing file unless `--force` is passed, removes a file left part written, and prints only a summary with the row count.

## Destructive or broad actions

Confirm before running any of these:

```bash
maeve content:delete --workspace <workspaceId> --id <contentId>
maeve media:delete --workspace <workspaceId> --id <mediaId>
maeve media:folders:delete --workspace <workspaceId> --id <folderId>
maeve media:labels:delete --workspace <workspaceId> --id <labelId>
maeve media:label-groups:delete --workspace <workspaceId> --id <groupId> --json label-group-delete.json
maeve media:bulk-move --workspace <workspaceId> --json media-bulk-move.json
maeve media:bulk-label --workspace <workspaceId> --json media-bulk-labels.json
maeve media:bulk-unlabel --workspace <workspaceId> --json media-bulk-labels.json
maeve campaigns:delete --workspace <workspaceId> --id <campaignId>
maeve integrations:pinterest:create-board --workspace <workspaceId> --integration <integrationId> --json pinterest-board.json --yes
maeve calendar:snapshots:create --workspace <workspaceId> --json calendar-snapshot.json
maeve calendar:snapshots:regenerate --workspace <workspaceId> --id <snapshotId> --json calendar-snapshot.json
maeve strategy:platform:start-version --workspace <workspaceId> --platform instagram
maeve strategy:platform:remove --workspace <workspaceId> --platform instagram
maeve hashtags:delete --workspace <workspaceId> --id <hashtagGroupId>
maeve inbox:resolve-message --workspace <workspaceId> --message <messageId>
maeve inbox:reopen-message --workspace <workspaceId> --message <messageId>
maeve grid:reorder --workspace <workspaceId> --json grid-reorder.json
maeve grid:remove-cover --workspace <workspaceId> --item <itemId>
maeve media:bulk-delete --workspace <workspaceId> --json media-ids.json --yes
maeve media:delete-permanent --workspace <workspaceId> --id <mediaId> --yes
maeve media:bulk-delete-forever --workspace <workspaceId> --json media-ids.json --yes
maeve campaigns:phases:delete --workspace <workspaceId> --id <campaignId> --phase-id <phaseId> --yes
maeve calendar:notes:delete --workspace <workspaceId> --id <noteId> --yes
maeve calendar:snapshots:revoke --workspace <workspaceId> --id <snapshotId> --yes
maeve strategy:goal:delete --workspace <workspaceId> --id <goalId> --yes
maeve inbox:read-all --workspace <workspaceId> --json inbox-read-all.json --yes
maeve inbox:resolve-all --workspace <workspaceId> --json inbox-resolve-all.json --yes
maeve inbox:reply --workspace <workspaceId> --thread <threadId> --json inbox-reply.json --yes
maeve inbox:moderate --workspace <workspaceId> --message <messageId> --json inbox-moderate.json --yes
maeve inbox:retry-message --workspace <workspaceId> --message <messageId> --yes
maeve inbox:delete-failed --workspace <workspaceId> --message <messageId> --yes
maeve inbox:tags:delete --workspace <workspaceId> --tag <tagId> --yes
maeve content:recurring-occurrence:cancel --workspace <workspaceId> --occurrence <occurrenceId> --yes
maeve content:recurring-series:cancel --workspace <workspaceId> --series <seriesId> --effective-occurrence <occurrenceId> --yes
maeve grid:delete --workspace <workspaceId> --item <itemId> --yes
maeve grid:promote --workspace <workspaceId> --item <itemId> --json grid-promote.json --yes
```

Content, campaigns, inbox tags and tasks have delete commands with no CLI restore path. Media uses a separate lifecycle: `media:delete` and `media:bulk-delete` move items to the Bin and return `deleteAfter`, `media:restore` and `media:bulk-restore` bring them back, and the permanent-delete commands remove binned media irreversibly. Scheduled-post usage blocks deletion with `MEDIA_ATTACHED_TO_SCHEDULED_POST`. A bulk label toggle is composed from `media:bulk-label` and `media:bulk-unlabel`.

`media:label-groups:delete` takes `{ "mode": "delete-labels" }` or `{ "mode": "ungroup-labels" }` to say what happens to the labels in the group.

Recurring series and occurrence IDs come from `recurringMetadata` on `content:list`. Cancelling a series removes every not-yet-published occurrence from the effective occurrence forward.

`grid:reorder` needs the full item ID order for the integration.

## Approvals and client reviews

Team and client approval runs through staged reviews. A review holds ordered team or client stages and one item per content. Standard plan commands:

```bash
maeve reviews:resolve --workspace <workspaceId> --json routing.json
maeve reviews:preview --workspace <workspaceId> --json review.json
maeve reviews:create --workspace <workspaceId> --json review.json
maeve reviews:update --workspace <workspaceId> --review <reviewId> --json settings.json
maeve reviews:stages --workspace <workspaceId> --review <reviewId> --json stages.json
maeve reviews:items:add --workspace <workspaceId> --review <reviewId> --json item.json
maeve reviews:items:react --workspace <workspaceId> --review <reviewId> --item <itemId> --activity <activityId> --json reaction.json
maeve reviews:items:unreact --workspace <workspaceId> --review <reviewId> --item <itemId> --activity <activityId> --emoji 👍
maeve reviews:items:comment-attachments:init --workspace <workspaceId> --review <reviewId> --item <itemId> --json attachment.json
maeve reviews:items:comment-attachments:complete --workspace <workspaceId> --review <reviewId> --item <itemId> --attachment <attachmentId>
maeve reviews:items:comment-attachments:abort --workspace <workspaceId> --review <reviewId> --item <itemId> --attachment <attachmentId>
```

`reviews:resolve` previews which approval workflow each channel routes to. `reviews:update` and `reviews:stages` need the expected configuration revision from the latest read.

These may notify people, record a decision or publish content, so confirm first:

```bash
maeve reviews:create --workspace <workspaceId> --json review.json --yes
maeve reviews:submit --workspace <workspaceId> --json submit.json --yes
maeve reviews:send --workspace <workspaceId> --review <reviewId> --yes
maeve reviews:remind --workspace <workspaceId> --review <reviewId> --json reminder.json --yes
maeve reviews:cancel --workspace <workspaceId> --review <reviewId> --yes
maeve reviews:items:remove --workspace <workspaceId> --review <reviewId> --item <itemId> --yes
maeve reviews:items:comment --workspace <workspaceId> --review <reviewId> --item <itemId> --json comment.json --yes
maeve reviews:items:decision --workspace <workspaceId> --review <reviewId> --item <itemId> --json decision.json --yes
maeve reviews:items:decisions --workspace <workspaceId> --review <reviewId> --json decisions.json --yes
maeve reviews:items:override --workspace <workspaceId> --review <reviewId> --item <itemId> --json override.json --yes
maeve reviews:items:revoke --workspace <workspaceId> --review <reviewId> --item <itemId> --json revoke.json --yes
```

`reviews:submit` sends saved content through the routed workflow and takes an optional `--request-id` for safe retries. [safety-policy.md](safety-policy.md#cli-enforced---yes) says when `reviews:create` and `reviews:submit` need `--yes`. Record decisions, overrides or revocations only when the user is the reviewer and asks for it; include `reason` for a rejection or override. Review payload shapes are in [content-payloads.md](content-payloads.md#reviews).

## Analytics, reports and history imports

Analytics reads are safe. PDF generation needs the Standard plan, and full Instagram post history import spends the account's Instagram API allowance, so both need `--yes`:

```bash
maeve analytics:report --workspace <workspaceId> --provider instagram --json analytics-report.json --output report.pdf --yes
maeve analytics:import-history --workspace <workspaceId> --integration <integrationId> --yes
maeve analytics:import-history:status --workspace <workspaceId> --integration <integrationId>
```

- `analytics:summary` takes `--days <1-90|all>`.
- `analytics:posts` lists one account's posts; `analytics:posts-aggregate --integration-ids <ids>` compares accounts.
- `analytics:content-performance` groups by `--dimension <postTypes|mediaFormats|pillars|formats|labels|labelGroups>` and returns no rows without `--integration-ids`.
- `--post-type` and `--media-format` filter all three commands.
- Check `analytics:import-history:status` before starting an import. PDF report generation can be expensive.

## Instagram competitor research

`competitors:list`, `competitors:posts` and `competitors:benchmark` are read-only; the returned fields are described in [mcp-tools.md](mcp-tools.md#instagram-competitor-research).

- `competitors:posts --competitor <igUserId|@username>`: sort with `--sort recent|likes|comments|views|engagement|rising|discussed|reach`, filter with `--format reels|feed` or `--standouts`, and page with `--limit` (up to 60) and `--offset` against `total`.
- `competitors:benchmark` takes `--days <7-1095>`.
- Adding or removing a tracked account stays in the app. Do not suggest a CLI command for it.

## Time slots, queue and evergreen posts

Time slots are the weekly posting times of a workspace, or of one account. The queue gives an account's posts the next open ones. Evergreen posts go out again in slots nothing else uses. These commands need `maeve-cli` 0.23.0 or later.

```bash
maeve time-slots:get --workspace <id> [--integration <integrationId>]
maeve time-slots:update --workspace <id> [--integration <integrationId>] --revision <revision> (--json week.json | --use-workspace-times)
maeve queue:list --workspace <id> [--integration <integrationId>] [--after <nextAfter>] [--limit 20]
maeve queue:preview --workspace <id> --ids <contentId>,<contentId> [--position next_open_slot|post_next|slot] [--at <time>]
maeve queue:add --workspace <id> --ids <contentId>,<contentId> [--position next_open_slot|post_next|slot] [--at <time>] [--moved-count <number>]
maeve queue:change --workspace <id> --id <contentId> --action move_to_top --expected-at <time>
maeve queue:shuffle --workspace <id> --integration <integrationId> --yes
maeve queue:pause --workspace <id> --integration <integrationId> --yes
maeve queue:preview-resume --workspace <id> --integration <integrationId>
maeve queue:resume --workspace <id> --integration <integrationId> [--json resume.json]
maeve evergreen:list --workspace <id> [--integration <integrationId>] [--limit 50] [--offset 0]
maeve evergreen:start --workspace <id> --ids <contentId> [--wait-days 30] (--times 6 | --until 2027-06-30)
maeve evergreen:change --workspace <id> --id <itemId> [--on | --off] [--wait-days 45] [--times 6 | --until 2027-06-30]
maeve evergreen:update-rules --workspace <id> --integration <integrationId> --wait-days 30 --daily-limit 1 (--skip-busy-days | --no-skip-busy-days)
```

`time-slots:update` replaces the whole week, so read it first and keep every time you want. `week.json` is an array such as `[{ "weekday": 1, "localTime": "09:00" }]`, where Monday is 1 and times are in the workspace timezone on the quarter hour. A stale `--revision` answers 409 `TIME_SLOTS_REVISION_CONFLICT`. Queued posts move to match the new week, and the save is refused when they do not all fit.

`queue:add` takes drafts that already exist, one for each account, and adds all of them or none. Content for an account with no time slots waits until it has some. Pass the time and `movedCount` from `queue:preview` to have the add refused with 409 `QUEUE_CHANGED` when they are no longer right. Adding content that is already in the queue is refused, so a retry never adds it twice. Use `--json items.json` to give each draft its own position: `{ "items": [{ "contentId": "...", "position": "slot", "scheduledAt": "..." }] }`.

`queue:change` needs `--expected-at`, the post's `scheduledAt` in `queue:list`, or `none` when it has no time. If the post has moved since, the API answers 409 `QUEUE_CHANGED`: list the queue again. To send a post at once, use `content:publish --yes`.

`queue:pause` stops everything on the account, fixed-time posts included, and `queue:shuffle` cannot be undone, so both require `--yes`. `queue:resume` moves queued posts into the next open slots and sends nothing late. When posts missed a fixed time it stops and asks for a choice for each one. Pass `queuedCount` and `firstAt` from `queue:preview-resume`: `{ "queuedCount": 4, "firstAt": "...", "choices": [{ "contentId": "...", "action": "queue" }] }`. The actions are `queue`, `set_time` with `scheduledAt`, and `drafts`.

Every evergreen post needs `--times`, which counts the first post, or `--until`. TikTok and X do not allow repeats.

## Older CLI versions

Everything above describes `maeve-cli` 0.23.0. Upgrade an older install with `npm install -g maeve-cli@latest`, or run commands through `npx maeve-cli@latest`. Minimum versions:

- 0.13.0: the CLI examples in [platform-content.md](platform-content.md).
- 0.16.0: Planning commands.
- 0.17.0: competitor commands, and schedule times without an offset. 0.16.0 or older rejects a `scheduledAt` without an offset.
- 0.18.0: a browser login lasts 90 days from its last use. 0.17.0 or older stops using a login on the date saved when it was made.
- 0.19.0: `analytics:content-performance` and the `--post-type` and `--media-format` filters.
- 0.21.1: TikTok photo posts of up to 35 images. 0.21.0 or older refuses more than 20 attachments.
- 0.22.0: the `auto-dms:*` commands. 0.21.1 or older has none.
- 0.23.0: the `time-slots:*`, `queue:*` and `evergreen:*` commands, and up to 20 attachments on a Threads reply. 0.22.0 or older refuses more than 10.
