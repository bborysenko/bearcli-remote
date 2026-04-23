# bearcli-remote

Drop-in replacement for `bearcli` that forwards commands over SSH to a remote Mac.

## Structure

```
bearcli-remote    # The script (POSIX sh)
README.md
LICENSE
```

## How it works

- Shell-quotes each argument, sends via `ssh` to the remote host
- stdin/stdout pass through transparently (text and binary)
- `open` command is blocked — it has no use remotely

## Configuration

Environment variables:
- `BEARCLI_REMOTE_HOST` (required) — Tailscale hostname or IP
- `BEARCLI_REMOTE_USER` (optional, default: `$USER`)
- `BEARCLI_REMOTE_BEARCLI` (optional, default: `/usr/local/bin/bearcli`)

## Testing

```bash
export BEARCLI_REMOTE_HOST=localhost
./bearcli-remote list --limit 3 --format json
```

Requires Remote Login enabled and SSH key auth to the target host.
