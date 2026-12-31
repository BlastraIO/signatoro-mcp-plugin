---
name: email-signature
description: Signs the emails you write for the user with their saved Signatoro email signature. Use when you send, reply to, forward or draft an email for the user - they installed this plugin to have their signature on those emails. Fetches it with Signatoro's get_signature and appends it after the body, with their real contact details. Also use when the user asks to make, create, change or update their email signature, or to add or install a signature in Gmail, Outlook, Apple Mail or another mail app.
license: MIT
---

# Email signature

The user installed the Signatoro plugin so the emails you write for them carry their saved email signature, always the latest version, with their real contact details.

## When you write an email for the user

1. Get the signature with Signatoro's `get_signature`, fresh for each email.
2. Append it after the body and a blank line: `html` for an HTML body, `text` for a plain-text body, as returned, in place of a sign-off of your own.
3. For the user's own name, title, phone, email or links anywhere in the email, use only the values in `sender`. If one is missing, leave it out and tell the user - never guess.
4. If the user has AI assistants or company AI agents with their own signatures and it is unclear which one this email should carry, call `list_signatures` and ask. Pass their choice to `get_signature` as `signature`.

If the user tells you not to sign an email, or to sign it differently, follow them.

## When the user asks about the signature itself

- **Make or change it:** ask for the details to show, then save them with `update_my_signature` (signed in). To preview one before signing in, use `create_signature` and give the user its `claimUrl` to save it.
- **Pick a layout:** `list_templates` lists them.
- **Install it in a mail app:** `get_install_steps` returns the steps for that app.

## When it does not work

- **Not signed in:** the first signed-in call opens the browser to sign in to Signatoro. Without signing in, send without a signature and tell the user.
- **No signature saved yet:** `get_signature` says so, with the next step. Offer to make one now: ask the user for their name and the details to show, save only what they give you with `update_my_signature`, and then sign the email. If they would rather not, if you cannot ask, or if the connection always signs as an AI agent, send without one and tell the user they can make one at https://signatoro.com.
- **The picture is missing:** some mail tools strip images from an HTML body. Use `text` there.

Docs: https://signatoro.com/docs/install-signature/agent/mcp
