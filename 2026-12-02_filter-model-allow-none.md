---
commit_ref:
title: "Filter model allow none"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id:
action: execute
state: draft
date_completed: YYYY-MM-DD
harness:
provider:
model:
sandbox:
input_tokens:
output_tokens:
---

# Filter model allow none

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` to get an understanding of the project
- Read task section and prepare a list of todos
- Update the todo list while working on task

@Clanker When task is completed set frontmatter state to review. If you have access to session info add token count and session id. Prompt the author to verify the results.

## Task

I need an update for `addons/server_tools/mail_server_filter_model`. I configured it allow sending mails for `res.users`, but for security related mails Odoo does not set a model. Here are examples of mails that failed to send:

Mail subject: `Neue Anmeldung in Ihrem Konto`

```
Server für ausgehende Mails 'Office 365' versendet keine E-Mails für das Modell '(none)'.
```

Mail subject: `Sicherheitsupdate: Passwort geändert`

Error:

```
Server für ausgehende Mails 'Office 365' versendet keine E-Mails für das Modell '(none)'.
```

Check if it possible to make exception for this kind of mails. Sending mails related to users should be allowed by default.

A local mailpit instance is running.

## Worklog

@Clanker Add a summary here once the task has been completed.

@Clanker If author confirms results set frontmatter state to completed, otherwise to aborted. Update date, harness, sandbox, provider and model. If you have access to session info update token count. Finally, update the changelog with the most important changes.
