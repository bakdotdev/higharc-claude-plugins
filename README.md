# higharc-claude-plugins

Staging copy of the plugin marketplace destined for the public
`bakdotdev/higharc-claude-plugins` GitHub repo. Used by the Sandbox app's
"Add skill" dialog to let users install Higharc-authored Claude Code
skills via `/plugin marketplace add`.

Privacy model: public-URL-with-obscure-path. The repo is public so
Claude Code can fetch it without auth (no `gh` login required), but it
isn't linked from anywhere except the in-product dialog.

## What's here

```
.
├── marketplace.json           ← top-level catalog
├── plugins/
│   └── ha-design-app/
│       ├── .claude-plugin/
│       │   └── plugin.json    ← plugin manifest
│       └── skills/
│           └── ha-design-app/
│               └── SKILL.md   ← the skill itself
└── README.md
```

## Install flow (what users see)

```text
/plugin marketplace add bakdotdev/higharc-claude-plugins
/plugin install ha-design-app@higharc-claude-plugins
```

## How to publish

1. Create the repo: `gh repo create bakdotdev/higharc-claude-plugins --public --description "Claude Code plugins for Higharc employees"`.
2. Copy the contents of this directory into the new repo's root.
3. Initial commit + push.
4. From here on, when `~/.claude/skills/ha-design-app/SKILL.md` changes,
   copy it to `plugins/ha-design-app/skills/ha-design-app/SKILL.md` in
   this directory, repack `tools-higharc-design/public/skills/ha-design-app.skill`,
   and push the GitHub repo. (The Sandbox dialog uses the repo for the
   primary install path; the `.skill` zip stays as a manual fallback.)
