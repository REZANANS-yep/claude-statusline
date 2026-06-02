# Fork notes

Patched fork of [`nilbuild/claude-statusline`](https://github.com/nilbuild/claude-statusline)
(MIT). All changes are confined to `bin/statusline.sh` plus a new
`statusline.conf.example`. Branch: `tz-24h-config`.

## What changed

### 1. Configurable timezone + 12h/24h clock for reset times (the headline feature)

Upstream hard-codes a 12-hour clock (`%l:%M%p`) in the host's local timezone, with no way
to configure either. This fork adds:

- A `_tzdate` helper that runs `date` honoring a configured timezone, keeping the original
  BSD (`date -j -r`) → GNU (`date -d @epoch`) fallback.
- A rewritten `format_epoch_time()` that switches between `24h` (`%H:%M`) and `12h`
  (`%l:%M%p`, lowercased) and applies the configured zone. Source-agnostic: it always
  receives epoch seconds, so both the stdin and the API-fallback paths are covered.
- The same timezone is applied to the optional "extra usage" monthly reset date.

Config is read in `bin/statusline.sh` right after the effort-level read:

- Resolution order: **env vars > `~/.claude/statusline.conf` (KEY=VALUE) > defaults**.
- Defaults: `system` (host local time) + `24h`.
- Keys: `STATUSLINE_TIMEZONE` (an IANA zone like `Europe/Warsaw`, or `system`/`local`)
  and `STATUSLINE_FORMAT` (`24h` | `12h`).

**Why a separate config file and not `settings.json`:** Claude Code validates
`~/.claude/settings.json` against a strict schema and rejects unknown keys, so display
options must live elsewhere. `~/.claude/statusline.conf` is adjacent, easy to find, and
survives Claude Code upgrades.

**POSIX gotcha handled:** an empty `TZ` means UTC, *not* host-local. So for `system`/empty
the helper calls `date` with **no** `TZ` prefix instead of `TZ=""` — otherwise "system"
would wrongly show UTC on non-UTC hosts.

### 2. Safe performance cleanups (no output change)

The statusline is an external process Claude Code spawns only to render the status bar — it
has **zero** effect on the model (tokens, context, latency). These are host-side tidy-ups:

- **5 `jq` spawns → 1**: the top-line fields (model, context size, token counts) are pulled
  in a single `jq ... | @tsv` read instead of five separate `echo "$input" | jq` pipelines.
- **`git` calls guarded with `timeout 1`**: the three git lookups can't stall the statusline
  on a slow or network-mounted repo.
- **`curl --max-time 5 → 2`**: the usage-API fallback (already rarely hit — it only runs
  when Claude Code does not pass `rate_limits` on stdin) fails faster onto its cache.
- Reset-time post-processing (`sed`/`tr`) collapsed inside `format_epoch_time`.

## ⚠️ Do not re-run the upstream installer over this checkout

`npx @kamranahmedse/claude-statusline` (or `npx github:nilbuild/claude-statusline`) would:

1. overwrite `~/.claude/statusline.sh` with the **unpatched** upstream script, and
2. re-point `statusLine.command` in `settings.json` back to `~/.claude/statusline.sh`.

This fork is run directly from its own folder. The live Claude Code config points at
`bin/statusline.sh` here, e.g.:

```json
"statusLine": { "type": "command", "command": "bash \"/root/claude-statusline/bin/statusline.sh\"" }
```

Maintain the fork manually; pull upstream and re-apply these changes when needed.
