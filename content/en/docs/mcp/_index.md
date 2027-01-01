+++
weight = 63
author = "Thomas Evensen"
title = "6. MCP Server"
linkTitle = "6. MCP Server"
description = "How an AI client can ask RawCull to work, through the small server inside the app."
date = "2027-01-01"
lastmod = "2027-01-01"
tags = ["mcp", "ai", "automation"]
categories = ["technical details"]
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2027-01-01"
review_scope = "Written from the MCP helper and controller source at 3.5.6 build 499. The MCP source is unchanged in build 500."
+++

RawCull has a small server inside the app, `rawcull-mcp`. An AI client such as Codex can use it to ask RawCull to find the bursts in a folder, and to read the result. You write in ordinary language, and RawCull does the work on your Mac.

| Page | The question it answers |
| --- | --- |
| [How it works]({{< relref "/docs/mcp/overview.md" >}}) | What is MCP, and what happens from a prompt to a ranked burst? |
| [Connect a client]({{< relref "/docs/mcp/connect.md" >}}) | How do I set it up, give permission and take it back? |
| [Tools]({{< relref "/docs/mcp/tools.md" >}}) | What can a client call, and what does it get? |
| [Inside the server]({{< relref "/docs/mcp/server.md" >}}) | How is the helper program built? |
| [Jobs and shared files]({{< relref "/docs/mcp/jobs.md" >}}) | How do two programs share work without a network? |

**Only want to use it?** Read *Connect a client*. The other pages are for those who want to understand or change the code.

## Three rules for the whole part

1. **You give permission, in RawCull's own window.** A client can ask for a folder. It can't open one.
2. **The client gets text, never photos.** But that text may go on to the client's model, perhaps in the cloud.
3. **No tool rates, moves or deletes.** A client can start work, stop it and read about it.

## Who does what

- **The AI client** understands your question and chooses a tool.
- **`rawcull-mcp`** checks the arguments, writes requests and reads results.
- **RawCull** asks you, runs the analysis and saves the result.

The models themselves, and what an assessment says, are explained in [AI and Automation]({{< relref "/docs/ai/_index.md" >}}).
