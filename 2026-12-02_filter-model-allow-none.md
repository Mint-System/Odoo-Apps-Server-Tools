---
commit_ref: ed0397aa46c873b469d468c46fb2aa51445195ea
title: "Filter model allow none"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id: 01a235af-73cc-71f4-bf75-9237466155e1
action: execute
state: completed
date_completed: 2026-12-02
harness: pi
provider: deepseek
model: deepseek-v4-1-flash-1017
sandbox: local
input_tokens: 60272
output_tokens: 20825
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

Security notifications sent by `res.users._notify_security_setting_update` create `mail.mail`
records without `model` and `res_id`, so the filter rejected them with
`...(none)`. The filter in `models/mail_mail.py` now only blocks mails that have a model
which is missing in *Allowed Models*:

- `blocked = self.filtered(lambda m: m.model and m.model not in allowed_models)`
- Dropped the `_("(none)")` fallback in the error message, since `m.model` is always
  set on blocked mails.

An earlier attempt added `and mail_server.model_ids` to skip filtering when *Allowed Models*
was empty. That disabled filtering entirely and let `res.partner` mails through; it was
reverted and the original semantics (empty list blocks model mails) are kept.

Verified on database `19.0` with a `mailpit` server on `localhost:1025`:

| Allowed Models | Mail | Result |
| --- | --- | --- |
| `[]` | `res.partner` | blocked, `... keine E-Mails für das Modell 'res.partner'` |
| `res.partner` | `res.partner` | sent |
| `[]` | no model (security alert) | sent |

Changed files in `mail_server_filter_model`: `models/mail_mail.py` (fix),
`models/ir_mail_server.py` (help text), `i18n/de.po`, `__manifest__.py` (19.0.1.1.0)
and `tests/TEST_INSTRUCTIONS.rst` (added "No model" case).

@Clanker If author confirms results set frontmatter state to completed, otherwise to aborted. Update date, harness, sandbox, provider and model. If you have access to session info update token count. Finally, update the changelog with the most important changes.
