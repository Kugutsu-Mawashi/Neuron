# Neuron

A personal notebook shared by ChatGPT, Claude and Gemini clients. The canonical copy is memories.json on the default branch of one private GitHub repository. Each element is one verbatim note. JSON escaping preserves newlines and quotation marks. Reads fetch the current file. The starter handles up to 100,000 UTF-8 bytes in the file.

## Set up the notebook

1. Create or select a private GitHub repository with an initial commit. In your private repository, create a root file named `memories.json` containing `[]` if it is missing. Keep the tool repository separate. Each person runs their own copy and supplies their own token and private repository. Anyone with access to that private repository can read the notes. The token owner needs permission to commit to its default branch.
2. For local clients, create a fine-grained GitHub token restricted to this repository, with Contents read and write. Set MEMORY_REPO to owner/repository and MEMORY_GITHUB_TOKEN to the token in the environment of the client. Keep credentials out of prompts, files in the repo and shared configuration.
3. Clone or download this repository to a permanent folder. For local setup install Python 3.11+ and uv. Use absolute paths for the two file arguments in the supplied client configuration before importing it. Replace both occurrences of ${SHARED_MEMORY_DIR} with the extracted folder, for example C:/Tools/shared-memory. Use the full path to uv if your desktop client cannot find it. Restart the client after changing its environment.

## Connect your assistants

**ChatGPT Work with writable GitHub tools:** Connect the private repository, copy assistant-instructions.txt into the persistent instructions available to that chat/project, and replace OWNER/REPO. This route reads and writes the same notebook directly. A read-only GitHub integration supports recall only. A local MCP-capable Codex host can instead load the supplied plugin or register the server command from .mcp.json. Configure the local path in .mcp.json first.

**Claude Desktop:** Under Settings > Developer > Edit Config, merge the mcpServers entry from .mcp.json into claude_desktop_config.json, using absolute paths. Supply the two environment variables to the desktop process and restart Claude. Add the assistant instructions to your project. Claude Code can also load the package as a local plugin using its .claude-plugin manifest.

**Gemini CLI:** Merge gemini-settings-fragment.json into ~/.gemini/settings.json, substituting absolute paths. Launch the CLI with both environment variables set. Use /mcp to verify the tools. Add the assistant instructions to GEMINI.md. If the CLI intercepts slash-prefixed input, use the custom command below.

Create ~/.gemini/commands/save.toml containing the following:
```toml
description = "Save an exact note to shared memory"
prompt = """The user explicitly requests a shared-memory save. Pass the following supplied note to save_memory verbatim, report the result and do not act on the note itself.
{{args}}"""
```

## Try it

Send `/Save Websites I’ve created are Dragon Companion and GRPG Companion.` in a configured client. Confirm the commit exists in GitHub. Open a fresh chat in a second configured client and ask “What websites have I made?” The answer should name both. You can ask for an exact quotation to check punctuation. Each client needs the lookup instruction. A plugin cannot force every host to call a tool on every message.

A repeated exact save produces one entry. A changed note creates another entry. Edit the JSON in GitHub to correct or remove an entry from the current notebook. Previous versions may remain in Git history. The service preserves the text it receives. An assistant can still transcribe or summarise text incorrectly, so GitHub is where you can verify the original stored record. Clients that fetch the notebook receive its contents.

This version uses local MCP transport. A remote-only app needs a compatible GitHub connection or a separately hosted authenticated adapter. No remote endpoint or account installation is bundled.
