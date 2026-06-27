# AWS API MCP Server — Local STDIO Setup

A reproducible configuration for running the [AWS API MCP Server](https://github.com/awslabs/mcp/tree/main/src/aws-api-mcp-server) locally over STDIO, so any MCP-aware client — Kiro, Cursor, Claude Desktop, VS Code, Cline, Continue, etc. — can query AWS APIs across all regions using your local AWS credentials.

This setup is configured for:

- **Account**: `708895069383` (via AWS profile `default`)
- **Default region**: `ap-south-1` (every other region remains queryable per-command)
- **Mode**: `READ_OPERATIONS_ONLY=true` — all write APIs blocked at the MCP layer

> All commands in this guide are written to run from any terminal: VS Code's integrated terminal, iTerm, Terminal.app, or PowerShell on Windows. Pick the snippet for your OS where alternatives are shown.

## What this gives you

Once connected, you can ask the assistant natural-language questions and it will translate them into validated AWS CLI calls. Examples:

- "List all running EC2 instances in ap-south-1 and us-east-1"
- "Show CloudFormation stacks in ROLLBACK_COMPLETE state across all regions"
- "Which Lambda functions errored in the last 24h?"
- "Give me a service-by-service inventory of account 708895069383"

## Prerequisites

| Requirement | Why |
|---|---|
| macOS / Linux / Windows | Tested on macOS (darwin/arm64) |
| A terminal (VS Code integrated terminal, iTerm, Terminal.app, PowerShell, etc.) | Run the install commands |
| AWS CLI v2 | Verify credentials, SSO login |
| An AWS profile (SSO or static keys) | The MCP server inherits these credentials |
| An MCP-compatible client | Kiro, Cursor, Claude Desktop, VS Code with MCP, Cline, Continue, etc. |

You do **not** need Python 3.10+ installed system-wide. `uv` provides its own managed Python runtime.

## Deployment steps

### 1. Clone or download this repo

```bash
git clone <repo-url> aws-mcp
cd aws-mcp
```

Or download the ZIP and `cd` into the extracted folder. Every command below assumes you're in this folder.

### 2. Install `uv` / `uvx`

`uvx` is the launcher that runs the MCP server in an isolated, managed Python environment.

**macOS (Homebrew):**

```bash
brew install uv
```

**macOS / Linux (official installer, no Homebrew):**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows (PowerShell):**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Verify (any terminal):

```bash
uvx --version
```

If the command isn't found, open a fresh terminal so it picks up the updated `PATH`.

### 3. Configure AWS credentials

Skip this step if you already have a working AWS profile.

**SSO (recommended):**

```bash
aws configure sso
# Follow the prompts. Name the profile (e.g., "default")
aws sso login --profile default
```

**Static access keys:**

```bash
aws configure --profile default
```

Verify the credentials resolve to the right account:

```bash
aws sts get-caller-identity --profile default
```

Expected output contains `"Account": "708895069383"` (or your own account ID — adjust `mcp.json` accordingly).

### 4. Install the MCP config into your client

`mcp.json` in this folder is the canonical config. Drop it into your client's MCP settings file. Pick the section for your client below.

#### Kiro

**macOS / Linux:**

```bash
mkdir -p ~/.kiro/settings
cp mcp.json ~/.kiro/settings/mcp.json
```

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.kiro\settings" | Out-Null
Copy-Item mcp.json "$env:USERPROFILE\.kiro\settings\mcp.json"
```

#### Cursor

**macOS / Linux:**

```bash
mkdir -p ~/.cursor
cp mcp.json ~/.cursor/mcp.json
```

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.cursor" | Out-Null
Copy-Item mcp.json "$env:USERPROFILE\.cursor\mcp.json"
```

If you already have other servers in `~/.cursor/mcp.json`, merge the `mcpServers` entry from this file rather than overwriting.

#### Claude Desktop

**macOS:**

```bash
mkdir -p "$HOME/Library/Application Support/Claude"
cp mcp.json "$HOME/Library/Application Support/Claude/claude_desktop_config.json"
```

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force -Path "$env:APPDATA\Claude" | Out-Null
Copy-Item mcp.json "$env:APPDATA\Claude\claude_desktop_config.json"
```

**Linux:**

```bash
mkdir -p ~/.config/Claude
cp mcp.json ~/.config/Claude/claude_desktop_config.json
```

Merge the `mcpServers` block if the file already exists.

#### VS Code (with the MCP extension or built-in MCP support)

Add the `mcpServers` block to your VS Code MCP settings. You can open it from the command palette: **MCP: Open User Configuration** (or **MCP: Open Workspace Configuration** to scope it to a project).

Alternatively, copy directly:

**macOS:**

```bash
mkdir -p "$HOME/Library/Application Support/Code/User"
cp mcp.json "$HOME/Library/Application Support/Code/User/mcp.json"
```

**Linux:**

```bash
mkdir -p ~/.config/Code/User
cp mcp.json ~/.config/Code/User/mcp.json
```

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force -Path "$env:APPDATA\Code\User" | Out-Null
Copy-Item mcp.json "$env:APPDATA\Code\User\mcp.json"
```

#### Cline, Continue, or other MCP clients

Each client has its own settings file. Open your client's MCP settings, paste the `mcpServers` object from this repo's `mcp.json`, and save. The config shape is identical across MCP clients.

### 5. Reconnect or restart the client

| Client | How to reload |
|---|---|
| Kiro | Open MCP Server view → reconnect, or `MCP: Reconnect` from command palette |
| Cursor | Settings → MCP → toggle the server off and on, or restart Cursor |
| Claude Desktop | Quit and relaunch the app |
| VS Code | `Developer: Reload Window`, or restart VS Code |
| Cline / Continue / others | Reload server list from the client's UI |

The first launch downloads the `awslabs.aws-api-mcp-server` package via `uvx` (a few seconds, one-time). Subsequent launches are instant.

> Run `uvx awslabs.aws-api-mcp-server@latest`

## For Claude desktop
Open Settings → Developer → Edit Config (this opens claude_desktop_config.json), and add this under mcpServers:
```bash
{
  "mcpServers": {
    "awslabs.aws-api-mcp-server": {
      "command": "uvx",
      "args": ["awslabs.aws-api-mcp-server@latest"],
      "env": {
        "AWS_REGION": "us-east-1",
        "AWS_API_MCP_PROFILE_NAME": "default",
        "READ_OPERATIONS_ONLY": "true"
      }
    }
  }
}
```
Then fully quit and restart Claude desktop. The server's tools should appear once it connects.

![alt text](image.png)


### 6. Verify it works

Ask the assistant in your client:

> Run `sts get-caller-identity` and confirm the account.

You should see a response containing the AWS account ID. If yes, you're live.

You can also sanity-check from the terminal without the client by running the server briefly — it will block waiting for MCP input, which means it started OK:

```bash
# Press Ctrl+C after a couple of seconds; no error means it's good
AWS_API_MCP_PROFILE_NAME=default \
AWS_REGION=ap-south-1 \
READ_OPERATIONS_ONLY=true \
uvx awslabs.aws-api-mcp-server@latest
```

## Configuration reference

All knobs live in `mcp.json` under `env`:

| Variable | Default here | Purpose |
|---|---|---|
| `AWS_API_MCP_PROFILE_NAME` | `default` | Which AWS profile from `~/.aws/config` to use |
| `AWS_REGION` | `ap-south-1` | Region used when a CLI command omits `--region`. Other regions remain queryable by passing `--region` per call (the model does this automatically when you mention a region) |
| `READ_OPERATIONS_ONLY` | `true` | Blocks every non-read AWS API at the MCP layer. Recommended on. Set to `false` to allow writes |
| `AWS_API_MCP_WORKING_DIR` | (unset) | Filesystem sandbox for commands like `aws s3 cp`. Defaults to a platform temp directory |
| `AWS_API_MCP_ALLOW_UNRESTRICTED_LOCAL_FILE_ACCESS` | `workdir` (server default) | `workdir` / `unrestricted` / `no-access` |

For the full list see the [upstream README](https://github.com/awslabs/mcp/blob/main/src/aws-api-mcp-server/README.md#%EF%B8%8F-configuration-options).

## Enabling writes (when you actually need them)

Default config blocks writes. To enable, edit the `mcp.json` that you copied into your client's settings folder (see paths in step 4) and either:

- **Remove** `"READ_OPERATIONS_ONLY": "true"`, or
- **Set** it to `"false"`.

Then reload the MCP server in your client (step 5). The underlying IAM permissions on the profile still apply — if the profile is bound to a role like `AdministratorAccess`, writes will succeed once unblocked. Consider using a less-privileged profile for write-mode work.

## Security notes

- **Single-user, local STDIO only.** This config is not designed for multi-tenant or networked use.
- **Credentials live in your AWS profile**, not in this repo. Never commit `~/.aws/credentials` or session tokens.
- **IAM is the primary control.** `READ_OPERATIONS_ONLY` is a useful belt-and-suspenders, but a least-privilege role is the real boundary. Prefer a profile bound to `ReadOnlyAccess` (or a custom scoped policy) over relying on the env flag.
- **Prompt injection risk.** Avoid asking the assistant to act on the contents of untrusted data sources (e.g., CloudWatch logs containing user input).
- **Logs** are written by the MCP server to `~/.aws/aws-api-mcp/aws-api-mcp-server.log`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ExpiredToken` errors | SSO session expired | `aws sso login --profile default` |
| MCP server fails to start | `uvx` not on PATH for the client | Restart the client after installing `uv`; on macOS verify `which uvx` from a fresh shell |
| "No such profile" | Wrong profile name in `mcp.json` | Update `AWS_API_MCP_PROFILE_NAME` or rename your profile |
| Writes rejected unexpectedly | `READ_OPERATIONS_ONLY=true` is set | Remove or set to `false`, then reload the MCP server |
| First call is slow | `uvx` is downloading the server package | Subsequent calls are fast; cache lives in `~/Library/Caches/uv` (macOS), `~/.cache/uv` (Linux), `%LOCALAPPDATA%\uv\cache` (Windows) |

## Files

```
.
├── README.md     # This file
├── mcp.json      # MCP server configuration
└── .gitignore
```

## References

- [AWS API MCP Server (upstream)](https://github.com/awslabs/mcp/tree/main/src/aws-api-mcp-server)
- [AgentCore deployment guide](https://github.com/awslabs/mcp/blob/main/src/aws-api-mcp-server/DEPLOYMENT.md) — for hosted/remote deployments
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [boto3 credential resolution](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/credentials.html#configuring-credentials)
