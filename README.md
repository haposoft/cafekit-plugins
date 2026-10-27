# CafeKit plugins

Release builds of the CafeKit plugins for Claude Code and Codex CLI, version 0.18.3.
Source, issues and changelog: https://github.com/haposoft/cafekit

## Claude Code

```bash
claude plugin marketplace add haposoft/cafekit-plugins
claude plugin install cf@cafekit
```

## Codex CLI

```bash
codex plugin marketplace add haposoft/cafekit-plugins
codex plugin add cf@cafekit
```

Then run `$cf-setup-agents` once in Codex to install the CafeKit agents.

To pin a release on Codex, add the tag: `codex plugin marketplace add haposoft/cafekit-plugins@v0.18.3`.

## Moving from the npx install

In a repository that still has the npx install, run
`npx @haposoft/cafekit@latest migrate` to preview its removal, then add `--apply`.

This repository is generated from haposoft/cafekit by
`packages/spec/scripts/sync-plugin-repo.mjs`; change the source there, not here.
