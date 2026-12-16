# AETHER Remote

Simple local dashboard for the AETHER API.

## Run

1. Start AETHER API (from `AETHER` project):

```bash
cd /Users/zeru/Downloads/AETHER
./scripts/run_server.sh
```

2. Serve this dashboard:

```bash
cd /Users/zeru/Downloads/Aether_Remote
python3 -m http.server 5173
```

3. Open:

- http://127.0.0.1:5173

The dashboard calls the AETHER API at `http://127.0.0.1:8000` by default. You can change the API base in the top bar.

## Features

- Health / model / LoRA status
- Memory status
- MCP status
- Tool list + tool call
- Job queue + enqueue + retry
- Chat test (`/chat`)
- Auto refresh
