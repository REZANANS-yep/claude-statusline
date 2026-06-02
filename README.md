# claude-statusline

Configure your Claude Code statusline to show limits, directory and git info

![demo](./.github/demo.png)

> **Patched fork** of [`nilbuild/claude-statusline`](https://github.com/nilbuild/claude-statusline).
> Adds a configurable timezone and 12h/24h clock for the rate-limit reset times, plus
> some safe performance cleanups. See [`FORK_NOTES.md`](./FORK_NOTES.md) for the full diff
> and **why you should not re-run the upstream `npx` installer** over this checkout.

## Install

Run the command below to set it up

```bash
npx @kamranahmedse/claude-statusline
```

It backups your old status line if any and copies the status line script to `~/.claude/statusline.sh` and configures your Claude Code settings.

## Display config: timezone & clock format (fork feature)

By default the reset times render in the host's local timezone using a 24-hour clock.
To override, copy [`statusline.conf.example`](./statusline.conf.example) to
`~/.claude/statusline.conf`:

```ini
# IANA zone (e.g. Europe/Warsaw, America/New_York) or "system" for host local time
STATUSLINE_TIMEZONE=Europe/Warsaw
# 24h or 12h
STATUSLINE_FORMAT=24h
```

Resolution order is **environment variables > `~/.claude/statusline.conf` > defaults**, so
`STATUSLINE_TIMEZONE=Asia/Tokyo` in the environment wins for a single session. Config lives
in its own file because Claude Code's `settings.json` rejects unknown keys.

## Requirements

- [jq](https://jqlang.github.io/jq/) — for parsing JSON
- curl — for fetching rate limit data
- git — for branch info

On macOS:

```bash
brew install jq
```

## Uninstall

```bash
npx @kamranahmedse/claude-statusline --uninstall
```

If you had a previous statusline, it restores it from the backup. Otherwise it removes the script and cleans up your settings.

## License

MIT
