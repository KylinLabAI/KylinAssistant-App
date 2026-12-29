# KylinAssistant — User Manual

[中文版本](user_manual.zh.md)

![KylinAssistant Logo](https://gitee.com/KylinLab/KylinAssistant-App/raw/master/user_manual/resources/logo_256.png)

## Introduction

Welcome to KylinAssistant. This manual is organized by what you want to accomplish: use the tray window, drive the same actions from a terminal, work on a machine without a display, or grant the one-time operating-system permission needed for some actions.

KylinAssistant keeps one running instance per signed-in user. The GUI and CLI are two doors into that same instance, so state such as a pending shutdown or a cleanup preview is never split between copies.

## Download

Always use the latest release page; it redirects to the newest published version.

- GitHub (latest): https://github.com/KylinLabAI/KylinAssistant-App/releases/latest
- Gitee (latest): https://gitee.com/KylinLab/KylinAssistant-App/releases/latest

## Desktop User Guide

### Getting Started

#### Task: Start the assistant

**Prerequisites:**
- You have downloaded the build for Windows or macOS from the latest release page.

**Steps:**
1. Run the downloaded executable.
   - You will see: the assistant starts in the system tray; the main window does not open by itself.
2. Click the tray icon and choose **Show window**.
   - You will see: one window with a left navigation rail: Overview, Scheduled Shutdown, Disk Cleanup, Notes, LLM Bridge, Account, Settings, and About.

**Expected result:** The tray icon is present, and the assistant is running with no second copy.

![KylinAssistant Overview window](https://gitee.com/KylinLab/KylinAssistant-App/raw/master/user_manual/resources/01-overview.png)

*Overview window with instance state, pending tasks, quick actions, and recent activity.*

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| The window closes when I click its close button. | This is expected: close hides the window to the tray. Use the tray menu to quit. |
| The tray icon is hidden by the OS. | Check the system tray overflow area and keep the assistant running from there. |

#### Task: Schedule a smooth shutdown

**Prerequisites:**
- The assistant is running.
- On macOS, be ready to enter the system password once when the plan starts.

**Steps:**
1. Open **Scheduled Shutdown**.
2. Choose **Delay** and enter a duration, or choose **At time** and pick a clock time.
3. Select **Start**.
   - You will see: a live countdown and the remaining time in the tray tooltip.
4. To stop the plan before zero, select **Cancel** in the tab or in the tray menu.

**Expected result:** If the countdown reaches zero, open applications are asked to close normally first, stubborn applications are force-closed after a grace period, and the machine shuts down cleanly. If you cancel, nothing is shut down.

![Scheduled Shutdown tab](https://gitee.com/KylinLab/KylinAssistant-App/raw/master/user_manual/resources/02-scheduled_shutdown.png)

*Scheduled Shutdown tab with delay/time options, the active plan, and cancel control.*

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| A plan is already active. | Confirm that you want to replace it, or keep the existing plan. |
| A clock time in the past is rejected. | Pick a time later than now, or switch to a delay. |
| The macOS password prompt is declined. | The plan is not created; start again and approve the one-time prompt. The password is never saved. |

#### Task: Preview and run disk cleanup

**Prerequisites:**
- The assistant is running.

**Steps:**
1. Open **Disk Cleanup**.
2. Select the rule sets to include (for example temporary files, trash, package caches, old logs, or developer build caches). Browser cache is off by default.
3. Select **Scan (preview)**.
   - You will see: a table of candidates with path, type, size, and age, plus a total.
4. Review the list, then select **Apply cleanup**.
5. Confirm the dialog that states the exact item count and total size.

**Expected result:** Only the confirmed items are removed, a summary shows what was freed, and a removal record is kept. Nothing is deleted before the confirmation step.

![Disk Cleanup tab](https://gitee.com/KylinLab/KylinAssistant-App/raw/master/user_manual/resources/03-disk_clean.png)

*Disk Cleanup tab with rule sets, preview controls, candidate table, and cleanup audit.*

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| The apply button is disabled. | Run a preview first; apply is unavailable until a preview exists. |
| Some items fail to delete. | The result report lists per-item failures; review the paths and retry after closing the owning application. |
| A scan seems slow. | Scans report progress and can be cancelled; wait for the incremental results or cancel and narrow the rule sets. |

#### Task: Capture and manage quick notes

**Prerequisites:**
- The assistant is running.

**Steps:**
1. Press `CmdOrCtrl+Shift+N` from any application to open the Quick Note popup.
   - You will see: a small popup with a note list and a plain-text editor focused for typing.
2. Type the note. A title is optional; leave it blank and the first non-empty line becomes the label.
3. Close the popup with its close button or `Esc`.
4. Open the **Notes** tab later to read, copy, cut, rename, or delete notes.

**Expected result:** The note is kept without a save button, survives restarts, and is visible from both the popup and the Notes tab. **Copy** keeps the note; **Cut** removes it after placing its content on the clipboard.

![Notes tab](https://gitee.com/KylinLab/KylinAssistant-App/raw/master/user_manual/resources/04-notes.png)

*Notes tab with the note list, editor, and copy/cut/rename/delete actions.*

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| The shortcut does not open the popup. | Another application may own the same combination; use the tray menu or the Notes tab instead. |
| An empty note disappears. | Empty notes are not kept; type some content first. |
| A note title is blank. | Enter a title in the title field; a blank rename is rejected. |

#### Task: Configure the optional local LLM API bridge

**Prerequisites:**
- You want local tools on the same machine to call an Anthropic-compatible endpoint.
- You have an OpenAI-compatible upstream URL and API key if you are not using pass-through.

**Steps:**
1. Open **LLM Bridge**.
2. Create a named upstream profile with the upstream base URL, API key, and model mappings. Enable pass-through only if the upstream already speaks the Anthropic Messages API.
3. Create at least one client token and copy the client snippet.
4. Turn on the enable switch and choose a listen port (default `9021`).
5. Select **Start**.
   - You will see: the status changes to `listening`.

**Expected result:** Local tools on the same machine can call `POST /v1/messages` with a client token. The bridge is off by default, binds only to `127.0.0.1`, and does not add a second process.

![LLM Bridge service configuration](https://gitee.com/KylinLab/KylinAssistant-App/raw/master/user_manual/resources/05-llm_bridge_service.png)

*LLM Bridge service configuration with the bridge switch, listen port, and upstream profile.*

![LLM Bridge client tokens and snippet](https://gitee.com/KylinLab/KylinAssistant-App/raw/master/user_manual/resources/05-llm_bridge_token.png)

*Client tokens and snippet view; token values stay masked until you explicitly reveal or copy them.*

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| Start fails with a port error. | Choose a free port between `1024` and `65535`; port `9020` is reserved. |
| Requests are refused with 401. | Create a client token and send it as `Authorization: Bearer <token>` or `x-api-key`. |
| The upstream URL is rejected. | Non-loopback HTTP URLs are not allowed; use HTTPS for remote upstreams. |
| A profile switch fails. | The previous active profile is kept; check the inline error and try again. |

#### Task: Manage your account and license

**Prerequisites:**
- The assistant is running.
- The account service is enabled in this build (otherwise the tab says account features are not enabled in this build).

**Steps:**
1. Open **Account** in the left navigation rail.
   - You will see: the **Service**, **Device**, **Account** and **License** rows with the current state written in text.
2. To activate a license on this device, select **Enter a license key**, paste the key, and confirm.
3. To sign in with an existing account, select **Sign in**, enter your email or phone and password, and confirm.
4. To create a new account, select **Create a new account** (or **Use an existing account** to attach this device to an existing account), fill in the details, and select **Continue**.
5. To sign out, select **Sign out**.

**Expected result:** The License row shows the current state — Active, Trial, Expired, Revoked or No license — with the expiry date when known. When the service cannot be reached the page says so in text and offers Retry; when a saved entitlement is available the page notes that the assistant is working offline (offline grace).

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| The tab says account features are not enabled in this build. | This build was made without the account service configured; every other tool is unaffected. |
| The service shows Not reachable. | Check the network connection and select Retry. Shutdown, cleanup, notes and the LLM bridge still work. |
| Sign-in fails with incorrect details. | Check the email or phone and password; after too many attempts, wait a moment and try again. |
| A license key cannot be activated. | Check that the key was copied in full and belongs to this product. Keep the key safe — it is the only way to restore the license on another device. |

#### Task: Check status and quit

**Prerequisites:**
- The assistant is running.

**Steps:**
1. Open **Overview** or **About** to see instance state, pending tasks, and version.
2. To exit the assistant completely, open the tray menu and choose **Quit**.

**Expected result:** You can see what the assistant is doing at any time, and only an explicit Quit ends the process.

![About page](https://gitee.com/KylinLab/KylinAssistant-App/raw/master/user_manual/resources/07-about.png)

*About page with product identity, version, and local-first behavior.*

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| Closing the window did not stop the app. | Expected: closing hides to tray. Choose **Quit** from the tray menu. |

#### Task: Send feedback

**Prerequisites:**
- The main window is open.

**Steps:**
1. Select **Feedback** at the bottom of the navigation rail.
2. Choose the feedback type, describe the issue or suggestion, and optionally enter your email.
3. Select **Submit**.

**Expected result:** The feedback form is submitted. Use it for product feedback; do not paste secrets, tokens, or private files into the form.

![App Feedback form](https://gitee.com/KylinLab/KylinAssistant-App/raw/master/user_manual/resources/08-feedback.png)

*Feedback form with type, details, email, and submit controls.*

## Command-line User Guide

The examples below use `KylinAssistant` as the executable name. Substitute the name of the file you downloaded.

### Global flags

| Flag | Action |
|------|--------|
| `--json` | Print machine-readable output for scripts and AI agents. |
| `--wait` | Wait for a long job to finish; without it, long jobs return an acknowledgement immediately. |
| `--gui` / `--headless` | Override which shell handles the request; rarely needed. |
| `--version` | Print the installed version. |

#### Task: Schedule, inspect, or cancel a shutdown

**Prerequisites:**
- The executable is on your `PATH`, or you are running it by full path.

**Steps:**
1. Schedule a delay: `KylinAssistant shutdown --in <duration> --json`
2. Or schedule a clock time: `KylinAssistant shutdown --at HH:MM --json`
3. Check the plan: `KylinAssistant shutdown --status --json`
4. Cancel it: `KylinAssistant shutdown --cancel --json`
5. Replace an active plan: add `--replace` when scheduling.
6. On macOS, pass the one-time password through stdin with `--sudo-password-stdin`.

**Expected result:** A long job answers immediately unless `--wait` is used; status and cancel work from any terminal.

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| A second command starts a second copy. | It should not; later requests are handed to the running instance. Check that only one copy is running. |
| The command appears to return too early. | That is the instant-return mode; use `--wait` if you need the final result. |

#### Task: Preview and apply disk cleanup

**Prerequisites:**
- The assistant is available from the command line.

**Steps:**
1. Preview: `KylinAssistant cleanup scan [--rules <name,...>] --json`
2. Apply exactly the confirmed candidates: `KylinAssistant cleanup apply --ids <id,...> --json`, or use `--all` after reviewing the preview.
3. Cancel a running scan: `KylinAssistant cleanup cancel-scan [--scan-id <id>] --json`

**Expected result:** The preview lists every candidate and total; deletion happens only on the explicit apply step and is logged.

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| No candidates are listed. | Check the selected rule sets and their thresholds. |
| An apply is refused. | Run a preview first and apply only IDs from that preview. |

#### Task: Work with notes from the CLI

**Prerequisites:**
- The assistant is available from the command line.

**Steps:**
1. Add: `KylinAssistant note add [text] [--title "Meeting notes"]`
2. List: `KylinAssistant note list --json`
3. Read one: `KylinAssistant note get --id <id>`
4. Append, replace, or rename: `note append --id <id> --text <text>`, `note update --id <id> --text <text> [--title "New title"]`, `note rename --id <id> --title "New title"`
5. Take the content out or remove the note: `note cut --id <id>`, `note delete --id <id>`

**Expected result:** Notes are readable from both surfaces, kept locally, and never touched by disk cleanup. `note add` without a text argument reads the whole note from stdin.

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| An ID is not found. | Run `note list` and copy the exact ID. |
| A blank title is rejected. | Supply a non-blank title when renaming. |

#### Task: Check overall status and version

**Prerequisites:**
- The assistant is available from the command line.

**Steps:**
1. Run `KylinAssistant status --json`.
2. Run `KylinAssistant --version`.

**Expected result:** Machine-readable state and version are returned without opening a window.

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| Output is hard to parse. | Add `--json` to receive the response envelope. |

#### Task: Manage the local LLM API bridge from the CLI

**Prerequisites:**
- The bridge has been configured in the GUI or through the bridge command surface.

**Steps:**
1. Check state: `KylinAssistant bridge status --json`
2. List profiles and tokens: `KylinAssistant bridge profile list --json`, `KylinAssistant bridge token list --json`
3. Start or stop: `KylinAssistant bridge start --json`, `KylinAssistant bridge stop --json`

**Expected result:** The listener state changes without a second process. Secrets are masked in output and are never passed as command-line arguments.

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| Status shows an error. | Check the inline error, the selected profile, and whether the listen port is free. |
| Tokens are not accepted. | Add or re-enable a client token; revocation takes effect on the next request. |

## Screenless-Machine User Guide

**Prerequisites:**
- A machine with no display, reachable over a terminal session.
- The CLI build for that platform (Windows, macOS, or Linux).

**Steps:**
1. Run an action, such as a shutdown schedule or a cleanup preview, with `--json` if another program will read the result.
2. Let long jobs return immediately; check progress later with the matching `--status` command.
3. When the machine has no display and no pending work remains, the assistant exits by itself. A scheduled job keeps it alive until the job is done.
4. If a command is issued while the assistant is already running, it is handed to that instance.

**Expected result:** The machine can be managed without a GUI, and no duplicate instance is created.

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| The assistant exits unexpectedly. | It self-exits only when nothing is pending; schedule a job to keep it alive. |

## Administrator Guide

**Prerequisites:**
- An action the OS restricts, such as scheduling shutdown on macOS.

**Steps:**
1. Start the restricted action from the GUI or CLI.
2. Approve the one-time system password or elevation prompt at the moment it is requested.
   - On macOS from the CLI, provide the password through `--sudo-password-stdin`.
3. Declining the prompt leaves the machine unchanged and the plan is not created.

**Expected result:** Permission is granted only when needed. The app never offers to remember the password, never weakens system security settings, and never edits sudoers or permission databases.

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| A cancel asks for the password again. | Cancellation reuses the retained in-memory password until the app restarts. |

## Shared Tasks

### Settings

**Prerequisites:**
- The main window is open.

**Steps:**
1. Open **Settings**.
2. Adjust launch at login, default mode, theme, and log/data folder locations as needed.
3. Changes apply immediately; there is no save button.

**Expected result:** The assistant follows the chosen theme and startup behavior, and folder locations remain visible for review.

![Settings page](https://gitee.com/KylinLab/KylinAssistant-App/raw/master/user_manual/resources/06-settings.png)

*Settings page with launch, default mode, theme, timezone, language, and folder locations.*

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| The theme does not match the system. | Switch the theme setting back to **follow system**. |

## Appendix

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `CmdOrCtrl+Shift+N` | Open the Quick Note popup from any application. |
| `Esc` (in the Quick Note popup) | Flush pending changes and hide the popup. |

### Glossary

| Term | Definition |
|------|------------|
| Smooth shutdown | A shutdown that asks applications to close normally before forcing stubborn ones, avoiding next-boot "reopen everything" prompts. |
| Preview | The full candidate list shown before a cleanup or other consequential action. |
| Instance | The single running copy of KylinAssistant shared by GUI and CLI. |
| Rule set | A named group of cleanup targets, such as temporary files or old logs. |
| Client token | A local credential required by the optional LLM API bridge. |
| License key | The key you enter in the Account tab to activate a license on this device. |
| Offline grace | A period in which a saved entitlement keeps working while the account service is unreachable. |
