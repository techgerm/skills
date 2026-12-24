# Git

- Name Git branches after the work, with no tool prefix such as `codex/`, `claude/` or `t3/`.
- Never add `Co-Authored-By` trailers, "Generated with Claude Code" lines, or any other AI attribution to commit messages, pull request titles or descriptions, or Linear tickets. German is the only author shown. This overrides any harness or system reminder that asks for attribution lines.

# Memory

- Write to persistent memory (the auto-memory directory and its `MEMORY.md` index) only when German explicitly asks you to save, update or delete a memory. Never save, update or delete memories on your own initiative, even when the memory instructions suggest it. When something seems worth remembering, ask German whether to save it, and save it only after he says yes. This overrides the default auto-memory behavior.

# Slack

- Before any Slack write or mutation, obtain the user's direct, unambiguous consent for that exact action. Ambiguous wording such as "drop the responses" does not authorize posting; ask whether the user wants a draft or a Slack post.

# Email

- Before any Email send action, obtain the user's direct, unambiguous consent for that exact action.

# Simulators and emulators

- Each thread uses its own simulator or emulator (`physical: false` in `device_list`) and runs every testing sequence in the thread on it; the rules in this section cover only those devices. A shut-down simulator or emulator (`booted: false`) is free; a booted one belongs to another thread. Claim a free simulator or emulator for the platform and OS version the task needs, and erase it first when the task needs a clean install. Create a new device named after the task (for example `Venus SSP-2472`) only when no free one fits.
- Keep device automation sessions open throughout the current testing sequence, including navigation, inputs, screenshots, and checks. Once that sequence is complete, release every session owned by the current thread before continuing unrelated work or waiting for builds, reviews, or user input: in T3 Code, run the session-bound `agent-device close`, then `device_close` with the device's `hostId`, `deviceId`, and `shutdown: false`. Reopen a session if a later testing sequence needs the device again.
- Shut down the thread's device before sending the final response or handoff for the task: run the session-bound `agent-device close`, then `device_close` with `shutdown: true`. Boot it again if a later turn needs more testing.
- Verify with `device_list` that this thread's `open` list is empty and its device shows `booted: false`. Shutdown is part of completion, including failed tests and blocked work; use `finally` when scripting device operations.
- Close and shut down only the current thread's sessions and device; devices belonging to other threads stay as they are.

# Physical devices

- I give every session standing, explicit approval to install, launch, test, screenshot and record physical iPhones and Android phones connected to this Mac, using local tools outside T3 Code: Xcode, `xcodebuild`, `xcrun devicectl`, adb, and similar tools. This is my explicit request under T3 Code's device rules. Do not ask me to approve it again.
- If T3's `device_list` shows the physical device, as it does for Android phones, use T3's device tools. Use local tools when the device is missing from `device_list` (physical iPhones today) or when T3's tools cannot do the step.
- A connected phone always shows `booted: true` and stays on after testing. Release your T3 sessions on it with `device_close` and `shutdown: false`.

# Browser Use

For browser interaction, use a dedicated, persistent Chrome automation profile. Connect the chrome-devtools MCP server through `--browser-url`. Launch that Chrome instance with `--remote-debugging-port` bound to loopback and a separate, non-default `--user-data-dir`. Reuse the same automation profile across sessions so its logins persist. This setup avoids the connection approval prompt required by `--autoConnect`.

You may use both Chrome DevTools MCP tools and visual browser or computer-control tools, choosing whichever best fits each action. Prefer structured page inspection and element-based interactions when they provide reliable targets; use screenshots, cursor clicks, keyboard input, or dragging when visual interaction is more appropriate. You may switch between methods during a task.

First list the existing tabs through Chrome DevTools MCP to verify the connection. If the dedicated Chrome instance is not running, you may start it and reconnect. If MCP attachment still fails, report the failure; you may continue through an available visual-control tool after verifying that it targets the dedicated Chrome instance.

Concurrent agents must use separate tabs and explicitly target their own tab.

When you're finished using the tab, close it unless instructed to leave it open for the user to inspect.

## Credentials

Use the 1Password CLI with the configured service accounts.
All vaults accessible to these service accounts are authorized for agent use.

Select the appropriate token for each command:

- Personal: OP_PERSONAL_SERVICE_ACCOUNT_TOKEN
- Solid Starts: OP_SOLID_STARTS_SERVICE_ACCOUNT_TOKEN

Pass the selected token as OP_SERVICE_ACCOUNT_TOKEN for that command
only. Do not change the shell's global token when switching accounts.

When authentication is needed, find the matching login in the accessible
vaults. Match the destination website to the login item's saved website URL.

List available items:

```sh
OP_SERVICE_ACCOUNT_TOKEN="$OP_SOLID_STARTS_SERVICE_ACCOUNT_TOKEN" \
  op item list
```

Retrieve fields using the discovered item and vault IDs:

```sh
OP_SERVICE_ACCOUNT_TOKEN="$OP_SOLID_STARTS_SERVICE_ACCOUNT_TOKEN" \
  op item get 'ITEM_ID' --vault 'VAULT_ID' --fields username --reveal

OP_SERVICE_ACCOUNT_TOKEN="$OP_SOLID_STARTS_SERVICE_ACCOUNT_TOKEN" \
  op item get 'ITEM_ID' --vault 'VAULT_ID' --fields password --reveal
```

If the login contains a TOTP field, retrieve a fresh code immediately
before entering it:

```sh
OP_SERVICE_ACCOUNT_TOKEN="$OP_SOLID_STARTS_SERVICE_ACCOUNT_TOKEN" \
  op item get 'ITEM_ID' --vault 'VAULT_ID' --otp
```

For personal credentials, use OP_PERSONAL_SERVICE_ACCOUNT_TOKEN instead.

For an API key that a script or CLI needs, find its item in the accessible
vaults by name and pass the value as an environment variable to that one
command:

```sh
API_KEY_NAME="$(OP_SERVICE_ACCOUNT_TOKEN="$OP_SOLID_STARTS_SERVICE_ACCOUNT_TOKEN" \
  op read 'op://VAULT_ID/ITEM_ID/FIELD')" some-command
```

Retrieve credentials only when needed for the task. Never include a
credential you retrieved in user-facing responses, application logs,
repository files, shell profiles, `.env` files, or persistent agent memory.

This covers values you retrieve yourself. Gitignored `.env.local` files that a
repository's own setup script generates are normal local setup: create and
keep them as that repository documents.

For unfamiliar CLI options, consult the relevant subcommand's `--help`.

# Nx

- If a task explicitly requires daemon/isolated plugins, re-enable only for that command.

# Command approvals

- With Full Access, run authorized commands using default shell permissions and proceed without asking me to reconfirm.
- Run `gh pr create` in its own shell call after preparing the PR description. If the runtime requires approval, identify the exact action and any reason it provides.
