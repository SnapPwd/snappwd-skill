# SnapPwd CLI Usage

## Installation

```bash
npm install -g @snappwd/cli
```

## Commands

### Share a Secret

```bash
snappwd put "your-secret-here"
```

Output:
```
https://snappwd.io/g/abc123def456...#encryption-key...
```

### Share a File

```bash
snappwd put-file ./path/to/file
```

Examples:
```bash
# Share an .env file
snappwd put-file ./.env

# Share an SSH key
snappwd put-file ~/.ssh/id_rsa

# Share a config file
snappwd put-file ./config/credentials.json
```

### Retrieve a Secret

```bash
snappwd get "https://snappwd.io/g/abc123...#key..."
```

Text secrets are printed to stdout. Retrieval is one-time: a second `get` fails with a 404.

### Write a Secret Into a `.env` File

Requires CLI 1.5.0 or later. Writes a text secret into a dotenv file as `NAME=value` and prints only the path, never the value:

```bash
snappwd get "https://snappwd.io/g/abc123...#key..." --dotenv ./.env --var API_TOKEN
# Added API_TOKEN in /home/me/app/.env
```

- An existing `API_TOKEN=` or `export API_TOKEN=` line is replaced; otherwise a line is appended. Other lines are kept.
- A new file is created with mode 600; an existing file keeps its mode.
- The variable name and the file are checked before the link is opened, so a mistake does not burn it.
- Works for text links only. For file links, use `--output <path>`.

### Peek at Secret Metadata

View metadata without destroying the secret:

```bash
snappwd peek "https://snappwd.io/g/abc123...#key..."
```

## Options

| Flag | Description |
|------|-------------|
| `--api-url <url>` | Use a custom SnapPwd service instance |
| `-e, --expiration <seconds>` | `put` / `put-file`: seconds until an unopened link expires |
| `-o, --output <path>` | `get`: where to save a file link |
| `--dotenv <path>`, `--var <NAME>` | `get`: write a text secret into a dotenv file instead of printing it |
| `--help` | Show help |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `SNAPPWD_API_URL` | Default API URL for self-hosted instances |

## Self-Hosting

Point the CLI to your own SnapPwd service:

```bash
export SNAPPWD_API_URL="https://secrets.your-domain.com/api/v1"
snappwd put "Internal secret"
```

## Output Formats

The CLI outputs the full secure link including the encryption key in the URL fragment:

```
https://snappwd.io/g/<uuid>#<base58-encoded-key>
```

- The UUID identifies the encrypted secret on the server
- The key (after `#`) is the AES-256 encryption key, never sent to the server