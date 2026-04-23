# bearcli-remote

Drop-in replacement for [`bearcli`](https://community.bear.app/t/bear-2-8-beta-official-cli-claude-connector-and-mcp-server/19040) that runs commands on a remote Mac over SSH.

Access your Bear notes from a machine where Bear isn't installed (e.g., a work laptop without your personal iCloud) by forwarding commands to a Mac at home via [Tailscale](https://tailscale.com) or any SSH-reachable network.

## Prerequisites

- A Mac running Bear 2.8+ with `bearcli` available
- SSH key access from your work machine to the remote Mac
- Network connectivity between the two (Tailscale recommended)

### Remote Mac setup

Symlink `bearcli` on the remote Mac:

```bash
sudo mkdir -p /usr/local/bin && sudo ln -sf /Applications/Bear.app/Contents/MacOS/bearcli /usr/local/bin/bearcli
```

Enable Remote Login: **System Settings > General > Sharing > Remote Login > On**

## Install

```bash
# Clone
git clone https://github.com/bborysenko/bearcli-remote.git

# Symlink as bearcli
sudo ln -sf "$(pwd)/bearcli-remote/bearcli-remote" /usr/local/bin/bearcli

# Set remote host
export BEARCLI_REMOTE_HOST=your-mac-mini  # Tailscale hostname or IP
```

Add the export to your shell profile (`~/.zshrc` or `~/.bashrc`) to persist it.

## Configuration

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `BEARCLI_REMOTE_HOST` | Yes | — | Hostname or IP of the remote Mac |
| `BEARCLI_REMOTE_USER` | No | `$USER` | SSH user on the remote Mac |
| `BEARCLI_REMOTE_BEARCLI` | No | `/usr/local/bin/bearcli` | Path to `bearcli` on the remote |

## Usage

Works exactly like `bearcli` — same commands, same flags, same output:

```bash
# List notes
bearcli list --limit 5 --format json

# Search
bearcli search "@today #work" --format json

# Read a note
bearcli cat --title "Meeting Notes"

# Create a note
bearcli create "New Note" --tags work --content "Hello from remote"

# Pipe content via stdin
printf "---\ntitle: Note\n---\nBody" | bearcli create

# Download an attachment
bearcli attachments save <note-id> --filename photo.jpg > photo.jpg

# Upload an attachment
cat photo.jpg | bearcli attachments add <note-id> --filename photo.jpg
```

## How it works

The script forwards all arguments over SSH with proper shell quoting. stdin/stdout are passed through transparently, including binary data for attachments.

The `open` command will warn that it opens Bear on the remote Mac, not locally.

## Works with bear-skills

Pair with the [bear-skills](https://github.com/bborysenko/bear-skills) Claude Code plugin for AI-assisted note management over the remote connection.

## License

MIT
