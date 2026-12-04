---
name: onepassword-outside-sandbox
description: >-
  Run git push, gh, and op commands outside the Cursor sandbox when 1Password
  provides credentials. Use when git push fails with op-daemon, op read, or
  "not currently signed in", or when the user mentions 1Password auth in WSL.
---

# 1Password auth outside sandbox

Git and GitHub CLI on this machine resolve HTTPS tokens via **1Password CLI** (`op read`), not stored git credentials.

## When to load this skill

- `git push` / `git pull` / `gh` commands need network + credential access
- Errors mention `op-daemon.pid`, `op read`, `couldn't start daemon`, or `You are not currently signed in`
- User asks to push and mentions sandbox or 1Password

## Required shell permissions

Always run git/gh/op credential commands with **`required_permissions: ["all"]`**.

The default sandbox blocks:
- 1Password daemon socket (`/run/user/*/op-daemon.pid`)
- Shell plugin integration used by `gh`
- Git credential helpers that invoke `op read`

Do **not** retry the same push inside the sandbox after a credential failure — escalate to `all` first.

## Pre-flight checklist

Before push/pull/auth operations:

```bash
op account list          # confirms CLI works
op whoami 2>/dev/null    # confirms signed in (optional)
git remote -v
git status
```

If `op account list` fails with daemon errors, **stop and ask the user to sign in** — the agent cannot complete interactive `op signin`.

## User must sign in (agent cannot fix alone)

When you see:

```
couldn't start daemon: open /run/user/1000/op-daemon.pid: no such file or directory
You are not currently signed in. Please run `op signin`
```

Tell the user to run in their terminal (WSL):

```bash
eval "$(op signin --account my)"
git push origin master   # or their branch
```

Requirements on their side:
- 1Password desktop app running with **app integration** enabled
- WSL integration enabled in 1Password settings
- Signed-in session (`op signin`)

## Push workflow

1. Confirm explicit push consent (see ci-push skill if in plugin repo).
2. Run with `required_permissions: ["all"]`:

```bash
git push origin HEAD
# or
git push -u origin <branch>
```

3. If auth still fails after `all` permissions → report daemon/sign-in state; do **not** loop on sandbox retries.

## Git credential pattern on this machine (WSL)

Global git config must call **`op.exe`** (Windows CLI via interop), not Linux `op`.
Linux `op` fails here because `/run/user/$UID/op-daemon.pid` is missing under WSL.

```
credential.https://github.com.helper → op.exe read 'op://…/token' | tr -d '\r'
```

Strip `\r` from `op.exe` output. Keep the `op://` item UUID in sync with a working GitHub PAT.

## GitHub MCP

`~/.cursor/mcp.json` launches GitHub MCP via:

```
bash /home/opsxe/.local/bin/github-mcp-from-op.sh
```

Cursor spawns MCP with a **minimal PATH** (no `op.exe`, no zsh aliases). The launcher therefore:

1. Uses **`/usr/bin/gh auth token`** first — token lookup only. That Ubuntu binary is old; do not copy this path for `gh pr` or other subcommands.
2. Falls back to **`op.exe read`** from `~/.config/cursor/github-op-ref` when gh is unavailable.

Keep `~/.config/cursor/github-op-ref` in sync with the 1Password item UUID used for GitHub. After changing auth, reload MCP in Cursor (Settings → MCP → github, or restart the window).

If MCP logs show `authorization prompt dismissed` for op, unlock 1Password on Windows — gh fallback should still work when `gh auth status` is green.

## gh CLI

Run the `gh` executable on `PATH`. On this machine that is `~/.local/bin/gh` (2.106.0). Do not call `/usr/bin/gh` for subcommands. That Ubuntu package is 2.45.0, still requests classic project cards, and `gh pr edit` fails with `repository.pullRequest.projectCards`.

If `PATH` has no `gh` executable, `/usr/bin/gh` is the last resort. Say that it is the old package before using it.

A shell alias `gh` → `op plugin run -- gh` needs the Linux 1Password daemon. Skip the alias and call the `PATH` binary:

```bash
"$(whence -p gh)" …
```

`whence -p` is zsh. In bash, use `type -P gh`. Both print the executable and ignore the alias.

## Error → action map

| Error | Likely cause | Agent action |
|---|---|---|
| `op-daemon.pid: no such file` | Daemon not running / not signed in | Ask user to start 1Password app + `op signin` |
| `Invalid username or token` after op error | Token not fetched | Same — sign-in required |
| Sandbox-only failure on first try | Missing `all` permission | Retry once with `required_permissions: ["all"]` |
| `Shell Plugins can only be used with the 1Password app integration` | Desktop integration off | Ask user to enable in 1Password → Developer |
| `repository.pullRequest.projectCards` | Command used `/usr/bin/gh` 2.45.0 | Rerun with the `PATH` `gh` (2.106.0). Do not switch the edit to the REST pulls API |

## Do not

- Store or echo tokens from `op read`
- Run `op signin` interactively on the user's behalf without approval
- Force-push unless explicitly requested
- Assume sandbox `network` permission is enough for 1Password — it is not
