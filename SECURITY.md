# Security policy

## Report a vulnerability

Please report security problems privately and keep them out of public issues.

- Use [private vulnerability reporting](https://github.com/228dev/228/security/advisories/new) on GitHub, or
- email [hello@228.dev](mailto:hello@228.dev) with "Security" in the subject.

Include what you found, the steps to reproduce it and the effect it could have. Leave out passwords, access tokens and other people's data.

We aim to reply within five working days and will tell you what happens next.

## What is covered

- The files in this repository.
- The hosted MCP server at `mcp.228.dev`.
- The website and sign-in at `228.dev`.

The hosted server is always the current version. For the plugin, the latest release is supported.

## Testing safely

Use your own account and data. Please avoid anything that could slow or interrupt the service, reach another person's account, or expose information that is not yours. If you come across someone else's data, stop and tell us.

Please give us time to fix a problem before you share it publicly. We will not take legal action against anyone who reports a problem in good faith and follows this policy.

## Using the server safely

An MCP server lets an AI agent act for you, and agents can be misled by text they read.

- Connect only to `https://mcp.228.dev`, and check that the page asking you to approve is on `228.dev`.
- Keep your client's approval prompts on for tools that write, especially `install_item` and `install_folder`, which use credits.
- Review installed source and packages before you ship them, as you would any dependency.
- Treat the key from a sign-in link like a password. Disconnect an agent you no longer use from your [dashboard](https://app.228.dev/dashboard/mcp).
