---
name: shipsite-deploy
description: "Put a static website online with shipsite.sh and get a live HTTPS URL. Use when the user wants to publish, host, share or preview HTML, CSS and JavaScript files, or to update, keep, rename, password-protect, roll back or delete a site hosted on shipsite.sh."
---

# Deploy a static site with shipsite.sh

shipsite.sh hosts static websites. You send the files and get back a live HTTPS URL. There is no build step, no git and no dashboard. Nothing is added to the pages: the site is served exactly as uploaded.

This plugin connects the shipsite server. Use its tools for everything below. Full reference: https://shipsite.sh/docs

## The user signs in first

Every tool acts for a shipsite.sh account, so a site always belongs to the signed-in user. If the shipsite tools are not available, or a call says the user is not authorized, ask the user to sign in: in Claude Code they run `/mcp`, choose `shipsite` and approve access in the browser; in other Claude apps they connect shipsite.sh under Connectors. If they have no shipsite.sh account, follow the `shipsite-account-setup` skill. Nothing can be put online without an account.

## Talk the user through it

Most people who ask you to put a site online are not developers, and nothing on their screen tells them what happens next. You are their guide.

- End every message to the user with the one next thing: the single thing they need to do, or a short question that offers the choices. Never stop at "Done" or at a bare link.
- One step at a time. Do not give the user a list of steps to carry out.
- Use plain words: "your site", "your shipsite account", "keep it online", "take it down". Do not say API, key, token, deploy, pin or TTL unless the user says them first.
- Say what something costs before it costs anything, and say how to stop the cost.
- Results that move the user forward have a `next_step` field: what to tell the user now. Use it.

## Cost and expiry

Tell the user before you put a site online: each site costs \$0.10 for each day it exists, billed monthly. Deleting a site stops the charge.

A new site is deleted after 24 hours unless you choose otherwise:

- Keep it until deleted: call `pin_site`.
- Keep it for a set time: pass `ttl` in seconds to `deploy_site`, from 300 (5 minutes) to 31536000 (365 days). 604800 is 7 days.

After a deploy, give the user the link, say that the site is removed after 24 hours unless they keep it, say what keeping it costs, and ask whether to keep it and whether they want changes.

## Deploy

Call `deploy_site` with `files`: a map of each path to its content.

- Send text files (.html, .css, .js, .svg, .json, .txt) as plain strings.
- Send binary files (.png, .jpg, .gif, .webp, .ico, .woff2, .pdf) as a string that starts with `base64:` followed by the base64 content.
- The site needs an `index.html`. By default an unknown path also serves it, which suits single-page apps.

The result has the site's `id` (for example `site_a7x9k2`), the live `url`, `expires_at` and `next_step`. Give the user the URL and follow `next_step`.

## Update a site

Call `deploy_site` with `site_id` and only the files that change. Set a file to `null` to delete it. The change goes live all at once. Say what you changed, give the link again, and ask whether it looks right.

## Other things you can do

- **Name it**: pass `name` to `deploy_site`, or call `rename_site`, to get `https://my-app.shipsite.sh`. 3 to 63 lowercase letters, numbers and hyphens.
- **Make it private**: pass `password` to `deploy_site`, or call `set_site_password` (6 to 128 characters). Visitors get their browser's sign-in prompt and can type any username. Tell the user the password: it cannot be read back.
- **Real 404s, clean URLs, redirects, headers**: include a `shipsite.json` file in `files`, for example `{"spa_fallback": false, "clean_urls": true, "redirects": [{"from": "/old", "to": "/new"}]}`.
- **List and inspect**: `list_sites`, `get_site`.
- **Roll back**: `list_deploys` shows the versions that are kept; `rollback_site` serves an earlier one again.
- **Delete**: `delete_site`. Ask the user first; it cannot be undone. It stops the charge for that site.
- **Custom domains**: possible, at extra cost. The domain tools are available only if the user chose "Manage sites, domains and billing" when they signed in. Confirm every charge with the user before you make it.

## Limits

500 files and 15 MB per request, 10 MB per file, 1,000 files and 100 MB per site, 120 deploys an hour. For a bigger site, send it in parts with `publish` set to false, as the `deploy_site` tool describes.

## When something fails

Every error says what went wrong and how to fix it, so read it and act on it before telling the user. Do not paste raw errors: say in one plain sentence what happened and what you are doing about it.

- Not authorized: the user needs to sign in again, as described above.
- `payment_required`: the account has no payment method yet. The error carries a `setup_url`. Give that link to the user and ask them to add a card. Do not try to pay for them.
- `validation_error`: the message names the argument to fix.
- Rate limited: wait for the interval the error gives, then try again.
