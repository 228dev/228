# 228.dev MCP Server

228.dev is a catalog of mobile UI elements, built as complete design systems, that your coding agent installs into your app as source code.

![Three phones: a banking app, a ride being booked over a city map and a smart home app in dark mode](assets/228-designs.jpg)

Connect 228.dev to Claude Code, Codex or Grok Build and bring any design straight into your app. Your agent finds designs for you, saves them to folders you can try on your phone, and adds the code to your project.

Designs come as source code for React Native, Jetpack Compose, Flutter and SwiftUI, and `get_item` shows which of these each design is available in.

[Website](https://228.dev) · [Getting started](https://228.dev/getting-started) · [Catalog](https://228.dev/elements) · [Security](SECURITY.md) · [Support](SUPPORT.md)

## Installation

The server is hosted at `https://mcp.228.dev`. There is no API key to manage and nothing to run on your computer.

### Prerequisites

1. A client that supports remote MCP servers, such as Claude Code, Codex or Grok Build.
2. A 228.dev account to search the full catalog, save designs and install code. Follow the sign-in prompt in your client.
3. A React Native, Jetpack Compose, Flutter or SwiftUI project to install designs into.

### Claude Code

```bash
claude mcp add --transport http --scope user 228 https://mcp.228.dev
claude mcp login 228
```

Or install the plugin, which adds the server together with a skill for finding and installing designs. Use the plugin or the commands above, not both.

```text
/plugin marketplace add 228dev/mcp
/plugin install 228@228dev
```

### Codex

```bash
codex mcp add 228 --url https://mcp.228.dev
codex mcp login 228
```

### Grok Build

In the terminal:

```bash
grok mcp add --transport http 228 https://mcp.228.dev
```

In the desktop app, add the [configuration below](#other-clients) to `~/.cursor/mcp.json`.

### Claude

Open Settings, then Connectors, choose Add custom connector and paste:

```text
https://mcp.228.dev
```

### Other clients

Any client that supports Streamable HTTP and OAuth can use this configuration. Some clients also ask for `"type": "http"`.

```json
{
  "mcpServers": {
    "228": {
      "url": "https://mcp.228.dev"
    }
  }
}
```

Your agent can also set this up for you. The line to give it is on the [getting started page](https://228.dev/getting-started).

## Example prompts

Open the app you are building and ask your agent:

```text
Find me a tab bar on 228.dev and add the one I choose to this app.
```

```text
Show me what is in my 228.dev folders.
```

```text
Find a settings page on 228.dev and tell me which color schemes it comes in.
```

## Tools

Your client lists the tools available for your connection. If your client handles sign-in, you may not see `sign_in`. Some connections also omit `get_checkout_link`.

| Tool | What it does | Access |
| --- | --- | --- |
| `search_catalog` | Finds elements and pages and shows their prices in credits | Read |
| `quote_items` | Checks the cost of selected versions and gives a quote ID for a single version | Read |
| `get_item` | Shows a design's version, frameworks, states and color schemes | Read |
| `list_projects` | Lists the projects you use to group folders | Read |
| `list_folders` | Lists your folders, optionally filtered by project | Read |
| `open_folder` | Shows the designs in a folder and the version you saved for each | Read |
| `get_preview_selection` | Checks which design you chose on your phone | Read |
| `get_implementation_guide` | Returns setup steps for a version you own or a folder of owned versions | Read |
| `get_account` | Shows your plan and the credits you have left | Read |
| `get_checkout_link` | Gives you a link to add credits. You pay on the page it opens | Read |
| `sign_in` | Gives you a link to sign in, for agents that run commands | Write |
| `create_project` | Creates a project to group folders for one app | Write |
| `move_folder` | Assigns a folder to a project or removes it from that project | Write |
| `create_folder` | Saves up to 25 designs in a new folder | Write |
| `add_to_folder` | Adds up to 25 designs at a time to an existing folder | Write |
| `start_folder_preview` | Opens a temporary phone preview of an existing folder | Write |
| `submit_catalog_request` | Sends a request for a design, once you confirm it | Write |
| `install_item` | Gets the source code for one version of a design | Write |
| `install_folder` | Gets the saved versions of all designs in a folder of up to 25 items | Write |

Every tool carries the Model Context Protocol annotations that tell your client whether it reads or writes, so your client can ask before it acts.

## How an install works

Saving a design or choosing it on your phone costs no credits. The first install of a version uses credits. You can download that same version again at no extra cost.

1. Tell your agent which design or folder to install. Your agent checks the cost with `quote_items` for one version or `open_folder` for a folder. Confirm the versions, framework and total. Paid installs need the matching `quoteId` within 15 minutes. A changed or expired quote needs fresh approval.
2. The server returns a private download link on `mcp.228.dev`. It expires after 15 minutes. If it expires, ask your agent for the same version again.
3. Your agent checks the archive and follows the installation steps for your framework. In React Native, the files go into `src/228`. Your agent asks before replacing files you have changed.
4. Your agent identifies any missing packages and asks before adding them.

The code is then yours to read and edit like the rest of your app.

## Troubleshooting

### The sign-in page does not open

In Claude Code, run `claude mcp login 228`, or run `/mcp` inside a session and authenticate 228. In Codex, run `codex mcp login 228`. Check that the approval page is on `app.228.dev` and names the client you want to connect.

### The tools do not appear

Start a new session after you connect, because most clients load tools when a session starts. Then check that the server is listed, with `claude mcp list` or `codex mcp list`, and that its address is `https://mcp.228.dev`.

### An install says there are not enough credits

Ask your agent to check your balance with `get_account`. If your connection offers `get_checkout_link`, you can ask for a link to add credits. You complete the payment yourself. Plans are on the [pricing page](https://228.dev/pricing).

### Disconnect or remove

Disconnect an agent from your [dashboard](https://app.228.dev/dashboard/mcp). To remove the server from a client, run `claude mcp remove 228 --scope user` or `codex mcp remove 228`, or delete the `228` entry from the client's configuration file. To remove the plugin, run `/plugin uninstall 228@228dev`. For anything else on your account, including deleting it, email [hello@228.dev](mailto:hello@228.dev).

## Security and privacy

- The plugin contains configuration and one skill. It has no hooks and starts no process on your computer.
- Your client signs in with OAuth. An agent that connects through a sign-in link holds a key instead, which you can disconnect from your [dashboard](https://app.228.dev/dashboard/mcp).
- The server receives the searches, folder changes, installs and design requests your agent asks for. With them come the framework your project uses, an id for the project when your client sends one, the wording of any request you confirm, your client's name and version, your IP address, and the token or key that identifies your connection. It has no access to your files.

Read the [security policy](SECURITY.md) for how to report a vulnerability, and the [privacy policy](https://228.dev/privacy) for how we handle data.

## What is in this repository

| Path | Purpose |
| --- | --- |
| [`plugin.json`](plugin.json), [`mcp.json`](mcp.json) | [Agent Plugins](https://agent-plugins.org) package |
| [`.claude-plugin/`](.claude-plugin), [`.mcp.json`](.mcp.json) | Claude Code plugin and marketplace |
| [`.cursor-plugin/`](.cursor-plugin) | Grok Build plugin |
| [`server.json`](server.json) | MCP Registry entry |
| [`skills/`](skills) | The skill the plugins share |

The server runs as a hosted service, and designs are delivered from it when you install them.

## Contributing

Corrections and improvements are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md).

## Support

For help using 228.dev, see the [support guide](SUPPORT.md). If you have found a fault in these files, please search existing issues before opening a new one.

## License

The files in this repository are available under the [MIT License](LICENSE). Designs installed from 228.dev are covered by the [228.dev terms](https://228.dev/terms). The 228.dev name, the logo and the images in `assets` belong to Marshall Tech Group Pty Ltd and are not covered by the MIT License.
