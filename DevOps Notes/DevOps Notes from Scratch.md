# The Complete DevOps Engineering Study Guide

> **Scope:** This guide takes you from Linux fundamentals through production-grade Kubernetes, CI/CD, IaC, and DevSecOps. Every topic follows the same structure: **Concept → Architecture → Commands → Real-World Example → Best Practices**. Code blocks are copy-pasteable and commented for production use.

---

## Table of Contents

- [Module 1: Fundamentals of Computing, Linux & Scripting](#module-1-fundamentals-of-computing-linux--scripting)
- [Module 2: Version Control & Git Workflows](#module-2-version-control--git-workflows)
- [Module 3: Containerization with Docker](#module-3-containerization-with-docker)
- [Module 4: CI/CD Pipeline Automation](#module-4-cicd-pipeline-automation)
- [Module 5: Infrastructure as Code (IaC) & Configuration Management](#module-5-infrastructure-as-code-iac--configuration-management)
- [Module 6: Container Orchestration with Kubernetes](#module-6-container-orchestration-with-kubernetes-k8s)
- [Module 7: Observability, Monitoring & Security (DevSecOps)](#module-7-observability-monitoring--security-devsecops)

---

# Module 1: Fundamentals of Computing, Linux & Scripting

## 1.1 Linux File System Navigation, Permissions & Process Management

### Concept & Purpose

Linux runs the vast majority of production servers, containers, and cloud VMs. A DevOps engineer must be fluent in the filesystem hierarchy, the permission model (which governs security boundaries), and process/service management (which governs uptime and debugging). Every container image, every Kubernetes node, and every CI runner is Linux under the hood — this is the bedrock layer everything else sits on.

> **Key takeaway:** If you can't confidently navigate, secure, and inspect a Linux box, you cannot reliably operate anything built on top of it — Docker, Kubernetes, and CI runners are all just processes on a Linux kernel.

### Architecture / Key Components

| Component | Description | Common Location |
|---|---|---|
| **Root (`/`)** | Top of the filesystem tree | `/` |
| **`/etc`** | System-wide configuration files | `/etc/nginx`, `/etc/passwd` |
| **`/var`** | Variable data — logs, caches, spool files | `/var/log`, `/var/lib` |
| **`/home`** | User home directories | `/home/ubuntu` |
| **`/usr`** | User-installed binaries & libraries | `/usr/bin`, `/usr/local/bin` |
| **`/proc`** | Virtual filesystem exposing kernel/process state | `/proc/<pid>/status` |
| **`/tmp`** | Temporary files, cleared on reboot | `/tmp` |
| **File Permission Bits** | `r` (read=4), `w` (write=2), `x` (execute=1) for **owner / group / other** | `-rwxr-xr--` |
| **Process States** | `R` running, `S` sleeping, `D` uninterruptible sleep, `Z` zombie, `T` stopped | via `ps`, `top` |
| **`systemd`** | Init system managing services, targets, and units | `/etc/systemd/system/*.service` |

### Core Commands & Syntax

```bash
# --- Navigation ---
pwd                          # Print working directory
ls -lah /var/log              # List with (l)ong format, (a)ll hidden files, (h)uman-readable sizes
cd /etc/nginx                 # Change directory
find / -name "*.conf" 2>/dev/null   # Recursively find files by name, suppress permission errors
tree -L 2 /opt                # Show directory tree, 2 levels deep

# --- Permissions ---
chmod 755 deploy.sh            # rwx for owner, r-x for group/other (755 = common for scripts)
chmod u+x script.sh            # Add execute permission for the (u)ser/owner only
chown appuser:appgroup /opt/app -R   # Change owner:group recursively
umask 022                      # Default permission mask for newly created files

# --- Process Management ---
ps aux | grep nginx            # List all processes; filter by name
top                             # Real-time process/resource monitor
htop                            # Enhanced interactive version of top
kill -15 <PID>                  # Graceful termination (SIGTERM)
kill -9 <PID>                   # Force kill (SIGKILL) — last resort
nice -n 10 ./heavy_job.sh        # Launch process with lower scheduling priority

# --- systemd Service Management ---
systemctl status nginx           # Check service status
systemctl start|stop|restart nginx
systemctl enable nginx           # Enable service to start on boot
journalctl -u nginx -f           # Follow (tail) logs for a specific systemd unit
```

### Real-World Practical Example

**Scenario:** Create a hardened systemd service for a custom application with a dedicated non-root user, restricted permissions, and automatic restart on failure.

```bash
# 1. Create a dedicated system user with no login shell (security best practice)
sudo useradd --system --no-create-home --shell /usr/sbin/nologin appsvc

# 2. Set up the application directory with least-privilege ownership
sudo mkdir -p /opt/myapp
sudo chown appsvc:appsvc /opt/myapp
sudo chmod 750 /opt/myapp   # Owner: rwx, Group: r-x, Other: none
```

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Production Application
After=network.target          # Ensure networking is up before starting

[Service]
Type=simple
User=appsvc                   # Run as unprivileged user, not root
Group=appsvc
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/server --config /opt/myapp/config.yml
Restart=on-failure             # Auto-restart only on crash, not clean stop
RestartSec=5s
LimitNOFILE=65536              # Raise open file descriptor limit for high-concurrency apps

# Security hardening directives
NoNewPrivileges=true           # Prevent privilege escalation via setuid binaries
ProtectSystem=strict           # Mount most of filesystem read-only for this process
ReadWritePaths=/opt/myapp/data # Explicitly allow writes only where needed

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload      # Reload systemd unit files
sudo systemctl enable --now myapp # Enable on boot AND start immediately
journalctl -u myapp -f            # Tail logs to confirm healthy startup
```

### Production Best Practices

> **Never run application processes as `root`.** Create dedicated service accounts (`useradd --system`) to limit blast radius if the app is compromised.

- Use `chmod 750`/`640` for app directories and config files containing secrets — never `777`.
- Prefer `systemctl`/`journalctl` over ad-hoc `nohup` + `&` for anything long-running — you get restart policies, log rotation, and dependency ordering for free.
- Use `kill -15` before `kill -9` to allow graceful shutdown (in-flight requests, DB connections closing cleanly).
- Regularly audit with `find / -perm -4000` to detect unexpected SUID binaries (privilege escalation vector).

---

## 1.2 Core Networking Basics

### Concept & Purpose

Every deployment — a Kubernetes Service, a load balancer, a CI runner pulling a Git repo — rides on TCP/IP fundamentals. Understanding subnetting lets you correctly size VPCs; understanding DNS lets you debug "it works on my machine" service-discovery failures; SSH key auth is the default secure access mechanism for virtually all Linux infrastructure.

### Architecture / Key Components

| Layer/Concept | Purpose | Example |
|---|---|---|
| **IP Address** | Unique identifier for a network interface | `10.0.1.15` |
| **Subnet Mask / CIDR** | Defines network vs. host portion of an address | `/24` = 256 addresses |
| **DNS** | Resolves hostnames to IPs | `api.example.com → 34.12.1.9` |
| **TCP** | Reliable, connection-oriented transport | HTTP, SSH, databases |
| **UDP** | Connectionless, low-latency transport | DNS queries, video streaming |
| **Well-Known Ports** | `22` SSH, `80` HTTP, `443` HTTPS, `53` DNS, `5432` PostgreSQL, `6379` Redis, `3306` MySQL | — |
| **SSH Key Pair** | Public key on server, private key on client — asymmetric auth | `id_ed25519` / `id_ed25519.pub` |

### Core Commands & Syntax

```bash
# --- Subnetting ---
# 10.0.0.0/24 → 256 addresses (10.0.0.0 - 10.0.0.255), 254 usable hosts
ipcalc 10.0.0.0/24              # Compute network range, broadcast, usable hosts

# --- DNS ---
nslookup api.example.com          # Basic DNS resolution query
dig api.example.com +short        # Concise DNS lookup, preferred for scripting
dig -x 34.12.1.9                  # Reverse DNS lookup (IP -> hostname)
cat /etc/resolv.conf               # View configured DNS resolvers

# --- Connectivity & Ports ---
ping -c 4 8.8.8.8                  # Test reachability (4 packets)
traceroute example.com              # Trace the network path/hops to a host
curl -v https://api.example.com     # Verbose HTTP request, shows TLS handshake + headers
ss -tulpn                           # Show all listening TCP/UDP ports with owning process (modern netstat)
nc -zv example.com 443               # Test if a specific port is open (netcat)
telnet example.com 80                # Legacy manual port-connect test

# --- SSH Key Authentication ---
ssh-keygen -t ed25519 -C "you@example.com"     # Generate a modern, fast, secure key pair
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host  # Install your public key on a remote server
ssh -i ~/.ssh/id_ed25519 user@host               # Connect using a specific private key
```

### Real-World Practical Example

**Scenario:** Set up passwordless, key-based SSH access to a new production server and lock down password authentication entirely.

```bash
# On your LOCAL machine: generate a dedicated key for this environment
ssh-keygen -t ed25519 -f ~/.ssh/prod_server_key -C "deploy@prod-web-01"
# Creates: ~/.ssh/prod_server_key (private, keep secret) and prod_server_key.pub (public)

# Copy the public key to the remote server's authorized_keys
ssh-copy-id -i ~/.ssh/prod_server_key.pub deploy@203.0.113.10
```

```bash
# ON THE SERVER: /etc/ssh/sshd_config — harden SSH daemon configuration
```

```
# /etc/ssh/sshd_config
PermitRootLogin no              # Disable direct root login over SSH
PasswordAuthentication no       # Force key-based auth only — mitigates brute-force attacks
PubkeyAuthentication yes
AllowUsers deploy                # Whitelist explicit users allowed to SSH in
Port 2222                        # Optional: move off default port 22 to reduce noise from bots
MaxAuthTries 3                   # Limit auth attempts per connection
```

```bash
# Validate config syntax BEFORE restarting (avoids locking yourself out)
sudo sshd -t
sudo systemctl restart sshd

# From local machine, connect using the new key and port
ssh -i ~/.ssh/prod_server_key -p 2222 deploy@203.0.113.10
```

### Production Best Practices

> **Always test `sshd -t` and keep an existing session open** while changing SSH config — a syntax error combined with a restart can permanently lock you out of a remote box.

- Disable `PasswordAuthentication` and `PermitRootLogin` on every production host — key-based auth is non-negotiable.
- Use `/24` or smaller subnets for application tiers in a VPC to limit blast radius of misconfigured routing/security groups.
- Prefer `dig +short` over `nslookup` in scripts — it's more script-friendly and consistent across distros.
- Rotate SSH keys periodically and revoke access immediately when a team member offboards (remove from `authorized_keys` / IAM).

---

## 1.3 Bash Scripting: Variables, Loops, Functions, Exit Codes

### Concept & Purpose

Bash is the glue language of DevOps — health checks, backup rotation, deployment wrappers, and cron jobs are almost always Bash. Understanding exit codes is critical because CI/CD pipelines and orchestration tools (Kubernetes liveness probes, systemd) key their pass/fail logic entirely off a script's exit status.

### Architecture / Key Components

| Concept | Syntax | Notes |
|---|---|---|
| **Variable** | `NAME="value"` | No spaces around `=` |
| **Positional Args** | `$1`, `$2`, `$@`, `$#` | `$@` = all args, `$#` = arg count |
| **Exit Code** | `$?` | `0` = success, non-zero = failure |
| **Conditional** | `if [[ cond ]]; then ... fi` | `[[ ]]` preferred over `[ ]` (safer parsing) |
| **Loop** | `for`, `while`, `until` | — |
| **Function** | `function_name() { ... }` | Returns via `return` (exit code) or stdout |
| **Strict Mode** | `set -euo pipefail` | Fail fast on errors, unset vars, pipe failures |

### Core Commands & Syntax

```bash
#!/usr/bin/env bash
set -euo pipefail   # e: exit on error | u: error on unset var | pipefail: catch errors in pipes

# --- Variables ---
NAME="production"
readonly MAX_RETRIES=3          # Constants should be marked readonly
echo "Environment: ${NAME}"     # Always brace-quote variables in strings

# --- Conditionals ---
if [[ -f "/etc/myapp.conf" ]]; then
  echo "Config exists"
elif [[ -d "/etc/myapp" ]]; then
  echo "Config directory exists, but no file"
else
  echo "No config found" >&2   # Redirect errors to stderr
  exit 1
fi

# --- Loops ---
for i in {1..5}; do echo "Attempt $i"; done
while read -r line; do echo "Line: $line"; done < input.txt

# --- Functions with exit codes ---
check_disk_space() {
  local threshold=90
  local usage
  usage=$(df / | awk 'NR==2 {print $5}' | tr -d '%')
  if (( usage > threshold )); then
    return 1     # Non-zero = failure signal to caller
  fi
  return 0
}

# --- Exit code checking ---
if check_disk_space; then
  echo "Disk OK"
else
  echo "Disk usage critical" >&2
  exit 2
fi
```

### Real-World Practical Example

**Scenario:** A production-grade automated backup script with retries, logging, error handling, and Slack notification on failure.

```bash
#!/usr/bin/env bash
###############################################################################
# backup_db.sh — Nightly PostgreSQL backup with retry logic and alerting
###############################################################################
set -euo pipefail
IFS=$'\n\t'   # Safer word-splitting for loops over filenames

# --- Configuration ---
readonly DB_NAME="app_production"
readonly BACKUP_DIR="/var/backups/postgres"
readonly TIMESTAMP=$(date +%Y%m%d_%H%M%S)
readonly BACKUP_FILE="${BACKUP_DIR}/${DB_NAME}_${TIMESTAMP}.sql.gz"
readonly MAX_RETRIES=3
readonly SLACK_WEBHOOK_URL="${SLACK_WEBHOOK_URL:?Environment variable SLACK_WEBHOOK_URL must be set}"
readonly RETENTION_DAYS=14

log() {
  # Structured logging with timestamp prefix, sent to both stdout and a log file
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "/var/log/backup_db.log"
}

notify_slack() {
  local message="$1"
  curl -sf -X POST -H 'Content-type: application/json' \
    --data "{\"text\":\"${message}\"}" \
    "${SLACK_WEBHOOK_URL}" >/dev/null || log "WARNING: Slack notification failed"
}

perform_backup() {
  local attempt=1
  mkdir -p "${BACKUP_DIR}"

  while (( attempt <= MAX_RETRIES )); do
    log "Backup attempt ${attempt}/${MAX_RETRIES}..."
    if pg_dump "${DB_NAME}" | gzip > "${BACKUP_FILE}"; then
      log "Backup succeeded: ${BACKUP_FILE}"
      return 0
    fi
    log "Attempt ${attempt} failed. Retrying in 10s..."
    ((attempt++))
    sleep 10
  done
  return 1   # All retries exhausted
}

cleanup_old_backups() {
  # Delete backups older than retention window to control disk usage
  find "${BACKUP_DIR}" -name "*.sql.gz" -mtime +"${RETENTION_DAYS}" -delete
  log "Old backups (>${RETENTION_DAYS} days) cleaned up."
}

main() {
  if perform_backup; then
    cleanup_old_backups
    notify_slack "✅ DB backup succeeded: ${BACKUP_FILE}"
    exit 0
  else
    notify_slack "❌ DB backup FAILED after ${MAX_RETRIES} attempts on $(hostname)"
    exit 1
  fi
}

main "$@"
```

### Production Best Practices

> **Always start production scripts with `set -euo pipefail`.** Without it, a failed command mid-script can silently continue, corrupting state or masking a real failure.

- Quote every variable expansion (`"${VAR}"`) to prevent word-splitting and globbing bugs.
- Use `local` for variables inside functions to avoid polluting global scope.
- Make exit codes meaningful and distinct (`1` = generic, `2` = config error, `3` = network error) so calling systems (CI, cron, systemd) can react appropriately.
- Log to both stdout (captured by `journalctl`/CI logs) and a persistent file for post-mortem debugging.
- Never hardcode secrets (Slack webhooks, DB passwords) — inject via environment variables and fail loudly if missing (`${VAR:?error message}`).

---

## 1.4 Python for DevOps: APIs & System Automation

### Concept & Purpose

Bash is great for orchestration and file/text manipulation, but it degrades quickly for complex logic, JSON handling, or interacting with REST APIs (cloud providers, monitoring systems, ticketing tools). Python's `requests` library, combined with strong typing and error handling, is the standard for DevOps automation scripts that go beyond simple shell glue.

### Architecture / Key Components

| Component | Purpose |
|---|---|
| **`requests`** | HTTP client library — GET/POST/PUT/DELETE against REST APIs |
| **`subprocess`** | Run shell commands from Python and capture output |
| **`os` / `pathlib`** | Filesystem interaction, environment variables |
| **`argparse`** | Build CLI tools with proper flag/argument parsing |
| **`logging`** | Structured, leveled logging (vs. bare `print`) |
| **Virtual Environment (`venv`)** | Isolated dependency sandbox per project |

### Core Commands & Syntax

```bash
python3 -m venv .venv                  # Create isolated virtual environment
source .venv/bin/activate               # Activate it (Linux/macOS)
pip install requests pyyaml boto3        # Install dependencies
pip freeze > requirements.txt            # Pin exact versions for reproducibility
```

```python
import requests
from requests.adapters import HTTPAdapter, Retry

# Session with automatic retries on transient failures — critical for flaky networks
session = requests.Session()
retries = Retry(total=3, backoff_factor=1, status_forcelist=[500, 502, 503, 504])
session.mount("https://", HTTPAdapter(max_retries=retries))

response = session.get("https://api.example.com/health", timeout=5)
response.raise_for_status()   # Raises HTTPError on 4xx/5xx instead of failing silently
data = response.json()
```

### Real-World Practical Example

**Scenario:** A production monitoring script that polls a service's health endpoint, checks a threshold, and creates an incident in a ticketing system (e.g., a generic REST API) if the service is degraded — with proper logging, retries, and CLI arguments.

```python
#!/usr/bin/env python3
"""
health_monitor.py — Polls a service health endpoint and files an incident
via REST API if response time or status indicates degradation.
"""
import argparse
import logging
import os
import sys
import time
from dataclasses import dataclass

import requests
from requests.adapters import HTTPAdapter, Retry

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
)
logger = logging.getLogger(__name__)


@dataclass
class HealthCheckResult:
    is_healthy: bool
    response_time_ms: float
    status_code: int


def build_session() -> requests.Session:
    """Session with retry/backoff for transient network errors."""
    session = requests.Session()
    retries = Retry(
        total=3,
        backoff_factor=2,               # Wait 2s, 4s, 8s between retries
        status_forcelist=[500, 502, 503, 504],
        allowed_methods=["GET", "POST"],
    )
    session.mount("https://", HTTPAdapter(max_retries=retries))
    return session


def check_health(session: requests.Session, url: str, timeout: int) -> HealthCheckResult:
    start = time.monotonic()
    try:
        resp = session.get(url, timeout=timeout)
        elapsed_ms = (time.monotonic() - start) * 1000
        return HealthCheckResult(
            is_healthy=resp.ok,
            response_time_ms=elapsed_ms,
            status_code=resp.status_code,
        )
    except requests.exceptions.RequestException as exc:
        logger.error("Health check request failed: %s", exc)
        return HealthCheckResult(is_healthy=False, response_time_ms=-1, status_code=0)


def file_incident(session: requests.Session, api_url: str, api_token: str, message: str) -> None:
    """Create an incident ticket via REST API. Fails loudly rather than swallowing errors."""
    headers = {"Authorization": f"Bearer {api_token}", "Content-Type": "application/json"}
    payload = {"title": "Service Health Degraded", "severity": "high", "description": message}

    resp = session.post(api_url, json=payload, headers=headers, timeout=10)
    resp.raise_for_status()   # Surface API errors instead of failing silently
    logger.info("Incident filed successfully: %s", resp.json().get("id"))


def main() -> int:
    parser = argparse.ArgumentParser(description="Monitor service health and file incidents.")
    parser.add_argument("--url", required=True, help="Health check endpoint URL")
    parser.add_argument("--threshold-ms", type=int, default=1000, help="Max acceptable latency (ms)")
    parser.add_argument("--timeout", type=int, default=5, help="Request timeout in seconds")
    args = parser.parse_args()

    # Fail fast if required secrets are missing — never hardcode tokens in source
    api_token = os.environ.get("INCIDENT_API_TOKEN")
    if not api_token:
        logger.error("INCIDENT_API_TOKEN environment variable is required.")
        return 2

    session = build_session()
    result = check_health(session, args.url, args.timeout)

    if not result.is_healthy or result.response_time_ms > args.threshold_ms:
        message = (
            f"Health check failed for {args.url} — "
            f"status={result.status_code}, latency={result.response_time_ms:.0f}ms"
        )
        logger.warning(message)
        file_incident(
            session,
            api_url="https://incidents.example.com/api/v1/tickets",
            api_token=api_token,
            message=message,
        )
        return 1

    logger.info("Service healthy — latency=%.0fms", result.response_time_ms)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

```bash
# Usage:
export INCIDENT_API_TOKEN="ghp_xxx"
python3 health_monitor.py --url https://api.example.com/health --threshold-ms 800
```

### Production Best Practices

> **Never use bare `print()` in production automation.** Use the `logging` module so verbosity, timestamps, and output destinations (file/stdout/syslog) are configurable without code changes.

- Always set `timeout` on `requests` calls — an unbounded request can hang a script/pipeline indefinitely.
- Use `raise_for_status()` and explicit exception handling rather than assuming success.
- Pin dependency versions (`requirements.txt` / `poetry.lock`) — an unpinned `pip install` can silently break automation when an upstream library ships a breaking change.
- Never hardcode API tokens/secrets in source — read from environment variables or a secrets manager (Vault, AWS Secrets Manager).

---

# Module 2: Version Control & Git Workflows

## 2.1 Git Internal Architecture

### Concept & Purpose

Git is the backbone of every modern software delivery pipeline. Understanding its internal model — not just the commands — is what separates engineers who panic during a merge conflict from those who calmly resolve it. Git tracks content as a directed acyclic graph (DAG) of snapshots, not diffs, which is why operations like branching are near-instant and cheap.

### Architecture / Key Components

| Area | Description |
|---|---|
| **Working Tree** | The actual files on disk you're editing |
| **Staging Area (Index)** | A snapshot-in-progress; `git add` moves changes here |
| **Local Repository (`.git`)** | Full history stored locally as compressed objects |
| **Remote Repository** | Shared copy hosted on GitHub/GitLab/Bitbucket |
| **Blob** | Git object storing raw file content |
| **Tree** | Git object representing a directory (maps names to blobs/trees) |
| **Commit** | Snapshot pointer: references a tree + parent commit(s) + metadata |
| **HEAD** | Pointer to the current branch/commit you're on |

```
Working Tree  --git add-->  Staging Area  --git commit-->  Local Repo  --git push-->  Remote Repo
```

### Core Commands & Syntax

```bash
git init                          # Initialize a new local repository
git status                         # Show state of working tree vs. staging vs. HEAD
git add file.txt                   # Stage a specific file
git add -p                         # Interactively stage specific hunks (patch mode)
git commit -m "feat: add health check endpoint"   # Commit staged changes
git log --oneline --graph --all    # Visualize commit DAG across all branches
git diff                           # Working tree vs. staging area
git diff --staged                  # Staging area vs. last commit
git show <commit-sha>               # Inspect a specific commit's full diff
git cat-file -p <sha>                # Inspect raw git object (blob/tree/commit) — low-level debugging
```

### Real-World Practical Example

**Scenario:** Inspect Git's internal object model directly to understand what a commit actually is.

```bash
mkdir git-internals-demo && cd git-internals-demo
git init

echo "hello devops" > file.txt
git add file.txt
git commit -m "initial commit"

# Find the commit's SHA and inspect its internal structure
COMMIT_SHA=$(git rev-parse HEAD)
git cat-file -p "$COMMIT_SHA"
# Output shows: tree <sha>, author, committer, message

TREE_SHA=$(git cat-file -p "$COMMIT_SHA" | grep tree | awk '{print $2}')
git cat-file -p "$TREE_SHA"
# Output shows: 100644 blob <sha>  file.txt  <- maps filename to blob content

BLOB_SHA=$(git cat-file -p "$TREE_SHA" | awk '{print $3}')
git cat-file -p "$BLOB_SHA"
# Output: hello devops  <- the actual raw file content
```

> This demonstrates Git stores **full snapshots** (via trees + blobs), not diffs. Diffs are computed on-the-fly for display purposes only — this is why checking out any commit is O(1), not O(n) history replay.

### Production Best Practices

- Commit early and often locally — staging is cheap and local commits cost nothing until pushed.
- Use `git add -p` to avoid accidentally committing debug code or unrelated changes bundled together.
- Never commit directly to `.git/` internals manually — always go through porcelain commands (`add`, `commit`) unless debugging.
- Use `.gitignore` proactively for build artifacts, `node_modules/`, `.env` files — prevents bloated repos and leaked secrets.

---

## 2.2 Advanced Branching, Rebasing, Stashing & Conflict Resolution

### Concept & Purpose

In a team of any size, branch management determines whether history is a clean, readable log or an unreadable mess. `rebase` vs `merge` is one of the most consequential daily decisions a DevOps/dev team makes, directly affecting bisectability, code review clarity, and rollback safety.

### Architecture / Key Components

| Operation | What It Does | When to Use |
|---|---|---|
| **`merge`** | Creates a new "merge commit" joining two histories | Preserving exact history, shared/public branches |
| **`rebase`** | Replays your commits on top of another branch, rewriting history | Cleaning up local/feature branch history before merging |
| **`rebase -i`** | Interactive rebase — squash, reword, reorder, drop commits | Cleaning up messy WIP commits before PR |
| **`stash`** | Temporarily shelves uncommitted changes | Switching branches mid-work without committing |
| **Merge Conflict** | Occurs when the same lines are changed differently on both branches | Resolved manually via conflict markers |

### Core Commands & Syntax

```bash
# --- Branching ---
git branch -a                          # List all branches (local + remote)
git checkout -b feature/payment-retry   # Create and switch to a new branch
git switch feature/payment-retry         # Modern equivalent of checkout for switching

# --- Merging ---
git checkout main
git merge --no-ff feature/payment-retry  # Force a merge commit even if fast-forward is possible

# --- Rebasing ---
git checkout feature/payment-retry
git rebase main                         # Replay feature commits on top of latest main
git rebase -i HEAD~5                     # Interactively edit last 5 commits (squash/reword/drop)
git rebase --continue                    # After resolving conflicts mid-rebase
git rebase --abort                       # Bail out and restore pre-rebase state

# --- Stashing ---
git stash push -m "WIP: refactor auth"    # Shelve changes with a descriptive label
git stash list                            # View all stashed changes
git stash pop                             # Reapply most recent stash and remove it from stash list
git stash apply stash@{2}                  # Reapply a specific stash without removing it

# --- Conflict Resolution ---
git status                                # Shows files with conflict markers
git diff                                  # View conflict markers: <<<<<<<, =======, >>>>>>>
git add resolved_file.txt                  # Mark conflict as resolved
git commit                                 # Finalize merge (or `git rebase --continue`)
```

### Real-World Practical Example

**Scenario:** Clean up a messy feature branch with `rebase -i` before opening a PR, then resolve a real conflict against `main`.

```bash
# Step 1: Squash 4 messy WIP commits into one clean commit before review
git checkout feature/rate-limiter
git rebase -i HEAD~4
```

```
# Interactive rebase editor opens:
pick a1b2c3d Add rate limiter skeleton
squash e4f5g6h WIP fix typo
squash h7i8j9k WIP add tests
squash k0l1m2n WIP address self-review comments

# After saving, Git prompts for a combined commit message:
# feat: add token-bucket rate limiter with unit tests
```

```bash
# Step 2: Rebase onto latest main to get a linear, conflict-free history
git fetch origin
git rebase origin/main
```

```bash
# Step 3: A conflict occurs in src/limiter.py — Git pauses the rebase
git status
#   both modified:   src/limiter.py

cat src/limiter.py
```

```python
<<<<<<< HEAD (main's incoming change)
DEFAULT_RATE_LIMIT = 100
=======
DEFAULT_RATE_LIMIT = 50   # your feature branch's change
>>>>>>> a1b2c3d (feat: add token-bucket rate limiter)
```

```bash
# Manually edit to keep the correct value, remove conflict markers, then:
git add src/limiter.py
git rebase --continue

# Push the cleaned-up, linear branch (force required since history was rewritten)
git push --force-with-lease origin feature/rate-limiter
```

### Production Best Practices

> **Never `git push --force` on a shared branch.** Always use `--force-with-lease`, which fails safely if someone else pushed commits you haven't seen — preventing you from silently destroying a teammate's work.

- Rebase **local/feature branches only** — never rebase `main` or any branch others have already pulled.
- Use `merge --no-ff` when merging feature branches into `main` in a GitFlow-style workflow to preserve a visible feature boundary in history.
- Resolve conflicts by understanding *intent* on both sides, not just picking one version — often the correct resolution combines both changes.
- Run the full test suite after any conflict resolution — a syntactically valid merge can still be semantically wrong.

---

## 2.3 Professional Git Workflows

### Concept & Purpose

The workflow a team adopts determines release cadence, blast radius of bugs, and CI/CD complexity. Trunk-Based Development (TBD) is the modern standard for high-velocity teams practicing continuous deployment; GitFlow suits teams with scheduled, versioned releases (e.g., enterprise software, mobile apps with app-store review cycles).

### Architecture / Key Components

| Workflow | Branch Structure | Release Cadence | Best For |
|---|---|---|---|
| **Trunk-Based Development** | Single `main` branch, short-lived feature branches (<1 day), feature flags | Continuous | SaaS, microservices, high-velocity teams |
| **GitFlow** | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` | Scheduled/versioned | Enterprise software, mobile apps, versioned libraries |
| **GitHub Flow** | `main` + short-lived feature branches, PR-based | Continuous | Small-to-mid teams, web apps |

```
Trunk-Based Development:
main ──●──●──●──●──●──●──●──●──►
        \  /  \  /  \  /
       feat1 feat2 feat3   (merged within hours, behind feature flags)

GitFlow:
main    ──────●───────────────●────►  (production releases only)
                \             /
release ────────●───●───────●        (release stabilization)
                  \ /
develop ──●──●──●──●──●──●──●──►      (integration branch)
            \  /      \  /
          feature/x  feature/y
```

### Core Commands & Syntax

```bash
# --- Trunk-Based Development ---
git checkout -b feat/short-lived main    # Branch lives < 1 day
# ... small commit, open PR, get reviewed fast, merge same day ...
git checkout main && git pull
git branch -d feat/short-lived            # Delete immediately after merge

# --- GitFlow (using git-flow extension) ---
git flow init                              # Sets up develop/main + prefixes
git flow feature start payment-retry        # Creates feature/payment-retry off develop
git flow feature finish payment-retry        # Merges back into develop, deletes branch
git flow release start 1.4.0                 # Creates release/1.4.0 from develop
git flow release finish 1.4.0                 # Merges into main AND develop, tags v1.4.0
git flow hotfix start 1.4.1                   # Branches from main for urgent prod fix
```

### Real-World Practical Example

**Scenario:** A SaaS team adopts Trunk-Based Development with feature flags to ship a risky new feature safely without a long-lived branch.

```bash
# 1. Branch is short-lived — created and merged same day
git checkout main && git pull origin main
git checkout -b feat/new-checkout-flow

# 2. Code is merged behind a feature flag, so main is ALWAYS deployable
```

```python
# feature_flags.py
from feature_flags import is_enabled

def checkout_view(request):
    if is_enabled("new_checkout_flow", user=request.user):
        return render_new_checkout(request)   # New, in-progress code path
    return render_legacy_checkout(request)     # Safe, stable default — unaffected by the merge
```

```bash
# 3. PR is opened, reviewed, and merged into main within hours — not weeks
git push origin feat/new-checkout-flow
gh pr create --base main --title "feat: new checkout flow (behind flag)" --fill

# 4. After merge, main is deployed continuously via CI/CD — flag stays OFF in prod
# 5. Flag is gradually rolled out (1% -> 10% -> 100%) via the flag service's dashboard,
#    with no additional code deploys required — decoupling deploy from release.
```

### Production Best Practices

> **Long-lived feature branches are the #1 cause of painful merge conflicts.** The longer a branch diverges from `main`, the more expensive reconciliation becomes — this is the core argument for Trunk-Based Development.

- If using GitFlow, keep `release/*` branches short — they should only contain bug fixes, never new features.
- Protect `main` (and `develop` in GitFlow) with branch protection rules: require PR review + passing CI status checks before merge.
- Pair Trunk-Based Development with feature flags — this is what makes "always deployable trunk" actually safe for incomplete features.
- Squash-merge PRs into `main` to keep the trunk's history one commit per logical change, improving `git bisect` usability.

---

# Module 3: Containerization with Docker

## 3.1 Microservices vs. Monoliths & Container Isolation

### Concept & Purpose

Containers solve the "works on my machine" problem by packaging an application with its exact runtime dependencies into an isolated, portable unit. This is the foundational shift that enabled microservices architectures to scale operationally — each service ships and scales independently, isolated at the process/namespace level rather than requiring separate physical/virtual machines.

### Architecture / Key Components

| Concept | Monolith | Microservices |
|---|---|---|
| **Deployment Unit** | Single large application | Many small, independently deployable services |
| **Scaling** | Scale entire app (inefficient) | Scale individual services based on load |
| **Tech Stack** | Usually one language/framework | Polyglot — each service picks its own stack |
| **Failure Isolation** | One bug can crash entire app | Failure contained to one service (with proper design) |
| **Operational Complexity** | Low (one thing to deploy) | High (needs orchestration, service discovery, observability) |

| Container Isolation Mechanism | Purpose |
|---|---|
| **Namespaces** (PID, NET, MNT, UTS, IPC, USER) | Isolate what a process can *see* (its own PIDs, network stack, filesystem mounts) |
| **cgroups (control groups)** | Limit what a process can *use* (CPU, memory, I/O) |
| **Union Filesystem (OverlayFS)** | Layered, copy-on-write filesystem enabling fast image builds/shares |
| **Container Runtime** (containerd, runc) | Executes the OCI-spec container using the above primitives |

### Core Commands & Syntax

```bash
docker --version                    # Verify Docker installation
docker info                          # Runtime configuration and resource details
docker run hello-world               # Verify container execution works end-to-end
docker ps                            # List running containers
docker ps -a                         # List all containers (including stopped)
docker images                        # List local images
docker inspect <container>           # Full JSON metadata: mounts, network, env, resource limits
docker stats                         # Live CPU/memory/network usage per container
```

### Real-World Practical Example

**Scenario:** Demonstrate namespace/cgroup isolation directly — run a container with strict resource limits and observe isolation.

```bash
# Run an Nginx container with strict CPU and memory limits (cgroup enforcement)
docker run -d --name isolated-web \
  --cpus="0.5" \
  --memory="256m" \
  --memory-swap="256m" \
  --pids-limit=100 \
  -p 8080:80 \
  nginx:1.27-alpine

# Confirm the limits are actually enforced at the kernel level
docker inspect isolated-web --format '{{.HostConfig.Memory}} bytes, {{.HostConfig.NanoCpus}} nanoCPUs'

# Observe live resource usage — container cannot exceed the cgroup ceiling
docker stats isolated-web --no-stream

# Demonstrate PID namespace isolation: container only sees its own processes
docker exec isolated-web ps aux
# Output shows PID 1 = nginx master process — NOT the host's actual PID 1 (systemd/init)
```

### Production Best Practices

> **Containers are not VMs.** They share the host kernel — a kernel-level exploit can potentially escape container isolation. Never rely on containers alone as a hard security boundary for untrusted, multi-tenant workloads without additional sandboxing (gVisor, Kata Containers).

- Always set explicit `--memory` and `--cpus` limits in production — an unbounded container can starve co-located workloads (noisy neighbor problem).
- Design microservices around business capabilities (bounded contexts), not technical layers — avoids chatty, tightly-coupled "distributed monoliths."
- Don't default to microservices for small teams/simple domains — the operational overhead (service mesh, distributed tracing, orchestration) isn't justified until scale/team-size demands it.

---

## 3.2 Writing Optimized Multi-Stage Dockerfiles

### Concept & Purpose

The `Dockerfile` is the single most impactful artifact for build speed, image size, and attack surface in a container pipeline. Multi-stage builds separate the *build environment* (compilers, dev dependencies) from the *runtime environment* (only what's needed to run the app), cutting image size dramatically and eliminating build tools from the production attack surface.

### Architecture / Key Components

| Concept | Purpose |
|---|---|
| **Layer Caching** | Each instruction creates a cached layer; unchanged layers are reused on rebuild |
| **Multi-Stage Build** | Multiple `FROM` blocks in one Dockerfile; only the final stage ships |
| **`.dockerignore`** | Excludes files from build context (speeds up builds, prevents secret leakage) |
| **Distroless / Alpine base images** | Minimal images with drastically reduced attack surface & size |
| **Non-root `USER`** | Runs the container process as unprivileged user |
| **Image Scanning** | Static analysis for known CVEs in image layers (e.g., Trivy — see Module 7.4) |

### Core Commands & Syntax

```bash
docker build -t myapp:1.0 .                     # Build image from Dockerfile in current dir
docker build --no-cache -t myapp:1.0 .            # Force rebuild ignoring layer cache
docker build --target builder -t myapp:build .     # Build only up to a specific named stage
docker history myapp:1.0                            # Inspect layer sizes to find bloat
docker image prune -a                                # Remove all unused images (reclaim disk)
```

### Real-World Practical Example

**Scenario:** A production-grade multi-stage `Dockerfile` for a Node.js API — minimizing final image size, maximizing layer cache hits, and running as a non-root user.

```dockerfile
# syntax=docker/dockerfile:1
###############################################################################
# Stage 1: "deps" — install dependencies in isolation for maximum cache reuse
###############################################################################
FROM node:20-alpine AS deps
WORKDIR /app

# Copy ONLY lockfiles first — this layer is cached unless dependencies change,
# avoiding a full reinstall every time application code changes
COPY package.json package-lock.json ./
RUN npm ci --omit=dev --ignore-scripts   # Reproducible install; skip devDeps and postinstall scripts

###############################################################################
# Stage 2: "builder" — compile TypeScript, run build steps
###############################################################################
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts               # Full install including devDependencies for building
COPY . .
RUN npm run build                          # Produces /app/dist

###############################################################################
# Stage 3: "runtime" — minimal final image, only what's needed to RUN the app
###############################################################################
FROM node:20-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production

# Create a dedicated non-root user — never run as root in production
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Copy only production node_modules and compiled output — no source, no build tools
COPY --from=deps /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
COPY package.json ./

USER appuser                                # Drop root privileges for the running process

EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s \
  CMD wget -qO- http://localhost:3000/healthz || exit 1

CMD ["node", "dist/server.js"]
```

```
# .dockerignore — critical for build speed AND preventing secret leakage into the image
node_modules
npm-debug.log
.git
.env
.env.*
*.md
Dockerfile
.dockerignore
coverage
```

```bash
# Build and verify final image size
docker build -t myapp:1.0 .
docker images myapp:1.0
# Result: ~180MB (multi-stage + alpine) vs. ~1.2GB for a naive single-stage build

# Scan for vulnerabilities before pushing to registry (see Module 7.4 for full detail)
trivy image myapp:1.0
```

### Production Best Practices

> **Order Dockerfile instructions from least-to-most frequently changing.** Dependency installation should happen before copying application source code — otherwise every code change invalidates the (expensive) dependency-install layer cache.

- Always pin base image versions (`node:20-alpine`, not `node:latest`) — `latest` breaks reproducibility and can silently introduce breaking changes.
- Use `npm ci` (not `npm install`) in CI/Docker builds — it installs exactly what's in the lockfile, guaranteeing reproducibility.
- Combine `RUN` commands with `&&` where logical to reduce layer count, but don't sacrifice cache granularity for it.
- Always define a `HEALTHCHECK` — orchestrators (Docker Swarm, Compose, k8s readiness probes) rely on it to know when a container is truly ready.
- Run `trivy image` or `docker scout cves` in CI before every push to a registry — never ship unscanned images to production.

---

## 3.3 Multi-Container Applications with Docker Compose

### Concept & Purpose

Real applications are rarely a single container — an API needs a database, a cache, and often a reverse proxy. Docker Compose declaratively defines this entire multi-container topology (networks, volumes, env vars, dependencies) in one YAML file, making local development environments reproducible and disposable.

### Architecture / Key Components

| Component | Purpose |
|---|---|
| **`services`** | Each container definition (image/build, ports, env, volumes) |
| **`networks`** | Isolated virtual networks; services on the same network resolve each other by service name (built-in DNS) |
| **`volumes`** | Persistent or shared storage surviving container restarts |
| **`depends_on`** | Controls startup order (not readiness — use healthchecks for that) |
| **`.env` file** | Externalizes environment-specific config/secrets from the compose file |

### Core Commands & Syntax

```bash
docker compose up -d                  # Start all services in detached mode
docker compose ps                      # List running services and their status
docker compose logs -f api              # Follow logs for a specific service
docker compose exec api sh               # Open a shell inside a running service
docker compose down                       # Stop and remove containers, networks
docker compose down -v                     # Also remove named volumes (destroys data!)
docker compose build --no-cache            # Rebuild images from scratch
docker compose config                       # Validate and print the fully resolved config
```

### Real-World Practical Example

**Scenario:** A full local dev stack — API, PostgreSQL, Redis cache, and Nginx reverse proxy — with health-check-gated startup order and isolated networks.

```yaml
# docker-compose.yml
version: "3.9"

services:
  api:
    build:
      context: .
      target: runtime            # Uses the "runtime" stage from the multi-stage Dockerfile above
    image: myapp-api:local
    restart: unless-stopped
    environment:
      NODE_ENV: production
      DATABASE_URL: postgresql://appuser:${DB_PASSWORD}@db:5432/app_db
      REDIS_URL: redis://cache:6379
    env_file:
      - .env                      # Externalized secrets — never committed to git
    depends_on:
      db:
        condition: service_healthy   # Wait for DB healthcheck, not just container start
      cache:
        condition: service_healthy
    networks:
      - backend
    expose:
      - "3000"                    # Only exposed to other containers, not the host directly

  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: app_db
    volumes:
      - pgdata:/var/lib/postgresql/data   # Named volume persists data across container recreation
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d app_db"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - backend

  cache:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --appendonly yes   # Enable persistence
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    networks:
      - backend

  proxy:
    image: nginx:1.27-alpine
    restart: unless-stopped
    ports:
      - "80:80"                    # Only the proxy is exposed to the host machine
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro   # Read-only mount — proxy can't modify its own config
    depends_on:
      - api
    networks:
      - backend
      - frontend

networks:
  backend:                          # Internal network — db/cache unreachable from outside
    driver: bridge
  frontend:
    driver: bridge

volumes:
  pgdata:
  redis_data:
```

```bash
# .env (never committed — add to .gitignore)
DB_PASSWORD=supersecretpassword123
```

```bash
# Bring the full stack up, verify health, and tail logs
docker compose up -d
docker compose ps                    # Confirm all services show "healthy"
docker compose logs -f api
```

### Production Best Practices

> **`depends_on` alone does NOT wait for a service to be *ready*** — only for its container process to start. Always pair it with `condition: service_healthy` and a real `healthcheck`, otherwise your API can crash-loop trying to connect to a database that hasn't finished initializing.

- Never expose database/cache ports (`5432`, `6379`) to the host in a production-like Compose file — only the reverse proxy/API should have host-mapped ports.
- Keep secrets in `.env` files excluded via `.gitignore`, and use `env_file` rather than hardcoding values in `docker-compose.yml`.
- Use named volumes (not bind mounts) for stateful services in anything beyond local dev — they're portable and Docker-managed.
- Docker Compose is for **local development and simple single-host deployments** — for production-grade orchestration, scaling, and self-healing, graduate to Kubernetes (Module 6).

---

# Module 4: CI/CD Pipeline Automation

## 4.1 CI/CD Principles & Strategy

### Concept & Purpose

CI/CD is the automation backbone that turns "code merged" into "code running safely in production" with minimal manual intervention. Continuous Integration (CI) catches integration bugs early by building/testing every commit; Continuous Delivery ensures every build is *deployable*; Continuous Deployment goes further and *automatically* deploys every passing build to production.

### Architecture / Key Components

| Term | Definition | Human Gate? |
|---|---|---|
| **Continuous Integration (CI)** | Every commit is automatically built and tested | N/A (always automatic) |
| **Continuous Delivery (CD)** | Every passing build is automatically packaged and made ready to deploy | Yes — manual approval to release to prod |
| **Continuous Deployment (CD)** | Every passing build is automatically deployed to production | No — fully automated |

| Pipeline Stage | Purpose |
|---|---|
| **Lint / Static Analysis** | Catch style issues & code smells before tests even run |
| **Unit Test** | Fast, isolated tests of individual functions/modules |
| **Build** | Compile/package the application (e.g., Docker image) |
| **Integration Test** | Test interaction between components (DB, API contracts) |
| **Security Scan** | SAST/dependency/image scanning (Module 7.4) |
| **Deploy (Staging → Prod)** | Progressive rollout, often with manual gate before prod |

### Core Commands & Syntax

```bash
# These are conceptual — actual syntax depends on the CI platform (Module 4.2)
# But the universal pipeline shape is:
lint → unit_test → build → security_scan → integration_test → deploy_staging → [approval] → deploy_prod
```

### Real-World Practical Example

**Scenario:** A pipeline strategy diagram and decision framework for choosing CI/CD maturity level based on team readiness.

```
┌─────────────┐     ┌──────────────┐     ┌────────────────┐
│ Continuous  │ --> │  Continuous  │ --> │  Continuous     │
│ Integration │     │  Delivery    │     │  Deployment     │
└─────────────┘     └──────────────┘     └────────────────┘
Every commit         Every build is        Every build that
built & tested       deployable, but       passes ALL gates
automatically        a HUMAN clicks        is deployed to
                      "deploy to prod"      prod with NO
                                            human involved
```

**Decision guide:**
- **Start with CI** if your team has no automated tests yet — get build/test automation first.
- **Move to Continuous Delivery** once you have reliable test coverage and want fast, low-risk releases but need a compliance/business gate before prod.
- **Adopt Continuous Deployment** only once you have: strong automated test coverage, feature flags for risky changes, robust monitoring/alerting, and fast rollback capability (Module 7).

### Production Best Practices

> **Continuous Deployment without strong automated test coverage is not "moving fast" — it's shipping bugs to customers faster.** Invest in test coverage and observability *before* removing the human gate.

- Keep pipeline feedback loops fast — a CI pipeline that takes 45 minutes gets bypassed or ignored; aim for under 10 minutes for the core build/test loop.
- Fail the pipeline immediately (fail-fast) on lint/unit-test failure — don't waste compute running a full build+deploy for code that's already broken.
- Treat pipeline configuration as code — version it, review it via PR, and test changes to it like any other code.

---

## 4.2 Complete Pipeline Construction

### Concept & Purpose

A working, end-to-end pipeline is the single most valuable deliverable in this module — it demonstrates build, test, security scan, and registry push in one cohesive, production-usable file.

### Architecture / Key Components

| GitHub Actions Concept | Purpose |
|---|---|
| **Workflow** | The top-level YAML file (`.github/workflows/*.yml`) |
| **Job** | A set of steps that run on the same runner; jobs run in parallel by default |
| **Step** | A single command or reusable `action` |
| **Runner** | The VM/container executing the job (`ubuntu-latest`, self-hosted, etc.) |
| **Secrets** | Encrypted values injected as env vars, never exposed in logs |
| **`needs`** | Declares job dependencies, forcing sequential execution where required |

### Core Commands & Syntax

```yaml
# Minimal skeleton reference
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "build steps go here"
```

### Real-World Practical Example

**Scenario:** A complete, production-grade GitHub Actions pipeline that lints, tests, builds a Docker image, scans it for vulnerabilities, and pushes it to a registry — only on `main` and only if every prior stage passes.

```yaml
# .github/workflows/main.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

permissions:
  contents: read
  packages: write            # Required to push images to GitHub Container Registry
  security-events: write      # Required to upload Trivy SARIF results

jobs:
  # ---------------------------------------------------------------------
  # JOB 1: Lint & Unit Test — fastest feedback loop, fails fast
  # ---------------------------------------------------------------------
  test:
    name: Lint & Unit Tests
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"          # Caches node_modules across runs for faster installs

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run unit tests with coverage
        run: npm test -- --coverage

      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/

  # ---------------------------------------------------------------------
  # JOB 2: Build & Push Docker Image — only runs after tests pass
  # ---------------------------------------------------------------------
  build-and-push:
    name: Build & Push Image
    needs: test                # Enforces sequential dependency — no build on failing tests
    runs-on: ubuntu-latest
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    outputs:
      image_tag: ${{ steps.meta.outputs.tags }}
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}   # Auto-provided; never hardcode credentials

      - name: Extract metadata (tags, labels)
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=,format=short          # e.g. ghcr.io/org/app:a1b2c3d
            type=raw,value=latest,enable={{is_default_branch}}

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3         # Enables layer caching + multi-arch builds

      - name: Build and push image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha                       # Reuse GitHub Actions cache for Docker layers
          cache-to: type=gha,mode=max

      - name: Scan image for vulnerabilities (Trivy)
        uses: aquasecurity/trivy-action@0.24.0
        with:
          image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
          format: "sarif"
          output: "trivy-results.sarif"
          severity: "CRITICAL,HIGH"
          exit-code: "1"                              # Fail the pipeline on critical/high CVEs

      - name: Upload Trivy scan results to GitHub Security tab
        if: always()                                  # Upload even if the scan step failed
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: "trivy-results.sarif"

  # ---------------------------------------------------------------------
  # JOB 3: Deploy to Staging — automated, gated only by prior job success
  # ---------------------------------------------------------------------
  deploy-staging:
    name: Deploy to Staging
    needs: build-and-push
    runs-on: ubuntu-latest
    environment: staging          # Maps to a GitHub Environment with its own secrets/protection rules
    steps:
      - name: Deploy new image to staging
        run: |
          echo "Deploying ${{ needs.build-and-push.outputs.image_tag }} to staging..."
          # Real deploy step would go here, e.g.:
          # kubectl set image deployment/api api=${{ needs.build-and-push.outputs.image_tag }} -n staging
```

### Production Best Practices

> **Never store long-lived cloud credentials as GitHub secrets if OIDC federation is available.** Use `aws-actions/configure-aws-credentials` or equivalent with short-lived, workload-identity-federated tokens instead of static access keys.

- Use `needs:` to enforce ordering — never let a build/deploy job run in parallel with (and potentially ahead of) its test job.
- Cache dependencies (`actions/setup-node` with `cache: npm`, or `type=gha` for Docker layers) — this is often the single biggest speed win.
- Gate production deploys behind a GitHub `environment` with required reviewers for a manual approval step (Continuous Delivery, not full Continuous Deployment).
- Fail the build on CRITICAL/HIGH CVEs found by Trivy (`exit-code: "1"`) — don't just log and ignore scan results.
- Use `permissions:` to scope the `GITHUB_TOKEN` to the minimum required — avoid the default overly-broad token permissions.

---

## 4.3 SonarQube & Docker Registry Management

### Concept & Purpose

Beyond pass/fail testing, production pipelines need continuous code-quality gating (SonarQube: code smells, duplication, cyclomatic complexity, security hotspots) and disciplined image registry hygiene (tagging strategy, retention, access control) to avoid registries becoming unmanaged, insecure sprawl.

### Architecture / Key Components

| Concept | Purpose |
|---|---|
| **SonarQube Quality Gate** | Pass/fail threshold on metrics (coverage, duplication, bugs, vulnerabilities) |
| **`sonar-project.properties`** | Project-level scanner configuration |
| **Docker Registry** | Stores built images (Docker Hub, GHCR, ECR, Harbor, Artifactory) |
| **Image Tagging Strategy** | `latest` (mutable, dev only), `<git-sha>` (immutable, traceable), semver (`v1.4.0`, releases) |
| **Retention Policy** | Automatically prunes old/untagged images to control registry storage cost |

### Core Commands & Syntax

```bash
# SonarQube scanner (typically run inside CI)
sonar-scanner \
  -Dsonar.projectKey=my-app \
  -Dsonar.sources=. \
  -Dsonar.host.url=https://sonarqube.example.com \
  -Dsonar.login="$SONAR_TOKEN"

# Docker registry management
docker tag myapp:local ghcr.io/myorg/myapp:v1.4.0     # Tag for registry push
docker push ghcr.io/myorg/myapp:v1.4.0                  # Push to registry
docker manifest inspect ghcr.io/myorg/myapp:v1.4.0        # Inspect remote image metadata without pulling
```

### Real-World Practical Example

**Scenario:** Add a SonarQube quality gate step to the CI pipeline that fails the build if code quality thresholds aren't met, plus a registry cleanup policy.

```properties
# sonar-project.properties
sonar.projectKey=myorg_myapp
sonar.organization=myorg
sonar.sources=src
sonar.tests=test
sonar.test.inclusions=**/*.test.js
sonar.javascript.lcov.reportPaths=coverage/lcov.info
sonar.qualitygate.wait=true
```

```yaml
# Additional job appended to .github/workflows/main.yml
  sonar-scan:
    name: SonarQube Quality Gate
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0            # SonarQube needs full git history for blame/new-code analysis

      - name: Download coverage report
        uses: actions/download-artifact@v4
        with:
          name: coverage-report
          path: coverage/

      - name: SonarQube Scan
        uses: SonarSource/sonarqube-scan-action@v2
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}

      - name: Enforce Quality Gate
        uses: SonarSource/sonarqube-quality-gate-action@v1
        timeout-minutes: 5
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        # This step fails the pipeline if the quality gate status is not "OK"
```

```bash
#!/usr/bin/env bash
# registry_cleanup.sh — retention policy: delete untagged images older than 30 days
# (Example using GitHub Container Registry via gh CLI)
set -euo pipefail

ORG="myorg"
PACKAGE="myapp"

gh api "/orgs/${ORG}/packages/container/${PACKAGE}/versions" \
  --paginate \
  | jq -r '.[] | select(.metadata.container.tags | length == 0) | select((.created_at | fromdateiso8601) < (now - 30*86400)) | .id' \
  | while read -r version_id; do
      echo "Deleting untagged image version: ${version_id}"
      gh api --method DELETE "/orgs/${ORG}/packages/container/${PACKAGE}/versions/${version_id}"
    done
```

### Production Best Practices

> **Never tag production releases as `latest` only.** Always push an immutable, traceable tag (git SHA or semver) alongside it — `latest` is a moving pointer and gives you no rollback precision.

- Set SonarQube quality gates on **new code**, not just overall project metrics — this lets legacy codebases improve incrementally without blocking on pre-existing debt.
- Restrict registry push access to CI service accounts only — no human should have direct `docker push` credentials to the production registry.
- Automate registry cleanup (untagged/old images) on a schedule — unmanaged registries silently balloon storage costs.
- Enable vulnerability scanning at the registry level too (GHCR, ECR, Harbor all support this) as a second layer beyond CI-time scanning.

---

# Module 5: Infrastructure as Code (IaC) & Configuration Management

## 5.1 Terraform Fundamentals

### Concept & Purpose

Terraform lets you declare cloud infrastructure (VMs, networks, databases, DNS) as version-controlled code rather than manually clicking through a console. This makes infrastructure changes reviewable, repeatable, and auditable — the same rigor applied to application code now applies to the infrastructure it runs on.

### Architecture / Key Components

| Concept | Purpose |
|---|---|
| **Provider** | Plugin that talks to a specific API (AWS, Azure, GCP, Kubernetes) |
| **Resource** | A single infrastructure object to manage (`aws_instance`, `aws_s3_bucket`) |
| **Data Source** | Read-only lookup of existing infrastructure not managed by this config |
| **Variable** | Parameterizes configuration for reuse across environments |
| **Output** | Exposes values from a config for use elsewhere (other modules, CLI, CI) |
| **HCL** | HashiCorp Configuration Language — Terraform's declarative syntax |

### Core Commands & Syntax

```bash
terraform init                    # Download providers, initialize working directory
terraform validate                 # Check syntax and internal consistency
terraform fmt -recursive             # Auto-format all .tf files to canonical style
terraform plan -out=tfplan            # Show proposed changes without applying them
terraform apply tfplan                 # Apply the exact reviewed plan
terraform destroy                       # Tear down all managed infrastructure
terraform state list                     # List all resources tracked in state
terraform output vpc_id                    # Print a specific output value
```

### Real-World Practical Example

**Scenario:** Provision a basic AWS VPC with a public subnet and an EC2 instance, using variables and outputs for reusability.

```hcl
# main.tf
terraform {
  required_version = ">= 1.7.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

# --- Networking ---
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true            # Required for EC2 instances to get resolvable DNS names

  tags = {
    Name        = "${var.environment}-vpc"
    Environment = var.environment
    ManagedBy   = "terraform"             # Tagging convention aids cost tracking & ownership audits
  }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnet_cidr
  map_public_ip_on_launch = true          # Auto-assign public IPs to instances in this subnet

  tags = { Name = "${var.environment}-public-subnet" }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

# --- Security Group: least-privilege ingress ---
resource "aws_security_group" "web" {
  name_prefix = "${var.environment}-web-"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "HTTPS from anywhere"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH from office IP only"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.office_cidr]        # Never 0.0.0.0/0 for SSH in production
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# --- Compute ---
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }
}

resource "aws_instance" "web" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = var.instance_type
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.web.id]

  tags = { Name = "${var.environment}-web-01" }
}
```

```hcl
# variables.tf
variable "aws_region" {
  description = "AWS region to deploy into"
  type        = string
  default     = "us-east-1"
}

variable "environment" {
  description = "Deployment environment name (dev/staging/prod)"
  type        = string
}

variable "vpc_cidr" {
  description = "CIDR block for the VPC"
  type        = string
  default     = "10.0.0.0/16"
}

variable "public_subnet_cidr" {
  type    = string
  default = "10.0.1.0/24"
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "office_cidr" {
  description = "Trusted CIDR allowed to SSH in"
  type        = string
}
```

```hcl
# outputs.tf
output "vpc_id" {
  description = "ID of the created VPC"
  value       = aws_vpc.main.id
}

output "web_instance_public_ip" {
  description = "Public IP of the web instance"
  value       = aws_instance.web.public_ip
}
```

```bash
# terraform.tfvars (environment-specific values, NOT committed if it contains secrets)
environment = "staging"
office_cidr = "203.0.113.0/24"
```

```bash
terraform init
terraform plan -var-file="terraform.tfvars" -out=tfplan
terraform apply tfplan
```

### Production Best Practices

> **Never run `terraform apply` directly against production without first reviewing `terraform plan` output.** A plan can reveal unintended resource *replacement* (destroy + recreate) that would cause an outage — always read the `+`/`-`/`~` diff carefully.

- Never hardcode CIDR blocks like `0.0.0.0/0` for SSH/RDP ingress — always scope to known trusted ranges.
- Pin provider versions (`~> 5.0`) to avoid unexpected breaking changes on `terraform init`.
- Use `data` sources for AMIs/existing resources instead of hardcoding IDs, which drift and go stale across regions.
- Separate `.tfvars` per environment (`dev.tfvars`, `prod.tfvars`) — never share one variable file across environments.

---

## 5.2 Terraform State Management, Remote Backends & Modules

### Concept & Purpose

Terraform state is the single source of truth mapping your HCL configuration to real-world resource IDs. In any team setting, local state files are dangerous — they cause conflicts, can be lost, and often contain sensitive data in plaintext. Remote backends with locking solve this; modules solve the parallel problem of code duplication across environments.

### Architecture / Key Components

| Concept | Purpose |
|---|---|
| **State File (`terraform.tfstate`)** | JSON mapping of config → real resource IDs/attributes |
| **Remote Backend (S3)** | Stores state centrally, shared across team/CI |
| **State Locking (DynamoDB)** | Prevents concurrent `apply` operations from corrupting state |
| **Module** | Reusable, parameterized bundle of resources (like a function for infra) |
| **Workspace** | Named state instances for the same config (e.g., per-environment, use with caution) |

### Core Commands & Syntax

```bash
terraform init -backend-config="backend.hcl"    # Initialize with remote backend config
terraform state list                              # List resources tracked in current state
terraform state show aws_instance.web              # Inspect a specific resource's state attributes
terraform state mv aws_instance.old aws_instance.new  # Rename a resource without destroy/recreate
terraform import aws_instance.web i-0123456789        # Bring an existing, unmanaged resource under Terraform
terraform force-unlock <LOCK_ID>                        # Manually break a stuck state lock (use with caution)
```

### Real-World Practical Example

**Scenario:** Configure a remote S3 backend with DynamoDB state locking, then refactor the VPC config from 5.1 into a reusable module invoked per-environment.

```hcl
# backend.tf — remote state configuration
terraform {
  backend "s3" {
    bucket         = "mycompany-terraform-state"
    key            = "network/vpc/terraform.tfstate"   # Unique path per component/environment
    region         = "us-east-1"
    dynamodb_table = "terraform-state-locks"             # Enables state locking to prevent concurrent applies
    encrypt        = true                                 # Encrypt state at rest (contains sensitive data)
  }
}
```

```hcl
# The S3 bucket + DynamoDB table are themselves provisioned ONCE, typically via a
# separate bootstrap config (chicken-and-egg problem: state needs a backend before it exists)

# bootstrap/main.tf
resource "aws_s3_bucket" "terraform_state" {
  bucket = "mycompany-terraform-state"

  lifecycle {
    prevent_destroy = true          # Guard against accidental deletion of the state bucket itself
  }
}

resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  versioning_configuration {
    status = "Enabled"               # Enables recovery from accidental state corruption
  }
}

resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-state-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }
}
```

**Modular structure** — reorganize the VPC config into a reusable module:

```
modules/
└── vpc/
    ├── main.tf         # Same resources as 5.1, but generic/reusable
    ├── variables.tf
    └── outputs.tf
environments/
├── staging/
│   └── main.tf         # Calls the vpc module with staging-specific values
└── production/
    └── main.tf         # Calls the vpc module with production-specific values
```

```hcl
# environments/production/main.tf
module "vpc" {
  source = "../../modules/vpc"        # Local path; could also be a Git URL or Terraform Registry module

  environment        = "production"
  vpc_cidr            = "10.1.0.0/16"
  public_subnet_cidr  = "10.1.1.0/24"
  instance_type       = "t3.medium"    # Larger instance size for production
  office_cidr         = var.office_cidr
}

output "production_vpc_id" {
  value = module.vpc.vpc_id
}
```

### Production Best Practices

> **Never manually edit a `.tfstate` file by hand.** Always use `terraform state mv`/`import`/`rm` commands — manual JSON edits routinely corrupt state and cause `apply` to attempt destroying/recreating live resources.

- Always enable S3 bucket versioning + DynamoDB locking for remote state — this is the difference between a recoverable mistake and permanent state corruption.
- Never commit `.tfstate` files to Git — they often contain sensitive data (DB passwords, private keys) in plaintext.
- Structure modules around a single logical concern (`vpc`, `eks-cluster`, `rds-instance`) — avoid one giant "do everything" module.
- Use remote state **data sources** (`terraform_remote_state`) to reference outputs from other state files (e.g., an app module reading the VPC ID from the network module) instead of duplicating values.

---

## 5.3 Ansible Configuration Management

### Concept & Purpose

Where Terraform provisions infrastructure (the "what exists"), Ansible configures it (the "what's installed and how it's set up") — installing packages, managing config files, deploying application code onto already-provisioned servers. Its agentless, SSH-based model and idempotent design make it a natural complement to Terraform in a full IaC pipeline.

### Architecture / Key Components

| Concept | Purpose |
|---|---|
| **Inventory** | List of managed hosts, grouped logically (e.g., `[webservers]`, `[dbservers]`) |
| **Playbook** | YAML file defining an ordered list of tasks/plays to run against hosts |
| **Module** | The unit of work a task invokes (`apt`, `copy`, `service`, `template`) |
| **Role** | Reusable, structured bundle of tasks/handlers/templates/variables |
| **Idempotency** | Running a playbook twice produces the same end state, with no side effects on the 2nd run |
| **Handler** | A task triggered only when notified by another task (e.g., restart service after config change) |

### Core Commands & Syntax

```bash
ansible all -i inventory.ini -m ping                  # Test connectivity to all inventory hosts
ansible-playbook -i inventory.ini site.yml               # Run a playbook
ansible-playbook site.yml --check                          # Dry-run — show what WOULD change
ansible-playbook site.yml --limit webservers                 # Run against a specific host group only
ansible-playbook site.yml --tags "nginx"                       # Run only tasks tagged "nginx"
ansible-vault encrypt secrets.yml                                # Encrypt a file containing sensitive vars
ansible-galaxy install geerlingguy.nginx                          # Install a community role
```

### Real-World Practical Example

**Scenario:** An idempotent playbook + role structure that installs and configures Nginx as a reverse proxy on a group of web servers.

```ini
# inventory.ini
[webservers]
web01.example.com
web02.example.com

[webservers:vars]
ansible_user=deploy
ansible_ssh_private_key_file=~/.ssh/prod_server_key
```

```yaml
# site.yml — top-level playbook
---
- name: Configure web servers
  hosts: webservers
  become: true                     # Escalate to root/sudo for system-level changes
  vars:
    app_port: 3000
    domain_name: api.example.com

  roles:
    - nginx_reverse_proxy
```

```
roles/
└── nginx_reverse_proxy/
    ├── tasks/main.yml
    ├── handlers/main.yml
    ├── templates/nginx.conf.j2
    └── defaults/main.yml
```

```yaml
# roles/nginx_reverse_proxy/tasks/main.yml
---
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present               # Idempotent: does nothing if already installed
    update_cache: true

- name: Deploy reverse proxy configuration from template
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/sites-available/reverse_proxy.conf
    owner: root
    group: root
    mode: "0644"
  notify: Reload nginx           # Only triggers the handler if this file actually changed

- name: Enable the reverse proxy site
  ansible.builtin.file:
    src: /etc/nginx/sites-available/reverse_proxy.conf
    dest: /etc/nginx/sites-enabled/reverse_proxy.conf
    state: link                  # Idempotent: symlink creation is a no-op if it already exists
  notify: Reload nginx

- name: Ensure Nginx is running and enabled on boot
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

```yaml
# roles/nginx_reverse_proxy/handlers/main.yml
---
- name: Reload nginx
  ansible.builtin.service:
    name: nginx
    state: reloaded              # Graceful reload, not a full restart (no dropped connections)
```

```nginx
# roles/nginx_reverse_proxy/templates/nginx.conf.j2
# Jinja2 template — {{ variables }} are substituted with values from the playbook/inventory
server {
    listen 80;
    server_name {{ domain_name }};

    location / {
        proxy_pass http://127.0.0.1:{{ app_port }};
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

```bash
# Encrypt any sensitive variables (e.g., DB passwords used elsewhere in the role)
ansible-vault encrypt group_vars/webservers/vault.yml

# Run the playbook (prompts for vault password if encrypted vars are used)
ansible-playbook -i inventory.ini site.yml --ask-vault-pass

# Always dry-run against production first
ansible-playbook -i inventory.ini site.yml --check --diff
```

### Production Best Practices

> **Idempotency is not automatic — it's a design discipline.** Prefer declarative modules (`apt`, `template`, `service`) over `command`/`shell` modules, which re-run every time regardless of current state unless you explicitly add `creates`/`changed_when` guards.

- Always run `--check --diff` against production before a real run — this is Ansible's equivalent of `terraform plan`.
- Use `ansible-vault` for any secrets in variable files — never commit plaintext passwords, API keys, or certificates.
- Structure reusable logic as **roles**, not monolithic playbooks — this enables sharing across projects and via Ansible Galaxy.
- Use `notify`/`handlers` for service restarts — this ensures a service only restarts when its config *actually* changed, avoiding unnecessary downtime on every playbook run.

---

# Module 6: Container Orchestration with Kubernetes (k8s)

## 6.1 Kubernetes Control Plane & Node Architecture

### Concept & Purpose

Kubernetes automates the deployment, scaling, self-healing, and networking of containerized applications across a cluster of machines. Understanding the control plane vs. node split is essential for debugging — knowing *where* a failure occurs (scheduling decision vs. actual container runtime) determines how you troubleshoot it.

### Architecture / Key Components

| Component | Location | Responsibility |
|---|---|---|
| **`kube-apiserver`** | Control Plane | Front door for all cluster operations; validates and processes REST requests |
| **`etcd`** | Control Plane | Distributed key-value store — the cluster's single source of truth for all state |
| **`kube-scheduler`** | Control Plane | Decides which node a new Pod should run on, based on resources/constraints |
| **`kube-controller-manager`** | Control Plane | Runs reconciliation loops (e.g., ReplicaSet controller ensures desired replica count) |
| **`kubelet`** | Worker Node | Agent ensuring containers described in PodSpecs are actually running |
| **`kube-proxy`** | Worker Node | Maintains network rules enabling Service-to-Pod traffic routing |
| **Container Runtime** | Worker Node | Actually runs containers (containerd, CRI-O) |

```
                     ┌─────────────────────── Control Plane ───────────────────────┐
                     │  kube-apiserver ── etcd ── scheduler ── controller-manager   │
                     └───────────────────────────┬──────────────────────────────────┘
                                                  │ (watches/schedules)
              ┌───────────────────────────────────┼───────────────────────────────────┐
              │                                    │                                    │
       ┌──────▼──────┐                      ┌──────▼──────┐                      ┌──────▼──────┐
       │  Node 1      │                      │  Node 2      │                      │  Node 3      │
       │ kubelet      │                      │ kubelet      │                      │ kubelet      │
       │ kube-proxy   │                      │ kube-proxy   │                      │ kube-proxy   │
       │ containerd   │                      │ containerd   │                      │ containerd   │
       │ [Pod] [Pod]  │                      │ [Pod]        │                      │ [Pod] [Pod]  │
       └──────────────┘                      └──────────────┘                      └──────────────┘
```

### Core Commands & Syntax

```bash
kubectl cluster-info                    # Show control plane endpoint addresses
kubectl get nodes -o wide                 # List worker nodes, status, roles, kubelet version
kubectl describe node <node-name>           # Detailed node info: capacity, allocated resources, conditions
kubectl get componentstatuses                 # Health of control plane components (older clusters)
kubectl top nodes                               # CPU/memory usage per node (requires metrics-server)
kubectl config get-contexts                       # List available cluster contexts
kubectl config use-context <context-name>            # Switch active cluster context
```

### Real-World Practical Example

**Scenario:** Diagnose why Pods are stuck in `Pending` state — a classic control-plane-vs-node troubleshooting exercise.

```bash
# 1. Check Pod status first — Pending means the SCHEDULER hasn't placed it on a node yet
kubectl get pods -n production
# NAME                READY   STATUS    RESTARTS   AGE
# api-7d9f8c-xk2p9     0/1     Pending   0          5m

# 2. Describe the Pod to see scheduler events — this reveals WHY it's not scheduled
kubectl describe pod api-7d9f8c-xk2p9 -n production
# Events:
#   Warning  FailedScheduling  scheduler  0/3 nodes are available:
#     3 Insufficient memory.

# 3. Confirm by checking actual node capacity vs. allocated resources
kubectl describe nodes | grep -A 5 "Allocated resources"
# This confirms the cluster is genuinely out of schedulable memory capacity

# 4. Resolution options: scale the node group, or reduce the Pod's memory request
kubectl edit deployment api -n production
# Lower resources.requests.memory, or trigger cluster autoscaler to add nodes
```

### Production Best Practices

> **`etcd` is the single most critical component to back up.** If `etcd` is lost with no backup, you lose the entire cluster's state — every Deployment, Secret, and ConfigMap definition — even if all your actual application Pods are still technically running.

- Run an odd number of `etcd` replicas (3 or 5) for quorum-based fault tolerance — never an even number.
- Separate control plane nodes from worker nodes in any production cluster — never run application workloads on control plane nodes.
- Always start troubleshooting with `kubectl describe` before diving into logs — the Events section usually points directly at the root cause (scheduling, image pull, probe failures).
- Use managed Kubernetes (EKS, GKE, AKS) in production unless you have a dedicated platform team — self-managing the control plane (etcd backups, API server HA, upgrades) is a substantial ongoing operational burden.

---

## 6.2 Core Objects: Pods, Deployments, Services, ConfigMaps & Secrets

### Concept & Purpose

These are the everyday building blocks of any Kubernetes application. A **Pod** is the smallest deployable unit; a **Deployment** manages Pods declaratively with rolling updates and self-healing; a **Service** provides stable networking on top of ephemeral Pod IPs; **ConfigMaps/Secrets** externalize configuration from container images.

### Architecture / Key Components

| Object | Purpose |
|---|---|
| **Pod** | One or more tightly-coupled containers sharing network/storage namespace |
| **ReplicaSet** | Ensures N identical Pod replicas are running at all times (usually managed via Deployment) |
| **Deployment** | Declarative rolling updates + rollback + ReplicaSet management |
| **Service (ClusterIP)** | Stable internal-only virtual IP load-balancing across Pods |
| **Service (NodePort)** | Exposes a Service on a static port on every node's IP (basic external access) |
| **Service (LoadBalancer)** | Provisions a cloud load balancer (ELB/GLB) pointing at the Service |
| **ConfigMap** | Non-sensitive key-value configuration, injected as env vars or mounted files |
| **Secret** | Base64-encoded sensitive data (passwords, tokens) — should be encrypted at rest and RBAC-restricted |

### Core Commands & Syntax

```bash
kubectl apply -f deployment.yaml            # Create/update resources from a manifest
kubectl get pods -o wide                      # List Pods with node placement and IP
kubectl get deployments                         # List Deployments and rollout status
kubectl rollout status deployment/api             # Watch a rolling update's progress
kubectl rollout undo deployment/api                 # Roll back to the previous Deployment revision
kubectl scale deployment/api --replicas=5              # Manually scale replica count
kubectl create secret generic db-creds --from-literal=password=s3cr3t   # Create a Secret imperatively
kubectl get secret db-creds -o jsonpath='{.data.password}' | base64 -d    # Decode a Secret's value
kubectl exec -it <pod-name> -- /bin/sh                                     # Shell into a running container
kubectl logs -f <pod-name> --previous                                        # Logs from a crashed container's last run
```

### Real-World Practical Example

**Scenario:** A complete production Deployment for an API — with resource limits, health probes, ConfigMap-driven config, Secret-injected credentials, and a Service exposing it internally.

```yaml
# configmap.yaml — non-sensitive configuration
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
  namespace: production
data:
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "100"
  FEATURE_NEW_CHECKOUT: "false"
```

```yaml
# secret.yaml — sensitive data (in practice, generated via CI/sealed-secrets, not committed raw)
apiVersion: v1
kind: Secret
metadata:
  name: api-db-credentials
  namespace: production
type: Opaque
stringData:                      # stringData accepts plaintext; k8s base64-encodes it automatically
  DATABASE_URL: "postgresql://appuser:REPLACE_ME@db.production.svc.cluster.local:5432/app_db"
```

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: production
  labels:
    app: api
spec:
  replicas: 3                          # Run 3 replicas for high availability
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1                       # Allow 1 extra Pod during rollout
      maxUnavailable: 0                  # Never drop below desired replica count during rollout — zero downtime
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: ghcr.io/myorg/myapp:a1b2c3d     # Immutable, SHA-tagged image (see Module 4.3)
          ports:
            - containerPort: 3000
          envFrom:
            - configMapRef:
                name: api-config              # Injects all ConfigMap keys as env vars
            - secretRef:
                name: api-db-credentials        # Injects all Secret keys as env vars
          resources:
            requests:                            # Guaranteed minimum — used by scheduler for placement
              cpu: "250m"
              memory: "256Mi"
            limits:                                # Hard ceiling — container is throttled/OOMKilled beyond this
              cpu: "500m"
              memory: "512Mi"
          livenessProbe:                            # Restarts the container if it becomes unresponsive
            httpGet:
              path: /healthz
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 15
          readinessProbe:                             # Removes Pod from Service endpoints if not ready
            httpGet:
              path: /readyz
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 10
          securityContext:
            runAsNonRoot: true                          # Refuse to start if image tries to run as root
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
```

```yaml
# service.yaml — stable internal networking for the Deployment's Pods
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: production
spec:
  type: ClusterIP                  # Internal-only; use LoadBalancer for direct external access
  selector:
    app: api                        # Routes traffic to any Pod matching this label
  ports:
    - port: 80                       # Port the Service listens on
      targetPort: 3000                 # Port the container actually listens on
```

```bash
kubectl apply -f configmap.yaml -f secret.yaml -f deployment.yaml -f service.yaml
kubectl rollout status deployment/api -n production
kubectl get pods -n production -l app=api
```

### Production Best Practices

> **Always set both `requests` AND `limits`.** Without `requests`, the scheduler can't make good placement decisions; without `limits`, one misbehaving Pod can consume an entire node's resources and starve its neighbors (noisy neighbor problem).

- Use `maxUnavailable: 0` for zero-downtime rolling updates on user-facing services — the tradeoff is a temporarily higher Pod count during rollout (`maxSurge`).
- Never rely on `livenessProbe` alone — pair it with `readinessProbe`; a Pod can be "alive" but not yet ready to serve traffic (e.g., still loading cache on startup).
- Never bake Secrets into container images or ConfigMaps — use `Secret` objects, and consider Sealed Secrets or an external secrets operator (Vault, AWS Secrets Manager) for GitOps-safe secret management (see Module 7.4).
- Always pin `securityContext.runAsNonRoot: true` and `readOnlyRootFilesystem: true` where the app allows it — drastically reduces the container escape attack surface.

---

## 6.3 Storage & Networking: PV/PVC and Ingress

### Concept & Purpose

Containers are ephemeral by design — anything written to a container's filesystem is lost on restart. Persistent Volumes solve durable storage for stateful workloads (databases, file uploads). Ingress solves the problem of exposing many Services under one external entry point with host/path-based routing and TLS termination, avoiding one expensive cloud LoadBalancer per Service.

### Architecture / Key Components

| Concept | Purpose |
|---|---|
| **PersistentVolume (PV)** | Cluster-wide storage resource, provisioned by an admin or dynamically via a StorageClass |
| **PersistentVolumeClaim (PVC)** | A Pod's *request* for storage — binds to a matching PV |
| **StorageClass** | Defines *how* storage is dynamically provisioned (e.g., AWS EBS gp3, type of disk) |
| **Ingress** | Rules for routing external HTTP(S) traffic to internal Services based on host/path |
| **Ingress Controller** | The actual load balancer/proxy implementing Ingress rules (e.g., ingress-nginx) |

```
Internet ──► Ingress Controller (nginx) ──► Ingress Rules ──┬─► Service A (api.example.com)
                                                              └─► Service B (app.example.com/admin)
```

### Core Commands & Syntax

```bash
kubectl get storageclass                       # List available storage classes
kubectl get pv                                    # List all PersistentVolumes cluster-wide
kubectl get pvc -n production                       # List PersistentVolumeClaims in a namespace
kubectl describe pvc data-pvc -n production            # Check binding status and events
kubectl get ingress -n production                         # List Ingress resources and their hosts
kubectl describe ingress api-ingress -n production           # Inspect routing rules and backend status
```

### Real-World Practical Example

**Scenario:** A stateful database Pod with dynamically-provisioned persistent storage, plus an Nginx Ingress exposing the API with TLS termination.

```yaml
# pvc.yaml — request 10Gi of durable storage, dynamically provisioned
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data
  namespace: production
spec:
  accessModes:
    - ReadWriteOnce                 # Mountable by a single node at a time (correct for most DBs)
  storageClassName: gp3               # Cloud-provider-specific StorageClass (e.g., AWS EBS gp3)
  resources:
    requests:
      storage: 10Gi
```

```yaml
# statefulset.yaml — StatefulSets (not Deployments) are used for stateful workloads like databases
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: production
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: api-db-credentials
                  key: DB_PASSWORD
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data   # PVC mounted at Postgres's actual data directory
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: postgres-data
```

```yaml
# ingress.yaml — expose the API service externally with TLS
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"       # Force HTTP -> HTTPS redirect
    cert-manager.io/cluster-issuer: "letsencrypt-prod"        # Auto-provision TLS cert via cert-manager
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - api.example.com
      secretName: api-tls-cert                                 # cert-manager writes the issued cert here
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api                                       # Routes to the Service from Module 6.2
                port:
                  number: 80
```

```bash
kubectl apply -f pvc.yaml -f statefulset.yaml -f ingress.yaml
kubectl get pvc -n production           # Confirm status = Bound
kubectl get ingress -n production          # Confirm ADDRESS is populated with the load balancer IP
```

### Production Best Practices

> **`accessModes: ReadWriteOnce` means the volume is mounted read-write by ONE node at a time** — not one Pod. Scaling a StatefulSet using `ReadWriteOnce` PVCs across multiple nodes will fail to schedule; plan storage access patterns before choosing replica counts.

- Use `StatefulSet`, not `Deployment`, for workloads needing stable network identity and dedicated per-replica storage (databases, Kafka, Elasticsearch).
- Always set a `storageClassName` explicitly and understand its underlying disk performance characteristics (IOPS, throughput) — the default class may not suit database workloads.
- Use `cert-manager` for automated TLS certificate provisioning/renewal via Ingress annotations — avoid manually managing certificate expiry.
- Never expose stateful services (databases) directly via Ingress — Ingress is for HTTP(S) traffic; use ClusterIP Services and keep databases internal-only.

---

## 6.4 Package Management with Helm Charts

### Concept & Purpose

As applications grow, managing dozens of raw YAML manifests per environment becomes unwieldy and error-prone. Helm is Kubernetes' package manager — it templatizes manifests, manages versioned "releases," and enables easy rollback, turning a directory of loose YAML into a reusable, parameterized, installable package (a "chart").

### Architecture / Key Components

| Concept | Purpose |
|---|---|
| **Chart** | A packaged Helm application — templates + default values + metadata |
| **`values.yaml`** | Default configuration values, overridable per-environment/per-install |
| **Release** | A specific deployed instance of a chart, tracked with a revision history |
| **Template** | Go-templated YAML manifests referencing `values.yaml` fields |
| **Repository** | A collection of packaged, versioned charts (like npm/pip for Kubernetes apps) |

### Core Commands & Syntax

```bash
helm create mychart                       # Scaffold a new chart with standard structure
helm install myapp ./mychart --namespace production --create-namespace   # Install a chart as a release
helm upgrade myapp ./mychart -f values-prod.yaml     # Upgrade an existing release with new values
helm rollback myapp 2                       # Roll back to revision 2 of the release
helm list -n production                       # List all releases in a namespace
helm history myapp -n production                # Show revision history of a release
helm template ./mychart                            # Render templates locally WITHOUT installing (debugging)
helm lint ./mychart                                  # Validate chart structure/syntax
helm uninstall myapp -n production                     # Remove a release entirely
```

### Real-World Practical Example

**Scenario:** Package the API Deployment/Service/Ingress from Modules 6.2/6.3 into a reusable Helm chart, parameterized for multiple environments.

```
mychart/
├── Chart.yaml
├── values.yaml
├── values-staging.yaml
├── values-production.yaml
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    └── _helpers.tpl
```

```yaml
# Chart.yaml
apiVersion: v2
name: myapp
description: Production API Helm chart
type: application
version: 1.2.0          # Chart version — bump on template changes
appVersion: "1.4.0"       # Application version — matches the Docker image tag being deployed
```

```yaml
# values.yaml — sane defaults, overridden per environment
replicaCount: 2

image:
  repository: ghcr.io/myorg/myapp
  tag: "latest"           # Overridden explicitly at deploy time with the real SHA/tag

resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi

ingress:
  enabled: true
  host: api.example.com
  tlsSecretName: api-tls-cert

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
```

```yaml
# values-production.yaml — environment-specific overrides
replicaCount: 5

image:
  tag: "a1b2c3d"            # Immutable production image SHA

ingress:
  host: api.example.com

autoscaling:
  enabled: true
  minReplicas: 5
  maxReplicas: 20
```

```yaml
# templates/deployment.yaml — uses Go template syntax to reference values.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-api
  labels:
    app: {{ .Release.Name }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}       # Only set static replicas if autoscaling (HPA) is off
  {{- end }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: api
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          ports:
            - containerPort: 3000
```

```bash
# Deploy to staging using staging-specific values
helm upgrade --install myapp ./mychart \
  --namespace staging --create-namespace \
  -f mychart/values-staging.yaml

# Deploy to production — note the immutable image tag override
helm upgrade --install myapp ./mychart \
  --namespace production --create-namespace \
  -f mychart/values-production.yaml \
  --atomic \                      # Automatically roll back if the upgrade fails
  --timeout 5m

# If something goes wrong post-deploy, instantly roll back
helm rollback myapp -n production
```

### Production Best Practices

> **Always use `--atomic` on production Helm upgrades.** Without it, a failed upgrade can leave the release in a broken, half-applied state requiring manual intervention; `--atomic` automatically rolls back to the last known-good revision on failure.

- Never deploy with `image.tag: latest` in any real environment — always pin the exact SHA/semver tag via `--set image.tag=<sha>` or an environment-specific values file.
- Keep `values.yaml` defaults safe/minimal (e.g., low replica count, autoscaling off) and layer environment-specific overrides on top — never make the base chart itself unsafe by default.
- Version charts semantically (`Chart.yaml` `version` field) independently from the application version (`appVersion`) — a chart's templates can change without the app itself changing.
- Use `helm template` in CI to render and validate manifests before actually installing — catches templating errors early without touching the live cluster.

---

# Module 7: Observability, Monitoring & Security (DevSecOps)

## 7.1 Monitoring Architecture: Prometheus & PromQL

### Concept & Purpose

"You can't fix what you can't see." Prometheus is the de facto standard for metrics-based monitoring in cloud-native systems — it pulls (scrapes) time-series metrics from instrumented applications and infrastructure, enabling alerting and capacity planning based on real, quantitative signals rather than guesswork.

### Architecture / Key Components

| Component | Purpose |
|---|---|
| **Prometheus Server** | Scrapes and stores time-series metrics; evaluates alerting rules |
| **Exporter** | Translates a system's native metrics into Prometheus format (`node_exporter`, `postgres_exporter`) |
| **`/metrics` endpoint** | The HTTP endpoint an app exposes for Prometheus to scrape |
| **PromQL** | Prometheus's query language for aggregating/filtering time-series data |
| **Alertmanager** | Receives alerts from Prometheus, handles routing/deduplication/silencing to Slack/PagerDuty/email |
| **Service Discovery** | Automatically finds scrape targets (e.g., via Kubernetes API) rather than static config |

### Core Commands & Syntax

```promql
# --- PromQL Basics ---
up                                            # 1 = target is up/scrapable, 0 = down
rate(http_requests_total[5m])                   # Per-second average request rate over last 5 min
sum(rate(http_requests_total[5m])) by (status)     # Request rate grouped by HTTP status code
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))  # p95 latency
increase(http_requests_total{status="500"}[1h])      # Total count of 500 errors in the last hour
avg(node_memory_MemAvailable_bytes) / avg(node_memory_MemTotal_bytes)       # Available memory ratio
```

### Real-World Practical Example

**Scenario:** Instrument a Node.js API with the Prometheus client library, deploy Prometheus via a scrape config targeting Kubernetes Pods, and define an alert rule for high error rates.

```javascript
// metrics.js — expose a /metrics endpoint using prom-client
const client = require("prom-client");
const express = require("express");

const register = new client.Registry();
client.collectDefaultMetrics({ register });   // CPU, memory, event loop lag, etc.

// Custom business metric: HTTP request counter, labeled by route/status
const httpRequestCounter = new client.Counter({
  name: "http_requests_total",
  help: "Total HTTP requests",
  labelNames: ["method", "route", "status"],
  registers: [register],
});

const httpDuration = new client.Histogram({
  name: "http_request_duration_seconds",
  help: "HTTP request latency in seconds",
  labelNames: ["method", "route"],
  buckets: [0.05, 0.1, 0.25, 0.5, 1, 2.5, 5],   // Latency buckets for percentile calculations
  registers: [register],
});

const app = express();
app.use((req, res, next) => {
  const end = httpDuration.startTimer({ method: req.method, route: req.path });
  res.on("finish", () => {
    httpRequestCounter.inc({ method: req.method, route: req.path, status: res.statusCode });
    end();
  });
  next();
});

app.get("/metrics", async (req, res) => {
  res.set("Content-Type", register.contentType);
  res.end(await register.metrics());
});
```

```yaml
# prometheus.yaml — Kubernetes-aware scrape config (via kubernetes_sd_configs)
scrape_configs:
  - job_name: "kubernetes-pods"
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      # Only scrape Pods explicitly annotated for scraping — avoids noisy/irrelevant targets
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_port]
        action: replace
        target_label: __address__
        regex: (.+)
        replacement: "${1}"
```

```yaml
# Pod annotations required for the above scrape config to pick up this Deployment
# (added to deployment.yaml's template.metadata.annotations)
annotations:
  prometheus.io/scrape: "true"
  prometheus.io/port: "3000"
  prometheus.io/path: "/metrics"
```

```yaml
# alert_rules.yaml — fire an alert when the 5xx error rate exceeds 5% for 5 minutes
groups:
  - name: api-alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          /
          sum(rate(http_requests_total[5m])) > 0.05
        for: 5m                              # Must be sustained for 5 minutes to avoid alert flapping
        labels:
          severity: critical
        annotations:
          summary: "High 5xx error rate on {{ $labels.route }}"
          description: "Error rate is {{ $value | humanizePercentage }} over the last 5 minutes."
```

### Production Best Practices

> **Alert on symptoms (error rate, latency, saturation), not causes (CPU usage, disk I/O).** A high CPU alert that fires at 3 AM with no user impact just trains your team to ignore alerts — page only on things that actually affect users or imminent failure.

- Always use `rate()` (not raw counter values) when graphing/alerting on counters — raw counters only ever increase and are meaningless without a rate.
- Use `for: 5m` (or similar) on alert rules to avoid flapping/noisy pages from momentary blips.
- Label metrics thoughtfully (`method`, `route`, `status`) but avoid high-cardinality labels (e.g., user ID, raw URL with query params) — these can explode Prometheus's memory usage.
- Set appropriate scrape intervals (typically 15-30s) — too frequent wastes resources, too infrequent misses short-lived issues.

---

## 7.2 Visualization & Alerting: Grafana

### Concept & Purpose

Prometheus stores the data; Grafana makes it human-readable and actionable. Dashboards turn raw metrics into at-a-glance operational awareness, while Grafana's alerting (or Alertmanager integration) turns thresholds into pages that wake someone up before customers notice.

### Architecture / Key Components

| Concept | Purpose |
|---|---|
| **Data Source** | Connection to a metrics backend (Prometheus, Loki, CloudWatch) |
| **Dashboard** | A collection of panels visualizing related metrics |
| **Panel** | A single visualization (graph, gauge, table, stat) backed by a query |
| **Alert Rule** | Grafana-native or Prometheus-native threshold that triggers a notification |
| **Notification Channel / Contact Point** | Where alerts are sent (Slack, PagerDuty, email, webhook) |
| **Variables** | Dashboard-level dropdowns (e.g., `$environment`, `$namespace`) for reusable dashboards |

### Core Commands & Syntax

```bash
# Grafana is typically deployed via Helm in a k8s cluster
helm repo add grafana https://grafana.github.io/helm-charts
helm install grafana grafana/grafana -n monitoring --create-namespace \
  --set persistence.enabled=true \
  --set adminPassword='changeme-use-a-secret'

# Retrieve the auto-generated admin password if not set explicitly
kubectl get secret grafana -n monitoring -o jsonpath="{.data.admin-password}" | base64 -d
```

### Real-World Practical Example

**Scenario:** Provision a Grafana dashboard as code (JSON model) showing API request rate, p95 latency, and error rate — sourced from the Prometheus metrics defined in 7.1 — with an alert on latency SLO breach.

```json
{
  "dashboard": {
    "title": "API Service Overview",
    "tags": ["api", "production"],
    "timezone": "utc",
    "panels": [
      {
        "title": "Request Rate (req/s)",
        "type": "timeseries",
        "gridPos": { "h": 8, "w": 12, "x": 0, "y": 0 },
        "targets": [
          {
            "expr": "sum(rate(http_requests_total[5m])) by (route)",
            "legendFormat": "{{route}}"
          }
        ]
      },
      {
        "title": "p95 Latency (seconds)",
        "type": "timeseries",
        "gridPos": { "h": 8, "w": 12, "x": 12, "y": 0 },
        "targets": [
          {
            "expr": "histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, route))",
            "legendFormat": "{{route}} p95"
          }
        ],
        "alert": {
          "conditions": [
            {
              "evaluator": { "type": "gt", "params": [1.0] },
              "query": { "params": ["A", "5m", "now"] },
              "type": "query"
            }
          ],
          "name": "p95 Latency SLO Breach",
          "noDataState": "no_data",
          "frequency": "1m",
          "for": "5m"
        }
      },
      {
        "title": "Error Rate (%)",
        "type": "stat",
        "gridPos": { "h": 8, "w": 12, "x": 0, "y": 8 },
        "targets": [
          {
            "expr": "sum(rate(http_requests_total{status=~\"5..\"}[5m])) / sum(rate(http_requests_total[5m])) * 100"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "thresholds": {
              "steps": [
                { "color": "green", "value": null },
                { "color": "yellow", "value": 1 },
                { "color": "red", "value": 5 }
              ]
            }
          }
        }
      }
    ],
    "templating": {
      "list": [
        {
          "name": "environment",
          "type": "custom",
          "options": [
            { "text": "staging", "value": "staging" },
            { "text": "production", "value": "production" }
          ]
        }
      ]
    }
  }
}
```

```yaml
# Provisioning config to auto-load this dashboard on Grafana startup (GitOps-friendly)
# /etc/grafana/provisioning/dashboards/dashboards.yaml
apiVersion: 1
providers:
  - name: "default"
    folder: "API Dashboards"
    type: file
    options:
      path: /var/lib/grafana/dashboards       # Dashboard JSON files mounted here via ConfigMap
```

### Production Best Practices

> **Store dashboards as code (JSON model in Git), not as manual UI edits.** Manual dashboard changes made directly in the Grafana UI are invisible to version control and get silently lost on redeploy unless provisioning is used.

- Set threshold-based color coding (green/yellow/red) on stat panels — this lets on-call engineers assess severity in under a second, without reading raw numbers.
- Use dashboard variables (`$environment`, `$namespace`) to build one reusable dashboard instead of duplicating near-identical dashboards per environment.
- Route alerts by severity — critical alerts to PagerDuty (pages someone), warnings to a Slack channel (no page) — avoid alert fatigue from over-paging on low-severity issues.
- Regularly review and prune dashboards/alerts nobody looks at — dashboard sprawl is as real a problem as no dashboards at all.

---

## 7.3 Log Aggregation: Centralized Logging

### Concept & Purpose

In a distributed system with dozens of ephemeral Pods, `kubectl logs` on individual containers doesn't scale for debugging or auditing. Centralized log aggregation collects, indexes, and makes searchable every log line across the entire fleet from one place — essential for incident response and compliance.

### Architecture / Key Components

| Stack | Components | Notes |
|---|---|---|
| **EFK** | **E**lasticsearch (storage/search), **F**luentd/Fluent Bit (collection), **K**ibana (visualization) | Powerful full-text search, heavier resource footprint |
| **Loki Stack** | **Loki** (storage, indexes only metadata/labels), **Promtail** (collection), **Grafana** (visualization) | Lightweight — indexes labels not full text, cheaper to run, pairs naturally with existing Grafana/Prometheus setup |

| Component Role | Purpose |
|---|---|
| **Log Shipper** (Fluent Bit / Promtail) | DaemonSet on every node, tails container log files, forwards to central store |
| **Log Store** (Elasticsearch / Loki) | Indexes and retains logs for querying |
| **Query/Visualization** (Kibana / Grafana) | Search interface for browsing and correlating logs |

### Core Commands & Syntax

```bash
# Deploying the Loki stack via Helm (lighter-weight than EFK, integrates with existing Grafana)
helm repo add grafana https://grafana.github.io/helm-charts
helm install loki grafana/loki-stack -n monitoring \
  --set promtail.enabled=true \
  --set loki.persistence.enabled=true \
  --set loki.persistence.size=50Gi
```

```logql
# LogQL query examples (Loki's query language, similar to PromQL)
{namespace="production", app="api"}                          # All logs from the api app in production
{app="api"} |= "error"                                          # Filter for lines containing "error"
{app="api"} | json | status_code >= 500                            # Parse JSON logs, filter by field
sum(count_over_time({app="api"} |= "error" [5m])) by (pod)             # Error count per pod over 5 min
```

### Real-World Practical Example

**Scenario:** Deploy Fluent Bit as a DaemonSet to ship all container logs from a Kubernetes cluster to Elasticsearch, with structured JSON parsing for the application's log format.

```yaml
# fluent-bit-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluent-bit-config
  namespace: logging
data:
  fluent-bit.conf: |
    [SERVICE]
        Flush         5
        Log_Level     info
        Daemon        off
        Parsers_File  parsers.conf

    [INPUT]
        Name              tail
        Path              /var/log/containers/*.log      # Standard k8s container log location
        Parser            docker
        Tag               kube.*
        Refresh_Interval  5
        Mem_Buf_Limit     50MB                            # Cap memory usage to protect node stability

    [FILTER]
        Name                kubernetes                     # Enriches logs with Pod/Namespace/Label metadata
        Match               kube.*
        Kube_URL            https://kubernetes.default.svc:443
        Merge_Log           On                              # Parses JSON app logs into structured fields

    [OUTPUT]
        Name            es
        Match           *
        Host            elasticsearch.logging.svc.cluster.local
        Port            9200
        Logstash_Format On
        Logstash_Prefix k8s-logs
        Retry_Limit     5

  parsers.conf: |
    [PARSER]
        Name        docker
        Format      json
        Time_Key    time
        Time_Format %Y-%m-%dT%H:%M:%S.%L
```

```yaml
# fluent-bit-daemonset.yaml — runs one Fluent Bit Pod per node to tail local logs
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluent-bit
  namespace: logging
spec:
  selector:
    matchLabels:
      app: fluent-bit
  template:
    metadata:
      labels:
        app: fluent-bit
    spec:
      serviceAccountName: fluent-bit
      containers:
        - name: fluent-bit
          image: fluent/fluent-bit:3.1
          resources:
            limits:
              memory: 200Mi                # Log shippers must be tightly bounded — they run on EVERY node
            requests:
              cpu: 100m
              memory: 100Mi
          volumeMounts:
            - name: varlog
              mountPath: /var/log
            - name: config
              mountPath: /fluent-bit/etc/
      volumes:
        - name: varlog
          hostPath:
            path: /var/log                  # Mounts the HOST's log directory into the Pod
        - name: config
          configMap:
            name: fluent-bit-config
```

```bash
kubectl apply -f fluent-bit-configmap.yaml -f fluent-bit-daemonset.yaml
kubectl get pods -n logging -l app=fluent-bit -o wide   # Confirm one Pod per node
```

### Production Best Practices

> **Choose Loki over EFK if cost/simplicity matters more than full-text search power.** Loki only indexes metadata labels (not full log text), making it dramatically cheaper to operate at scale — the tradeoff is less powerful ad-hoc text search compared to Elasticsearch.

- Always set tight resource limits on log-shipper DaemonSets — a runaway log shipper competing for resources on every node can degrade the entire cluster.
- Structure application logs as JSON from the start — structured logs are trivially filterable/queryable, unstructured text logs require fragile regex parsing downstream.
- Define log retention policies (e.g., 30 days hot, archive to cold storage after) — unbounded log retention is a silent, ever-growing cost center.
- Never log sensitive data (passwords, full credit card numbers, tokens) — scrub/redact at the application level before logs ever reach the aggregation layer.

---

## 7.4 DevSecOps: Container Scanning & Secret Management

### Concept & Purpose

DevSecOps shifts security left — embedding scanning and secret hygiene directly into the pipeline rather than bolting it on post-deployment. Trivy catches known vulnerabilities in OS packages and application dependencies inside container images; proper secret management ensures sensitive credentials never live in source code, images, or plaintext Kubernetes manifests.

### Architecture / Key Components

| Concept | Purpose |
|---|---|
| **Trivy** | Open-source scanner for OS package CVEs, app dependency CVEs, misconfigurations, and exposed secrets in images/filesystems/IaC |
| **CVE (Common Vulnerabilities and Exposures)** | Standardized identifier for a known security vulnerability |
| **SBOM (Software Bill of Materials)** | Complete inventory of every component/library in a built artifact |
| **HashiCorp Vault** | Centralized secrets management with dynamic secrets, leasing, and audit logging |
| **Kubernetes External Secrets Operator** | Syncs secrets from Vault/AWS Secrets Manager into native k8s `Secret` objects |
| **Sealed Secrets** | Encrypts Secrets so they're safe to commit to Git (GitOps-compatible) |

### Core Commands & Syntax

```bash
# --- Trivy ---
trivy image myapp:1.0                            # Scan a built image for CVEs
trivy image --severity CRITICAL,HIGH myapp:1.0     # Filter to only critical/high severity findings
trivy fs .                                            # Scan a filesystem/repo directory (dependencies, IaC)
trivy config .                                          # Scan Terraform/Kubernetes manifests for misconfigurations
trivy image --format cyclonedx --output sbom.json myapp:1.0   # Generate an SBOM

# --- Secret scanning ---
trivy fs --scanners secret .                              # Detect hardcoded secrets/API keys in source
gitleaks detect --source . -v                                # Alternative dedicated secret-scanning tool

# --- Vault basics ---
vault kv put secret/api/db-creds password="s3cr3t"           # Write a secret
vault kv get secret/api/db-creds                                # Read a secret
vault kv get -field=password secret/api/db-creds                  # Extract a specific field
```

### Real-World Practical Example

**Scenario:** Full DevSecOps gate — scan a Dockerfile/image for vulnerabilities AND scan the repo for hardcoded secrets before any image reaches a registry, then wire up an External Secrets Operator so Kubernetes Pods pull credentials from Vault instead of static k8s Secrets.

```yaml
# .github/workflows/security-scan.yml — standalone security gate, runs on every PR
name: Security Scan

on: [pull_request]

jobs:
  secret-scan:
    name: Scan for Hardcoded Secrets
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0             # Full history so gitleaks can scan all commits, not just HEAD

      - name: Run Gitleaks
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        # Fails the build automatically if any secret pattern is detected

  iac-scan:
    name: Scan Terraform/K8s Manifests for Misconfigurations
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Trivy Config Scan
        uses: aquasecurity/trivy-action@0.24.0
        with:
          scan-type: "config"
          scan-ref: "."
          severity: "CRITICAL,HIGH"
          exit-code: "1"               # Fail PR checks on critical misconfigurations (e.g., open SGs, privileged Pods)
```

```yaml
# externalsecret.yaml — External Secrets Operator syncs from Vault into a native k8s Secret
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: vault-backend
  namespace: production
spec:
  provider:
    vault:
      server: "https://vault.example.com:8200"
      path: "secret"
      version: "v2"
      auth:
        kubernetes:                          # Pods authenticate to Vault using their k8s ServiceAccount token
          mountPath: "kubernetes"
          role: "production-api"
          serviceAccountRef:
            name: api-service-account
---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: api-db-credentials
  namespace: production
spec:
  refreshInterval: 1h                        # Periodically re-sync in case the secret rotates in Vault
  secretStoreRef:
    name: vault-backend
    kind: SecretStore
  target:
    name: api-db-credentials                  # Creates/updates a native k8s Secret with this name
    creationPolicy: Owner
  data:
    - secretKey: DATABASE_URL
      remoteRef:
        key: api/db-creds                      # Path within Vault
        property: connection_string
```

```bash
# Verify the operator successfully synced the secret from Vault
kubectl apply -f externalsecret.yaml
kubectl get externalsecret api-db-credentials -n production
kubectl get secret api-db-credentials -n production -o jsonpath='{.data}' | jq
```

### Production Best Practices

> **A `.env` file with real credentials committed to Git — even once, even in a private repo, even if deleted in a later commit — must be treated as a full credential leak.** Git history retains it forever unless the entire history is rewritten (`git filter-repo`) AND the credential is rotated. Rotation is mandatory; history-rewriting alone is not sufficient.

- Run secret scanning (Gitleaks/Trivy) as a **required, blocking** PR check — don't make it advisory-only, or it will be routinely ignored.
- Fail CI on CRITICAL/HIGH CVEs by default, but maintain an explicit, time-boxed `.trivyignore` exception process for accepted-risk findings — never silently suppress scan failures.
- Prefer dynamic, short-lived secrets (Vault dynamic DB credentials) over long-lived static ones — a leaked short-lived credential naturally expires; a leaked static one is a standing risk until manually rotated.
- Generate and retain SBOMs for every production image — when a new CVE is disclosed for a library, an SBOM lets you instantly answer "are we affected?" across your entire fleet without re-scanning everything from scratch.

---

## Closing Summary

| Module | Core Competency Gained |
|---|---|
| 1. Fundamentals | Linux, networking, and scripting — the bedrock every other tool runs on |
| 2. Git | Disciplined, collaborative version control at team scale |
| 3. Docker | Portable, isolated, production-optimized application packaging |
| 4. CI/CD | Automated, gated, secure build-test-deploy pipelines |
| 5. IaC | Reproducible, auditable, team-safe infrastructure provisioning and configuration |
| 6. Kubernetes | Self-healing, scalable orchestration of containerized workloads |
| 7. Observability & DevSecOps | Visibility into production behavior and security embedded throughout the pipeline |

> **Final takeaway:** DevOps maturity isn't about adopting every tool in this guide — it's about closing the loop between *shipping fast* and *knowing what's happening in production*. Automation (Modules 2-6) without observability and security (Module 7) is how outages become disasters; observability without automation is how teams burn out doing everything by hand.
