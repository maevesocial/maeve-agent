---
name: maeve-social-scheduler
description: Use the hosted Maeve MCP connection to check a workspace's calendar, compare post performance, create drafts and manage authorized social workflows.
---

# Work in Maeve Social

Use only the declared Maeve MCP server for this skill. If it needs authorization, use Claude's connection flow. Never ask for credentials in chat. If a task requires a local file, ask the user to upload it in Maeve and provide the media reference. If the server cannot perform an action, explain which step the user needs to complete in Maeve.

Use `maeve_search` to discover operations and `maeve_details` to check the selected operation's input and permissions. Verify the organization, workspace, connected account and timezone before acting. Use `maeve_read` for reads and `maeve_write` for authorized changes. Keep each request within the selected workspace.

Create an unscheduled draft by default using `content.create_draft` without `scheduledAt`. Only schedule when the user specifies the intended account and time. Confirm the audience, destination and external effect before publishing or deleting content. For paid actions, confirm the account, budget and timing and follow Maeve's approval flow. Verify a completed change by reading it back. Report pending approval, partial success or failure accurately.
