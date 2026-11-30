# Agentic skills

The shared skills for the [Agentic SDLC factory](https://github.com/viktoria-loe/Agentic-SDLC): one source for every agent and developer.

## How a skill reaches a repository

1. A change to a skill lands on `main` by pull request. The `Check skills` workflow must pass.
2. A person promotes it: run the `Promote to stable` workflow with the commit to release. It checks the skills again and moves `stable` to that commit.
3. Each factory repository runs the shared `sync.yml` every hour. It copies `skills/` at `stable` into the repository's `.github/skills/`, records the release in `.github/skills/SKILLS_RELEASE`, and opens or updates one pull request. The repository's merge gate merges it after its hold, once it has checked that the files are exactly `stable`.

Rolling back is promoting an earlier commit (`allow-rollback: true`).

## Protecting main and stable

`stable` is what every factory repository trusts: a sync pull request that matches it merges by itself, and the factory's reviewer runs `review-pr` from it. Two rulesets guard it:

- **`main`:** changes by pull request only, with the `check` job green; no force push or deletion.
- **`stable`:** never deleted. In an organisation, also locked so that only the **promote App** may move it: an App the organisation owns, with contents read and write, installed on this repository alone. Set its client ID as the repository variable `PROMOTE_APP_CLIENT_ID` and a key as the secret `PROMOTE_APP_PRIVATE_KEY`; Promote to stable then pushes as the App. On a personal account a ruleset cannot name the workflow's own token, so `stable` is only kept from deletion and only the owner can write to the repository.

`scripts/setup-org.ps1` in the factory sets both rulesets up.

## Developers: the same skills in Claude Code

This repository is also a Claude Code plugin marketplace (`.claude-plugin/`), whose one plugin is `skills/`. Pinned to `stable`, it gives developers exactly what the agents run:

```
claude plugin marketplace add <owner>/agentic-skills#stable
claude plugin install agentic-skills@agentic-skills
```

An organisation sets it for every developer in Claude Code's managed settings (the claude.ai admin console, MDM or `managed-settings.json`):

```json
{
  "extraKnownMarketplaces": {
    "agentic-skills": {
      "source": { "source": "github", "repo": "<org>/agentic-skills", "ref": "stable" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": { "agentic-skills@agentic-skills": true }
}
```

A private repository is fetched with each developer's own git credentials (`gh auth login` and `gh auth setup-git`), so each needs read access to it. The skills then appear as `/agentic-skills:<skill>`.

## Adding a repository

Add one workflow file, `.github/workflows/skills-sync.yml`:

```yaml
name: Skills sync
on:
  schedule:
    - cron: "17 * * * *"
  workflow_dispatch:
permissions: {}
jobs:
  sync:
    permissions:
      contents: read
    uses: viktoria-loe/agentic-skills/.github/workflows/sync.yml@stable
    secrets:
      token: ${{ secrets.COPILOT_ASSIGN_TOKEN }}
```

Agentic-SDLC names the secret `COPILOT_ASSIGN_TOKEN`: the same fine-grained token that assigns Copilot. The token is a user token (in an organisation, the factory's service account) with contents and pull requests write on that repository. It has to be a user, not the workflow's own token, so the sync pull request starts the repository's checks.

## Layout

| Path | What it holds |
| --- | --- |
| `skills/<name>/SKILL.md` | One skill each; the folder name is the skill's `name` |
| `.github/workflows/check.yml` | Checks every skill's frontmatter on each pull request and push |
| `.github/workflows/promote.yml` | Moves `stable` to a checked commit |
| `.github/workflows/sync.yml` | The reusable sync each factory repository calls |
| `.claude-plugin/` | The Claude Code marketplace and plugin manifests |
