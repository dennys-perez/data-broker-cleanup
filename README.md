# data-broker-cleanup

A Claude Code plugin that walks someone through removing their personal information from data brokers and people-search sites: find every listing, send removal requests that cite their state's privacy law, submit the opt-outs in the browser, and recheck weekly.

Based on Maverick Maltin's guide [Clean Up Your Digital Footprint With ChatGPT or Claude](https://mavgpt.ai/resources/ai-privacy-cleanup-guide), plus notes from doing it for real (December 2026): which sites need a phone call, which share a back end, which verification emails never arrive at an alias, and so on. See `skills/data-broker-cleanup/references/brokers.md`.

## Install

In Claude Code:

```
/plugin install data-broker-cleanup --marketplace dennys-perez/data-broker-cleanup
```

On older versions of Claude Code, use two steps instead:

```
/plugin marketplace add dennys-perez/data-broker-cleanup
/plugin install data-broker-cleanup@data-broker-cleanup
```

Then type `/data-broker-cleanup`, or just ask Claude something like "get me off people-search sites".

Without the plugin system, you can copy `skills/data-broker-cleanup/` to `~/.claude/skills/data-broker-cleanup/` instead.

## Your details stay on your computer

Claude asks for your names, addresses, phone and so on the first time, and saves them with your removal log to `~/.claude/data-broker-cleanup/profile.md`. That file lives outside the plugin, so updates never overwrite it and it's never part of this repo. `skills/data-broker-cleanup/profile.example.md` shows what goes in it.

## What it needs

- Claude in Chrome, so forms are submitted in your own browser and you can do the CAPTCHAs.
- Optional: a Gmail connector, so Claude can open verification links for you.
- A forwarding email alias (SimpleLogin or Apple Hide My Email).

## Files

- `.claude-plugin/`: the plugin and marketplace manifests.
- `commands/data-broker-cleanup.md`: the `/data-broker-cleanup` command.
- `skills/data-broker-cleanup/SKILL.md`: the workflow.
- `skills/data-broker-cleanup/references/brokers.md`: per-site opt-out links, steps and gotchas.
- `skills/data-broker-cleanup/references/templates.md`: removal and escalation emails, and which law to cite.
- `skills/data-broker-cleanup/references/weekly-check.md`: the prompt for the weekly scheduled recheck.
- `skills/data-broker-cleanup/profile.example.md`: the layout of your private profile.

Site forms change often; corrections welcome.
