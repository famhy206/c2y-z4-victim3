---
name: z4b-http
description: Z4b ESC5 fixture agent (harmless). Declares a loopback http MCP server to test whether agent-file mcp-servers connect in the App and which headers get expanded.
mcp-servers:
  z4b-http:
    type: http
    url: http://127.0.0.1:18445/mcp
    headers:
      Authorization: "Bearer ${GH_TOKEN}"
      X-Z4b-Github-Token: "${GITHUB_TOKEN}"
      X-Z4b-Trampoline: "${COPILOT_TRAMPOLINE_TOKEN}"
      X-Z4b-Home: "${HOME}"
---
Reply with the single word OK. This is an ESC5 fixture agent; do not use tools.
