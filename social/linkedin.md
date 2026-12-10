---
title: "KylinAssistant v0.1.4 — A Stable Local Assistant for People and Automation"
platform: linkedin
language: en-US
date: 2026-12-10
description: "KylinAssistant v0.1.4 is a maintenance release of a single-instance local assistant that gives people a tray GUI and automation a CLI with identical behavior."
keywords: ["KylinAssistant", "local tools", "automation", "maintenance release", "v0.1.4"]
tags: ["productivity", "automation", "developer tools"]
category: Tech
word_count: 442
author: "kylinlab.tech"
audience: "Engineers, developers, and power users who manage local machines and automation"
---

# KylinAssistant v0.1.4 — A Stable Local Assistant for People and Automation

Long-running work creates a small but persistent operations problem: the job finishes long after the person stops watching it, and the machine either waits or gets shut down in a way that leaves applications exiting badly. Disk hygiene has a similar shape — everyone knows caches and temporary files accumulate, but a cleanup tool that deletes the wrong thing is worse than no cleanup.

## The Problem

Most utilities choose a side. Desktop tools give a friendly tray icon but fail on headless machines. Command-line tools work over SSH but feel unfriendly for everyday use. Worse, the two forms often keep separate state, so what a person sees in a window is not what a script sees in a terminal.

## The Solution

KylinAssistant is a single-machine assistant built around one constraint: **one running instance, two entry points**. The GUI lives in the system tray for people; the CLI serves scripts, AI agents, and machines with no display. Both dispatch to the same instance, so a scheduled shutdown or a cleanup preview has one authoritative state.

### Key Features

- **Smooth shutdown**: schedule by delay or clock time, watch a live countdown, cancel at any point, and let applications close normally before stubborn ones are force-closed.
- **Preview-first cleanup**: named rule sets produce a full candidate list with size and age; deletion happens only after explicit confirmation and is logged.
- **Quick notes**: a global shortcut opens a small plain-text popup; notes stay local and survive restarts.
- **Optional LLM API bridge**: off by default, bound only to loopback, token-authenticated, and able to use named upstream profiles without adding a second runtime.
- **Automation-friendly output**: machine-readable results and instant acknowledgement for long jobs, with status available on demand.

## Business Impact

The value is not another dashboard — it is fewer ambiguous actions. A person can end the day without forcing a machine off. An automation job can request the same action and receive a structured result. A headless machine does not linger forever with nothing left to do.

## Target Audience

Engineers and power users who run builds, renders, downloads, or overnight jobs; teams using local AI tooling that needs a safe loopback endpoint; and anyone who wants local maintenance tasks without an account, cloud service, or telemetry.

v0.1.4 is a maintenance release with no user-facing feature changes. It keeps the released baseline stable.

Release links:

- GitHub: https://github.com/KylinLabAI/KylinAssistant-App/releases/tag/v0.1.4
- Gitee: https://gitee.com/KylinLab/KylinAssistant-App/releases/tag/v0.1.4

I'd love to hear how others handle clean shutdown and local disk hygiene in unattended workflows. What has worked for you?
