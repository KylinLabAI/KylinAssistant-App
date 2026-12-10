---
title: "KylinAssistant v0.1.4 — one local assistant with a tray GUI and a CLI sharing the same instance"
platform: reddit
language: en-US
date: 2026-12-10
description: "Maintenance release of a local, single-instance assistant for smooth shutdown, preview-first cleanup, quick notes, and a loopback-only Anthropic-compatible API bridge."
keywords: ["KylinAssistant", "local tools", "CLI", "shutdown", "disk cleanup"]
tags: ["productivity", "CLI", "localfirst"]
category: Tech
word_count: 344
author: "kylinlab.tech"
subreddit: "r/productivity"
reddit_flair: "Showcase"
reddit_post_type: "self"
---

# KylinAssistant v0.1.4 — one local assistant with a tray GUI and a CLI sharing the same instance

## TL;DR

KylinAssistant is a single-machine utility set. A tray GUI handles the human-facing side; a CLI handles scripts, AI agents, and headless machines. Both drive the same running instance. v0.1.4 is a maintenance release with no user-facing feature changes.

## Background

I kept running into the same two annoyances: long jobs finish after I stop watching them, and forcing a shutdown leaves applications exiting badly; meanwhile temp files and caches pile up. Most tools are either desktop-only or terminal-only, and the two forms usually keep separate state.

## What It Does

### Key Features

- **Smooth shutdown**: delay or clock time, live countdown, instant cancel, graceful app exits before force-closing survivors.
- **Preview-first cleanup**: named rule sets, a full candidate list with size and age, explicit confirmation before deletion, and a removal log.
- **Quick notes**: global shortcut opens a small plain-text popup; notes stay local and survive restarts. The CLI can read and write the same notes.
- **Optional local LLM API bridge**: default off, bound only to `127.0.0.1`, token-authenticated, with named upstream profiles, model mappings, and Anthropic pass-through. No second runtime.
- **Automation-friendly**: `--json` output and instant acknowledgement for long jobs; `--wait` is opt-in.
- **One instance**: a second command is handed to the already-running copy. On a headless machine with nothing pending, the assistant exits by itself.

No account, no cloud, no telemetry.

## Target Users

People who run builds, renders, or overnight downloads; anyone managing a machine over SSH; and local AI tooling that wants an Anthropic-compatible endpoint without exposing a network listener.

## What I'm Looking For

I'm interested in how others handle graceful shutdown and safe cleanup on unattended machines — especially patterns that avoid both forced exits and lingering idle processes.

## Links

- GitHub v0.1.4: https://github.com/KylinLabAI/KylinAssistant-App/releases/tag/v0.1.4
- Gitee v0.1.4: https://gitee.com/KylinLab/KylinAssistant-App/releases/tag/v0.1.4

---

What do you think, r/productivity? Have you faced similar challenges? Any suggestions for improvement?
