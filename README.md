# data-broker-cleanup

A Claude skill that walks someone through removing their personal information from data brokers and people-search sites: find every listing, send removal requests that cite their state's privacy law, submit the opt-outs in the browser, and recheck weekly.

Based on Maverick Maltin's guide [Clean Up Your Digital Footprint With ChatGPT or Claude](https://mavgpt.ai/resources/ai-privacy-cleanup-guide), plus notes from doing it for real (December 2026): which sites need a phone call, which share a back end, which verification emails never arrive at an alias, and so on. See `references/brokers.md`.

## Install

Copy this folder to `~/.claude/skills/data-broker-cleanup/`, then copy `profile.example.md` to `profile.md` and fill it in (or let Claude ask you and fill it). `profile.md` is git-ignored.

## What it needs

- Claude in Chrome, so forms are submitted in your own browser and you can do the CAPTCHAs.
- Optional: a Gmail connector, so Claude can open verification links for you.
- A forwarding email alias (SimpleLogin or Apple Hide My Email).

## Files

- `SKILL.md`: the workflow.
- `references/brokers.md`: per-site opt-out links, steps and gotchas.
- `references/templates.md`: removal and escalation emails, and which law to cite.
- `references/weekly-check.md`: the prompt for the weekly scheduled recheck.
- `profile.example.md`: what to put in your private `profile.md`.

Site forms change often; corrections welcome.
