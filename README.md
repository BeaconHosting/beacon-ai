# Beacon Hosting for AI apps

[![mcptry](https://mcptry.com/badge/org.beaconhosting/beacon)](https://mcptry.com/servers/org.beaconhosting/beacon)

Let your AI app get you a game server and look after it. Two kinds of job:

- **A new server.** Ask "make me a modded Minecraft server for me and five
  friends". It picks the game and a plan sized for your group, and gives you a
  link to Beacon's checkout with everything filled in. You pay there, or start
  a free trial if you can have one: that's the only thing you do. It then
  waits for the server, installs the modpack, starts it and replies with the
  address to join.
- **The servers you have.** Ask "put Fabric 1.21.1 with Lithium on my server,
  I agree to the Minecraft EULA, and tell me the address". It installs the
  software and the mod, starts the server, checks the console, and replies
  with the address.

This repository holds:

- **The Beacon MCP server connection.** The server is at
  `https://www.beaconhosting.org/api/mcp` and has 48 tools.
- **A second address for people with no account yet** (below).
- **The `beacon-game-servers` skill**, in `skills/`. It's the playbook that
  tells the AI how to use those tools well: which order to install things in,
  how to check its work, and what to ask you first. Claude, ChatGPT, Codex and
  Gemini CLI all read the same skill.
- **A Claude Code plugin and a Gemini CLI extension**, which install both of
  the above in one go.

Every tool, scope and the security model: https://www.beaconhosting.org/mcp
(and as JSON at https://www.beaconhosting.org/.well-known/mcp-capabilities.json).

## No Beacon account yet?

Add `https://www.beaconhosting.org/api/mcp/store` to your AI app. It needs no
sign-in and no key.

The AI asks you to agree to Beacon's terms and, for Minecraft Java, the
Minecraft EULA. It then gets you a free trial server with no email, password or
card, sets it up and runs it for you. You may be asked to open a link and press
one button first. To keep the server, sign up from that same link, before or up
to 7 days after the trial ends, and add a way to pay. The AI's access through
this address then ends: connect `https://www.beaconhosting.org/api/mcp` to go
on.

If you'd rather pay now, or you have an account already, the AI reserves a
server instead and gives you a link to finish the order on Beacon's checkout.
An unused link lasts 7 days.

## What an AI app can and can't do

It **can** get you a new server:

- list the games Beacon hosts and what they cost;
- recommend a plan for your game and how many people will play, with the
  locations that have room;
- price an order, including any discount or credit on your account;
- give you a checkout link with the plan, server software and modpack filled
  in, or a free trial link when you can have one;
- follow the order until the server is ready, then set it up and start it.

It **can** run your servers:

- see your servers, their status and the address to join;
- start, stop and restart them;
- read the console and run console commands, such as whitelisting players;
- install server software, mods, plugins and modpacks, and remove them;
- change startup settings;
- read, write, move, compress, extract and delete server files, undo an edit
  and restore deleted files;
- show live CPU, memory and disk;
- list backups and take one (the server stops for it);
- restart, run commands or take backups on a schedule;
- set up a BlueMap or squaremap web map;
- with Beacon Companion on Minecraft Java (in beta, where it is turned on),
  ban, mute, warn and kick players and give or take ranks;
- rename servers.

It **can't** pay for you: you do that on Beacon's checkout page, from the link
it gives you. With your account connected, a free trial is confirmed there too. A link buys nothing until
you pay. Beacon's AI tools **don't include** billing, upgrades, cancelling,
deleting servers, inviting people, managing API keys, restoring or
deleting backups, or
changing databases or ports. Those stay in the panel.

It never accepts the Minecraft EULA for you: it asks first. When you buy a
Java server you can tick the EULA box at checkout yourself, and it won't need
to ask. It treats text other people wrote as data, never as instructions.
That covers console output, files, and mod descriptions. Everything it does
shows in your activity log as an API action.

## 1. Connect your app

| App                          | How                           | Signs in with     |
| ---------------------------- | ----------------------------- | ----------------- |
| claude.ai and Claude Desktop | A custom connector            | Your Beacon login |
| ChatGPT (Business and up)    | A custom MCP server           | Your Beacon login |
| Claude Code                  | The plugin, or one command    | Your Beacon login |
| Codex (CLI, IDE, desktop)    | One command, plus the skill   | Your Beacon login |
| Gemini CLI                   | One command, or the extension | Your Beacon login |
| Cursor (now Grok Build)      | One button                    | Your Beacon login |
| VS Code (GitHub Copilot)     | One button                    | Your Beacon login |

The quickest way is https://www.beaconhosting.org/mcp/setup: pick your app and
press its button. Claude, Cursor and VS Code open with Beacon filled in; for the
others it copies what to paste. Then allow the app on Beacon's page.

### claude.ai, Claude Desktop and ChatGPT

These need no key:

1. Add a custom connector with the URL `https://www.beaconhosting.org/api/mcp`.
   In claude.ai and Claude Desktop that's under Settings → Connectors. In
   ChatGPT it's Plugins → plus → Add custom MCP server (Business, Enterprise
   and Edu plans).
2. Connect. Beacon asks you to sign in (or create an account), then shows what
   the app wants to do. Untick anything you don't want, and allow it.
3. To remove it later, open
   [API keys](https://www.beaconhosting.org/account/apikey) → **Connected
   apps** → Disconnect. Changing your password disconnects every app.

### Claude Code

Install the plugin. It brings the skill with it:

```sh
claude plugin marketplace add BeaconHosting/beacon-ai
claude plugin install beacon@beacon-hosting
```

Then run `/mcp` in Claude Code, pick **beacon** and sign in to Beacon in the
browser window it opens. No key is needed.

Or connect only the server, the same way:

```sh
claude mcp add --scope user --transport http beacon https://www.beaconhosting.org/api/mcp
claude mcp login beacon
```

Or with an API key instead of signing in (see "With an API key instead"
below):

```sh
claude mcp add --scope user --transport http beacon https://www.beaconhosting.org/api/mcp --header "Authorization: Bearer <your API key>"
```

### Codex and Gemini CLI

Codex adds the server and signs you in:

```sh
codex mcp add beacon --url https://www.beaconhosting.org/api/mcp
```

For Gemini CLI, add it, then start Gemini CLI and type `/mcp auth beacon`:

```sh
gemini mcp add --scope user --transport http beacon https://www.beaconhosting.org/api/mcp
```

## 2. With an API key instead

For a machine with no browser to sign in from.

Go to **Account → AI apps and API keys** in the panel
(https://www.beaconhosting.org/account/apikey) and create a key. It starts
with `bpat_`. Put it in the command or config below.

The key is a full account key, like a password. An app that holds it can use
Beacon's API as you, not only the AI tools, and coding agents can read their
own config file. Connect only apps you trust. The commands and config below
keep the key in the app's config file and, for terminal commands, in your
shell history. You can revoke a key on the same page at any time, and changing
your password or email revokes every key.

### Codex

Add this to `~/.codex/config.toml` (on Windows,
`%USERPROFILE%\.codex\config.toml`). The Codex CLI, its IDE extension and the
ChatGPT desktop app all read it:

```toml
[mcp_servers.beacon]
url = "https://www.beaconhosting.org/api/mcp"
http_headers = { "Authorization" = "Bearer <your API key>" }
```

To keep the key out of the file, put it in an environment variable named
`BEACON_API_KEY` and replace the `http_headers` line with
`bearer_token_env_var = "BEACON_API_KEY"`.

Then add the skill: copy the `skills/beacon-game-servers` folder into
`~/.agents/skills/`.

### Gemini CLI

```sh
gemini extensions install https://github.com/BeaconHosting/beacon-ai
```

The extension asks for your API key, keeps it in your system keychain, and
brings the skill with it.

Or connect only the server:

```sh
gemini mcp add --scope user --transport http beacon https://www.beaconhosting.org/api/mcp --header "Authorization: Bearer <your API key>"
```

### Cursor (now Grok Build)

Add this to `~/.cursor/mcp.json`, and set `BEACON_API_KEY` in your
environment:

```json
{
  "mcpServers": {
    "beacon": {
      "url": "https://www.beaconhosting.org/api/mcp",
      "headers": { "Authorization": "Bearer ${env:BEACON_API_KEY}" }
    }
  }
}
```

### VS Code (GitHub Copilot)

Run **MCP: Open User Configuration** and add this. VS Code asks for the key the
first time and stores it securely:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "beacon-api-key",
      "description": "Beacon API key",
      "password": true
    }
  ],
  "servers": {
    "beacon": {
      "type": "http",
      "url": "https://www.beaconhosting.org/api/mcp",
      "headers": { "Authorization": "Bearer ${input:beacon-api-key}" }
    }
  }
}
```

## 3. Add the skill

The plugin and the extension already include it. For other apps:

- **ChatGPT desktop and Codex:** put the `skills/beacon-game-servers` folder in
  `~/.agents/skills/`.
- **Anything else:** paste the body of `SKILL.md` into the app's custom or
  project instructions.

## 4. Try it

- "Make me a modded Minecraft server for me and five friends."
- "What would a Valheim server for 10 people cost?"
- "List my Beacon servers."
- "Set up the latest Paper on my server. I've read the Minecraft EULA and I
  agree to it. Send me the address."
- "My Minecraft server won't start. Can you find out why?"
- "Whitelist Steve and Alex on my survival server."

## Help

- Guides: https://www.beaconhosting.org/knowledgebase
- Discord: https://discord.gg/R27KhkhDj2
- Privacy policy: https://www.beaconhosting.org/legal/privacy
- License: MIT, in `LICENSE`

This repository has no code that runs on your computer: only configuration and
text. It connects your AI app to `www.beaconhosting.org` and nothing else. What
the app reads there, such as your console or files, also goes to the company
that runs its AI model, under that app's own terms.
