<img src="assets/logo.png" width="64" height="64" alt="YourWebs logo">

# YourWebs skill

Let your coding agent publish an HTML file and give you a public link.

Ask Claude Code, Codex, Cursor, or another agent to "share this report". The skill
uploads the file to [YourWebs](https://yourwebs.cc) and returns a URL such as
`https://my-report.yourwebs.app`. When the page changes, the agent updates it and the
link stays the same. Hosting is free.

## Install

```bash
npx skills add sugarforever/yourwebs-skill
```

The [`skills` CLI](https://github.com/vercel-labs/skills) installs it in the agents you
choose.

In Claude Code, you can install it as a plugin instead:

```text
/plugin install yourwebs --marketplace sugarforever/yourwebs-skill
```

On Claude Code versions before 2.1.275, add the marketplace first, then install:

```text
/plugin marketplace add sugarforever/yourwebs-skill
/plugin install yourwebs@yourwebs
```

The repository is also an [Agent Plugin](https://agent-plugins.org), with its
manifest in `plugin.json`. The Claude Code manifests are in `.claude-plugin/`.

## Set up your API key

1. [Create an account](https://yourwebs.cc/signup) and verify your email.
2. Generate an API key in the [dashboard](https://yourwebs.cc/dashboard).
3. Set it where your agent can read it. Do not commit it.

   ```bash
   export YOURWEBS_API_TOKEN="ywb_..."
   ```

## Try it

- "Publish report.html and give me the link."
- "Share this chart at the address `sales-chart`."
- "Update the page I shared with this new version."
- "List my YourWebs pages."

## Good to know

- Each page is one self-contained HTML file up to 5 MB, with its CSS and JavaScript inside.
- Published pages are public. Anyone with the link can open them without an account.
- Some uploads are reviewed before they go live. The agent gives you a status link.
- YourWebs does not host multi-file sites or password-protected pages.

## More

- [Skill instructions](skills/yourwebs/SKILL.md) and [API reference](skills/yourwebs/reference/api.md)
- [Guide to publishing HTML](https://yourwebs.cc/docs/publish-html)
- [HTML report templates](https://yourwebs.cc/examples/html-report-templates)
