# Emails

The HTML of every email our APIs send. There is no code here. Each API has a folder, with a folder in it for each service.

| Email | Placeholders |
|---|---|
| `core/auth/verification.html` | `{{link}}`, `{{hours}}` |
| `core/auth/already-registered.html` | none |
| `core/tenants/invitation.html` | `{{link}}`, `{{organization}}`, `{{days}}` |

Core's email service fetches this repository at a fixed tag when it is built, fills in the placeholders and sends the result through Resend.

## Changing an email

1. Edit the file and open it in a browser. Check it in dark mode and at phone width too.
2. Push to `main`, then push a new tag. Never move an existing tag.
3. Update `TAG` in `services/email/build.rs` in Core.

For a new email, also follow "Adding an email" in Core's README.

## Rules

- `<title>` is the subject line. Write it as plain text, with no placeholders or HTML entities.
- `{{name}}` is replaced by a value, which is escaped. Never rename a placeholder that Core still fills in.
- Keep styles inline and the layout in tables, because Outlook and Gmail drop most other CSS. `<style>` is only for phones and dark mode.
- Use no images or scripts. Many mail clients block them.

This repository is public. Nothing secret may be committed here.
