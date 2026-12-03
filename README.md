# shipsite.sh plugin for Claude Code

Put a static website online from Claude and get a live HTTPS URL back. [shipsite.sh](https://shipsite.sh) hosts HTML, CSS and JavaScript files exactly as uploaded: there is no build step, no git repository and no dashboard to learn.

## What is in the plugin

- **The shipsite MCP server**, hosted at `https://mcp.shipsite.sh/mcp`. Its tools deploy a site, update it, list, rename, password-protect, roll back and delete sites, and manage the account, its API keys and custom domains.
- **`shipsite-deploy` skill**: how to deploy and update a site, what it costs, and what to tell the user.
- **`shipsite-account-setup` skill**: how to create an account and hand the user the payment link, with a plain-language track for people who are not developers.

## Use it

Ask Claude for what you want, for example:

- "Put the `dist` folder online and give me the link."
- "Update my shipsite site with this new homepage."
- "Password-protect that site."

The first time a tool is used, Claude Code asks you to sign in: run `/mcp`, choose `shipsite`, and approve access in the browser. The plugin holds no API key.

## Cost

shipsite.sh is a paid service. Each site costs USD 0.10 for each day it exists, billed monthly; deleting a site stops the charge. An account needs a payment method before it can deploy. A new site is deleted after 24 hours unless you ask Claude to keep it. Custom domains cost extra. Full details: <https://shipsite.sh/docs>.

## What the plugin sends, and where

The plugin runs no code on your computer and has no hooks. It connects to one remote server, `https://mcp.shipsite.sh/mcp`, run by shipsite.sh. When Claude uses a tool, that server receives:

- the files Claude deploys, which become public on the site's URL (unless you set a password);
- site settings you ask for, such as a name, a password or a custom domain;
- your email address, if you create an account or sign in.

Payment details are entered on Stripe's hosted checkout page, never in Claude. Privacy policy: <https://shipsite.sh/privacy>. Terms: <https://shipsite.sh/terms>.

## Install

Until the plugin is in a directory, load it from a copy of this repository:

```bash
git clone https://github.com/coolsoftwaretyler/shipsite-plugin
```

```bash
claude --plugin-dir ./shipsite-plugin
```

## Changes

This repository is a published copy. The files under `skills/` are generated from the same source as the skills served at <https://shipsite.sh/.well-known/agent-skills/index.json>, so an edit made here is overwritten by the next release. To report a problem or ask for a change, open an issue here or write to us through <https://shipsite.sh/contact>.

## Support

<https://shipsite.sh/contact>

## License

MIT. See [LICENSE](LICENSE).
