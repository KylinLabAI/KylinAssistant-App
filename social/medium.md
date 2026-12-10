---
title: "KylinAssistant v0.1.4 — A Quiet Assistant for the End of the Workday"
platform: medium
language: en-US
date: 2026-12-10
description: "A maintenance release of a local, single-instance assistant that gives people a tray GUI and automation a CLI with identical behavior."
keywords: ["KylinAssistant", "local first", "automation", "shutdown", "v0.1.4"]
tags: ["Productivity", "Local First", "CLI", "Desktop Tools", "Automation"]
category: Tech
word_count: 771
author: "kylinlab.tech"
medium_tags: ["Productivity", "Local First", "CLI", "Desktop Tools", "Automation"]
medium_canonical_url: "https://kylinlabai.github.io"
---

# KylinAssistant v0.1.4 — A Quiet Assistant for the End of the Workday

The workday ends unevenly. A build is still running, a download has minutes left, or a render is almost done. You either keep waiting or shut the machine down in a way that makes applications exit badly — and then spend the next morning dismissing "reopen everything?" prompts.

There is a second, quieter mess: temporary files, package caches, old logs, and browser caches accumulate until the machine feels slower than it should. Cleaning them by hand is tedious, and a cleanup tool that deletes the wrong thing is worse than no cleanup at all.

## The Problem We're Solving

Most utilities ask you to pick a side. A desktop tool gives you a tray icon but cannot help a headless server. A command-line tool works beautifully over SSH but is awkward when you just want to click something. And when both exist, they frequently maintain separate state, so a person and an automation script disagree about what is scheduled or what was previewed.

The underlying problem is not a missing feature. It is the absence of one authoritative running copy that every entry point can trust.

## How We Got Here

KylinAssistant started from a simple constraint: **one instance, two doors**. The tray GUI is the door for people. The CLI is the door for scripts, AI agents, and machines without a display. Both dispatch commands into the same instance, so state is shared by design rather than synchronized after the fact.

Around that core, the first everyday tasks took shape: smooth shutdown and safe disk cleanup. Quick notes arrived as a deliberately lighter alternative to a full notes application. Later, an optional local LLM API bridge added a way for local tools to use an Anthropic-compatible endpoint without a second runtime — with the guardrails of default-off, loopback-only binding, and local client tokens.

## The Solution

### Smooth Scheduled Shutdown

You schedule by delay or clock time, watch a live countdown, and cancel at any moment. When the countdown reaches zero, open applications are asked to close properly first. Only stubborn survivors are force-closed. Applications that exit normally are not treated as abnormal by the OS, so the next boot does not offer to reopen everything.

### Preview-First Disk Cleanup

Cleanup starts with a preview, not a delete. Named rule sets decide what to scan — temporary files, trash, package caches, old logs, developer build caches, and so on. The preview lists every candidate with path, type, size, and age, plus a total. Nothing is removed until you explicitly confirm the exact set, and every removal is recorded.

### Quick Notes

A global shortcut opens a small plain-text popup from any application. You type, close it, and the note is still there later — even after a restart. There are no folders, tags, attachments, or sync. Copy keeps the note; cut removes it after putting the content on the clipboard. The CLI can read and write the same notes.

### Optional Local LLM API Bridge

When enabled, the assistant serves `POST /v1/messages` on `127.0.0.1` only. It is off by default, requires one of several locally managed client tokens, supports named upstream profiles and model mappings, and can pass requests through unchanged to an upstream that already speaks the Anthropic Messages API. Secrets are masked in the UI and never written to logs or command-line arguments.

### One Instance, Including Headless

Close the window and the assistant keeps running in the tray. Run a CLI command and it is handed to that same copy. On a machine with no display and no pending work, the assistant exits by itself — a useful detail for unattended jobs that would otherwise leave stray processes behind.

## What Makes This Different

The difference is restraint. KylinAssistant does not ask for an account, a cloud service, or telemetry. It does not add a second process for the API bridge. It does not delete before showing a preview. And it does not keep two copies of the truth for GUI and CLI users.

v0.1.4 is a maintenance release: there are no user-facing feature changes. The point is to keep that stable baseline easy to install and verify.

## Looking Ahead

The plug-in style task organization leaves room for more everyday tools without changing the runtime model. The current release remains the reference point for what is stable.

If you want to try it or upgrade:

- GitHub: https://github.com/KylinLabAI/KylinAssistant-App/releases/tag/v0.1.4
- Gitee: https://gitee.com/KylinLab/KylinAssistant-App/releases/tag/v0.1.4

A quiet tool should end the workday with you, not make you wait for it.
