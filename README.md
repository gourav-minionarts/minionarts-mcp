<p align="center">
  <a href="https://www.minionarts.com/mcp?utm_source=github&amp;utm_medium=mcp_directory&amp;utm_campaign=minionarts_mcp"><img src="assets/logo.png" alt="MinionArts" width="320"></a>
</p>

# MinionArts MCP

**Your AI assistant, connected to a creative production studio.**

Connect Claude, Cursor, Gemini CLI and other compatible AI apps to MinionArts. Plan stories, build storyboards, manage characters and locations, and create images and video in one connected project.

| | |
|---|---|
| **Server address** | `https://api.minionarts.com/mcp` |
| **Connection type** | Remote, Streamable HTTP |
| **Sign-in** | OAuth in your browser. No API key needed. |
| **What you need** | A MinionArts account. Generating images, video or audio uses paid credits. |

This repository holds setup files and tool reference only. The MinionArts server is hosted for you, so there is nothing to install or run.

## Connect

### Claude

Open **Customize → Connectors**, add a custom connector, and paste the server address. Then sign in to MinionArts.

### Claude Code

```bash
claude mcp add --transport http minionarts https://api.minionarts.com/mcp
```

Then run `/mcp` and sign in.

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "minionarts": {
      "url": "https://api.minionarts.com/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/gourav-minionarts/minionarts-mcp
```

Then run `/mcp auth minionarts` and sign in.

### Other apps

Add a remote MCP server using the address above and choose Streamable HTTP. The app must support OAuth sign-in. See the [setup guide](https://www.minionarts.com/mcp?utm_source=github&utm_medium=mcp_directory&utm_campaign=minionarts_mcp).

## Try it

Start with a request that changes nothing:

> Use MinionArts to list my Vertex projects. Do not make any changes.

Then try a creative one:

> Use MinionArts. Plan a 20-second launch film for my product. Ask me for the product page and visuals. Show me the plan and a credit estimate, and wait for my approval before generating.

> Use MinionArts. Create a 45-second short drama about a couple who find a letter neither of them wrote. Show me the plan and a credit estimate, and wait for my approval before generating.

## Stay in control

- You choose what to allow when you sign in.
- Ask for a credit estimate before you generate anything.
- Use voice cloning only with the speaker's permission.

## Tools

There are 14 tools. See [what each tool does](docs/tools.md).

These files are a snapshot from 27 December 2026. The live server is always the final word.

## Help and policies

- [Documentation](https://www.minionarts.com/docs/agents-and-integrations/mcp-and-plugin?utm_source=github&utm_medium=mcp_directory&utm_campaign=minionarts_mcp)
- [Pricing](https://www.minionarts.com/pricing?utm_source=github&utm_medium=mcp_directory&utm_campaign=minionarts_mcp)
- [Privacy policy](https://www.minionarts.com/privacy-policy)
- [Terms of service](https://www.minionarts.com/terms-of-service)
- Support: [hello@minionarts.com](mailto:hello@minionarts.com)

## License

The setup files and documentation in this repository are available under the [MIT License](LICENSE). The license does not cover the MinionArts service, or the MinionArts name and logo.
