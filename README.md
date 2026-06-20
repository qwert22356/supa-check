# supa-check

A lightweight CLI to monitor and wake paused [Supabase](https://supabase.com) free-tier projects — across multiple accounts.

Supabase free-tier projects pause after **1 week of inactivity**. `supa-check` lets you spot them at a glance and restore them without opening a browser.

## Features

- **Multi-account** — manage tokens for work, personal, side-projects, etc.
- **At-a-glance status** — color-coded table of all projects across all accounts
- **Interactive wake** — pick paused projects by number, or pass a ref directly
- **Zero runtime dependencies** — pure bash; only needs `curl` and `jq`

## Requirements

- macOS / Linux
- `curl` (pre-installed)
- `jq` — `brew install jq` / `apt install jq`

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/qwert22356/supa-check/main/supa-check \
  -o ~/.local/bin/supa-check && chmod +x ~/.local/bin/supa-check
```

Make sure `~/.local/bin` is on your `$PATH`:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
```

### Tab completion (zsh)

```bash
sudo mkdir -p /usr/local/share/zsh/site-functions
sudo curl -fsSL https://raw.githubusercontent.com/qwert22356/supa-check/main/completions/_supa-check \
  -o /usr/local/share/zsh/site-functions/_supa-check
exec zsh
```

## Setup

Get a **Personal Access Token** from:  
[https://supabase.com/dashboard/account/tokens](https://supabase.com/dashboard/account/tokens)

```bash
supa-check account add work       # prompts for token
supa-check account add personal   # add as many as you need
```

## Usage

```
supa-check                          List all projects (all accounts)
supa-check --account <alias>        List projects for one account
supa-check wake                     Interactive picker — shows all paused projects
supa-check wake --account <alias>   Pick from one account's paused list
supa-check wake --account <alias> <ref>   Wake a specific project by ref
supa-check wake all                 Wake all paused (single-account mode)
supa-check account add <alias>      Add an account
supa-check account remove <alias>   Remove an account
supa-check account list             List configured accounts
```

### Check all accounts

```
$ supa-check

Account: work  (3 projects)
──────────────────────────────────────────────────────────────
NAME                         STATUS        REF                    REGION
──────────────────────────────────────────────────────────────
my-app-prod                  ● active      abcdefghijklmnop       ap-southeast-1
staging                      ⏸  paused     qrstuvwxyz123456       ap-southeast-1
──────────────────────────────────────────────────────────────
1 paused — wake with: supa-check wake --account work

Account: personal  (1 projects)
──────────────────────────────────────────────────────────────
side-project                 ⏸  paused     xxxxxxxxxyyyyyyy       us-east-1
──────────────────────────────────────────────────────────────
1 paused — wake with: supa-check wake --account personal
```

### Interactive wake

```
$ supa-check wake

Paused projects across all accounts:

   1)  staging                    work / qrstuvwxyz123456
   2)  side-project               personal / xxxxxxxxxyyyyyyy

Wake which? (number, comma-separated, or 'all'): 1,2
→ Waking staging (work / qrstuvwxyz123456)...
✓ Restore requested for staging — takes ~30s.
→ Waking side-project (personal / xxxxxxxxxyyyyyyy)...
✓ Restore requested for side-project — takes ~30s.
```

### Wake by ref directly

```bash
supa-check wake --account work qrstuvwxyz123456
```

## Token storage

Tokens are stored in `~/.config/supa-check/accounts.json` with `chmod 600`.  
You can also use the environment variable `SUPABASE_ACCESS_TOKEN` for single-account use.

## License

MIT
