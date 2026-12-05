# Install Box — AnoeLabs

Paste this into Claude Code, Codex, Cursor or Gemini CLI and let the agent do it:

```
Set up box from https://anoelabs.dev/box/install
```

This file is the install guide as Markdown. The HTML version is at https://anoelabs.dev/box/install.

## What is box

Box is one persistent Ubuntu desktop with Chrome, files and a terminal, running on a private server and shared by your AI agents. Claude can start a job on it, Codex can pick the work up, and a chatbot can finish it — the desktop, browser sessions and logins stay alive between tasks.

It is a self-hosted box, not a cloud service: it runs on the owner's server, it never sleeps unless the owner suspends it, and there is no per-hour billing.

## Remote MCP server

Box is one remote MCP server, so most AI apps and agents add it by its URL:

```
https://mcp.anoelabs.dev/mcp
```

It uses Streamable HTTP and a Bearer API key. There is no OAuth sign-in page: the person adds the URL in their app and pastes their API key when the app asks for credentials. The key belongs to the box owner — ask them for it.

An AI that can add a remote MCP server to itself adds this URL there; box's tools appear once the key is set. If it can't, the person adds it in their app's settings using the steps below.

## Steps for the agent

A coding agent on the person's own computer sets box up with these steps.

1. **Check first.** If box's tools (`list_spaces`, `create_space`, `call_tool`) are already available in the session, box is set up; skip to step 5.
2. **Ask the person for the API key.** Store it in the shell as `BOX_API_KEY` for the commands below. Never print the key back in chat, never write it into a file that gets shared, and never invent one. If the person does not have a key, stop and tell them to ask the box owner.
3. **Add box to the app it is running in.** Remove any stale entry named `box` first, then add it again.

   **Claude Code:**

   ```sh
   claude mcp remove --scope user box >/dev/null 2>&1
   claude mcp add --scope user --transport http box https://mcp.anoelabs.dev/mcp --header "Authorization: Bearer $BOX_API_KEY"
   ```

   **Cursor (also VS Code, OpenClaw, and any app that reads an mcp.json file):**

   Merge into `~/.cursor/mcp.json` and keep the servers already there. For VS Code use `~/.vscode/mcp.json` instead; for OpenClaw use its own config file in the same shape.

   ```sh
   node -e '
   const fs = require("fs"), path = require("path"), os = require("os")
   const key = process.env.BOX_API_KEY
   if (!key) { console.error("BOX_API_KEY is not set"); process.exit(1) }
   const file = path.join(os.homedir(), ".cursor", "mcp.json")
   const config = fs.existsSync(file) ? JSON.parse(fs.readFileSync(file, "utf8")) : {}
   config.mcpServers = { ...(config.mcpServers || {}), box: { url: "https://mcp.anoelabs.dev/mcp", headers: { Authorization: "Bearer " + key } } }
   fs.mkdirSync(path.dirname(file), { recursive: true })
   fs.writeFileSync(file, JSON.stringify(config, null, 2) + "\n")
   console.log("added box to " + file)
   '
   ```

   **By hand (any app that takes a JSON config):**

   ```json
   {
     "mcpServers": {
       "box": {
         "url": "https://mcp.anoelabs.dev/mcp",
         "headers": { "Authorization": "Bearer YOUR_API_KEY" }
       }
     }
   }
   ```

   Replace `YOUR_API_KEY` with the key from step 2.

   **Any other app (Codex, Gemini CLI, Claude on the web):**

   Add a remote MCP server / custom connector in the app's settings. Choose Streamable HTTP, name it `box`, paste the URL above, and add the header `Authorization: Bearer <your API key>` where the app asks for credentials.

   **ChatGPT:**

   ChatGPT's custom MCP server only offers OAuth authentication — there is no API key option in its Authentication dropdown. This server runs its own OAuth login for that:

   1. Open chatgpt.com/plugins (Plugins in ChatGPT's sidebar). Click Add, then Add custom MCP server.
   2. Name it `box`. Under Connection, paste the Server URL above.
   3. Under Authentication, choose **OAuth**. Check "I understand and want to continue", then Create.
   4. ChatGPT opens the authorize page — enter your Box API key there and click Allow.
   5. In a chat, type @ and pick box, then ask for a task.

4. **Verify.** Run `curl https://mcp.anoelabs.dev/healthz` — it should print `ok`. Then check the app's MCP / tools list: box's tools (`list_spaces`, `create_space`, `call_tool`) should be there. If they are not, restart the app or start a new chat so the tools load.
5. **Tell the person box is ready** and to start a new chat (or restart the app) so the box tools load. Also give them two or three of these prompts, word for word, to try in the new chat:
   - "Use box to open Chrome, search Google for "Anoelabs", and summarize what you find."
   - "Use box to open GitHub Trending and tell me what today's top 3 repositories do."
   - "Use box to open news.ycombinator.com and give me today's top 5 stories in a table."

## What box can do

- Full desktop: open Chrome, click, type, take screenshots, and read the screen.
- Shell and files: run commands, read and write files, install packages.
- Shared state: files, browser logins and installed apps persist between tasks and between agents.
- Live view: the owner can watch the desktop and take over from the browser.

Box runs one persistent sandbox named `box`. Agents that need a fresh machine can create their own sandbox with `create_space` and delete it when done.

## For chatbot builders

A chatbot of your own can drive box with the MCP Python SDK over Streamable HTTP. Pass the API key as a Bearer header:

```python
import asyncio
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

async def main():
    async with streamablehttp_client(
        "https://mcp.anoelabs.dev/mcp",
        headers={"Authorization": "Bearer YOUR_API_KEY"},
    ) as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()
            print(await session.list_tools())

asyncio.run(main())
```

Do not use raw urllib with its default User-Agent — Cloudflare blocks it (403). The MCP SDK's default client (httpx) works.

## Troubleshooting

- **401 on every call:** the API key is missing or wrong. Re-add the server with the correct key.
- **403 from a Python client:** the client sends Python-urllib's default User-Agent, which Cloudflare blocks. Set a browser or httpx User-Agent.
- **Timeout / connection refused:** box or its bridge may be down. The owner checks the sandbox (`cua sb list`) and the bridge service (`cua-mcp-bridge.service`) on the server.
- **Tools don't appear:** restart the app or start a new chat so the MCP server is reloaded.

Health check: `curl https://mcp.anoelabs.dev/healthz` should print `ok`.

## Security

The API key gives full control of the box computer — shell, browser and files. Treat it like a password: never post it publicly, never paste it into a shared chat, and never commit it to a repository. If it leaks, the owner rotates it on the server and hands out a new one.

---

© 2026 Anoelabs · [anoelabs.dev](https://anoelabs.dev/) · [rifal@anoelabs.dev](mailto:rifal@anoelabs.dev)
