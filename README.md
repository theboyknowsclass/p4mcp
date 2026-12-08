# p4mcp-cli

Command-line front end for Perforce's [P4 MCP Server](https://github.com/perforce/p4mcp-server): starts it over stdio, runs one request, prints the result.

## Install

```powershell
python -m venv C:\tools\p4mcp
C:\tools\p4mcp\Scripts\python.exe -m pip install p4mcp-server
copy p4mcp-call.py, p4mcp_patches.py, p4mcp.example.json C:\tools\p4mcp\
cd C:\tools\p4mcp; copy p4mcp.example.json p4mcp.json   # then edit
p4 login -a
```

Python 3.11+.

## Upgrade

```powershell
C:\tools\p4mcp\Scripts\python.exe -m pip install --upgrade p4mcp-server
C:\tools\p4mcp\Scripts\python.exe C:\tools\p4mcp\p4mcp_patches.py   # re-apply patches
```

- pip upgrade removes the patches; Cline starts the exe directly, so run the second line.
- Each patch should say `ok` or `applied`; `skipped` = upstream changed that line, so update the patch.
- Then restart the `p4` server in Cline (**MCP Servers** → **Installed** → restart).
- New `p4mcp_patches.py` / `p4mcp-call.py` from this repo: copy into `C:\tools\p4mcp\`, run the second line.

## Config (`p4mcp.json` next to the script, or `--config <path>`)

| Key | Meaning |
| --- | --- |
| `P4PORT`, `P4USER`, `P4CHARSET` | server env vars |
| `defaultClient`, `clients` | default workspace; short aliases |
| `toolsets` | files, changelists, shelves, workspaces, jobs, reviews, streams, p4dam |
| `readonly` | `true` disables every modify_* tool |
| `caBundle`, `sslVerify` | Swarm API TLS: CA bundle path; `sslVerify: false` disables verification |
| `maxResults` | `--max-results` |
| `logDir` | server log folder (default `logs`) |
| `env` | extra server env vars |

## Usage

```powershell
python p4mcp-call.py --list                               # tools
python p4mcp-call.py --schema query_reviews               # input schema
python p4mcp-call.py --call query_server --args '{"action":"server_info"}'
python p4mcp-call.py --call query_reviews --args-file my-reviews.json
python p4mcp-call.py --client other --call query_changelists --args-file pending.json
```

- Use `--args-file` from PowerShell (inline JSON gets mangled).
- `--raw` prints the JSON-RPC result.
- Exit codes: 0 ok, 1 tool error, 2 usage/server failure.
- Check server patches: `python p4mcp_patches.py --check` (re-applied on every start).

## Cline

1. Do **Install** above.
2. `p4 -p ssl:perforce.example.com:1666 -u your.user login -a`
3. Cline → **MCP Servers** → **Installed** → **Configure MCP Servers**, add:

```json
{
  "mcpServers": {
    "p4": {
      "command": "C:\\tools\\p4mcp\\Scripts\\p4mcp-server.exe",
      "args": [
        "--toolsets", "files", "changelists", "shelves", "workspaces", "jobs", "reviews", "streams",
        "--log-dir", "C:\\tools\\p4mcp\\logs"
      ],
      "env": {
        "P4PORT": "ssl:perforce.example.com:1666",
        "P4USER": "your.user",
        "P4CLIENT": "your.user_main_ws"
      },
      "disabled": false,
      "timeout": 120
    }
  }
}
```

4. Save. The `p4` entry in Cline's **MCP Servers** shows a green dot.
5. Test: "list my pending changelists".

- Add `"--readonly"` to `args` to disable modify_* tools.
- Not starting: check the log folder and `p4 login -s`.

## License

MIT
