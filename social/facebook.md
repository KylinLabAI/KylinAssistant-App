---
title: "KylinAssistant v0.1.4 — One Tray Assistant, Two Ways In"
platform: facebook
language: en-US
date: 2026-12-10
description: "KylinAssistant v0.1.4 is a maintenance release of a local assistant for smooth shutdown, safe cleanup, quick notes, and an optional local API bridge."
keywords: ["KylinAssistant", "v0.1.4", "desktop utility", "local tools"]
tags: ["productivity", "desktop app", "maintenance release"]
category: Tech
word_count: 290
author: "kylinlab.tech"
---

# KylinAssistant v0.1.4 — One Tray Assistant, Two Ways In

Ever had a build or download finish after you were ready to step away? The easy choice is to force the machine off — and then deal with applications that didn't close properly the next morning.

KylinAssistant is a small local assistant built for exactly that moment. It sits in the tray, but it also has a command line, and both talk to the same running copy.

## What It Does

- **Smooth shutdown**: pick a delay or a time, watch the countdown, cancel whenever you want, and let apps close properly.
- **Safer cleanup**: preview every candidate file with its size and age, then confirm before anything is deleted.
- **Quick notes**: press a global shortcut, type a plain-text note, and find it later — on this machine only.
- **Optional local LLM bridge**: off by default, reachable only from the same machine, and protected by a local token.

## Why It Feels Different

The assistant does not create a second copy when you send a command from a terminal. The request goes to the tray instance you already have. Long jobs can return an immediate "accepted" answer, so a script or AI agent does not have to wait around. And when a headless machine has nothing left to do, the assistant exits by itself.

No account, no cloud, no telemetry. v0.1.4 is a maintenance release, so the feature set stays the same — this update is about keeping the stable baseline easy to download.

If you want to try it or upgrade:

- GitHub: https://github.com/KylinLabAI/KylinAssistant-App/releases/tag/v0.1.4
- Gitee: https://gitee.com/KylinLab/KylinAssistant-App/releases/tag/v0.1.4

Would a tray assistant like this help with your end-of-day routine?
