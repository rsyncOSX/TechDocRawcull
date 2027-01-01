+++
weight = 40
author = "Thomas Evensen"
title = "Inside the MCP Server"
linkTitle = "Inside the Server"
description = "How the rawcull-mcp helper is built: standard input and output, tool handlers, the sandbox, and the source files it shares with the app."
date = "2027-01-01"
lastmod = "2027-01-01"
tags = ["mcp", "swift", "sandbox", "stdio"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2027-01-01"
review_scope = "Written from the MCP helper and controller source at 3.5.6 build 499. The MCP source is unchanged in build 500."
+++

**You will learn** how a server can be a program of about 2,500 lines without a network, and why it has so few rights.

**Read these files in order:** [Package.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Package.swift), [RawCullMCPMain.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Sources/RawCullMCP/RawCullMCPMain.swift), [ToolHandlers.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Sources/RawCullMCP/ToolHandlers.swift), [StatusStdioTransport.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Sources/RawCullMCP/StatusStdioTransport.swift).

## The problem

An AI client wants to talk to RawCull. The simple solution is to let the app listen on a port. Then the app must always be running, every program on the Mac can try the port, and a fault in the conversation with the client is a fault in the app.

RawCull has a separate program instead. The client starts it, talks to it, and ends it.

## A conversation in two pipes

*stdio* means that the client writes to the program's standard input and reads from its standard output. Each message is one line of JSON:

```mermaid
sequenceDiagram
    participant C as AI client
    participant H as rawcull-mcp
    C->>H: starts the program
    C->>H: initialize
    H-->>C: name, version, "I have tools"
    C->>H: tools/list
    H-->>C: 14 tools with descriptions
    C->>H: tools/call rawcull_status
    H-->>C: a sentence, and JSON
    C->>H: closes the pipe
    Note over H: the program ends
```

So nothing else may be written to standard output. One forgotten `print` destroys the conversation. When RawCull can't be opened, the helper writes that to standard *error*.

## The whole main program

The MCP Swift SDK reads and writes the messages. RawCull gives it one function for each kind of question (shortened):

```swift
let server = Server(name: "rawcull-mcp", version: version,
                    capabilities: .init(resources: .init(), tools: .init()))

await server.withMethodHandler(ListTools.self) { _ in
    .init(tools: availableTools)
}
await server.withMethodHandler(CallTool.self) { params in
    ...
    return try await callKnownTool(params, grantStore: grantStore)
}
try await server.start(transport: StatusStdioTransport())
await server.waitUntilCompleted()
```

`availableTools` is an ordinary list. The same list answers `tools/list`, refuses unknown names, and fills in the capabilities in `rawcull_status`. A new tool can't be in one and forgotten in another.

MCP also has *resources*, files that a client can read. RawCull answers with an empty list. A photo is never a resource.

## From JSON to an answer

`callKnownTool` does the same four things for every tool:

1. **Checks the arguments.** All required ones, no unknown ones, and IDs that are real UUIDs. The client has the schema, but the helper doesn't trust that it was followed.
2. **Checks the permission.** The `catalogId` must be the one that is approved *now*.
3. **Reads or writes** a file in the shared folder.
4. **Answers twice**: a sentence and JSON, both as text, and the JSON again as `structuredContent` for clients that understand it.

File names and camera names go through `catalogMetadataText` on the way out. It cuts them at 512 characters and replaces control characters and line breaks with spaces. A file name can contain a line break, and could otherwise look like a new message to the model.

**An error for the model, or for the program?** `invalidParams` from a known tool is changed to an ordinary answer with `isError: true`. The model sees the text and can correct itself. Other errors, such as a file that can't be read, go back as MCP errors.

## A small adapter

`StatusStdioTransport` is a layer around the SDK's own transport. Codex sends *experimental* capabilities as objects, and SDK 0.12.1 expects texts. The first message would fail, and there would be no conversation at all. The layer removes that one field from `initialize`, and passes everything else on.

It is the kind of code that should be easy to remove. It has one task, and a comment that says which version made it necessary.

## Few rights

| | `rawcull-mcp` | RawCull |
| --- | --- | --- |
| Sandbox | Yes | Yes |
| Shared folder (app group) | Yes | Yes |
| Bookmarks to your folders | **No** | Yes |
| Photo folders | **No** | Those you choose |

The [entitlements](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/RawCullMCP.entitlements) file gives two rights. Even if a client fools the helper completely, there is no photo it can open, and no network it can send over. What it has is the saved permission's *text* and the last result.

## Which app does it belong to?

There can be two RawCulls on a Mac, for example a released one and one you built. The helper must open its own. `bundledRawCull` starts from its own path, goes up from `Contents/MacOS` to the app, and checks that the app's identifier is `no.blogspot.RawCull`.

If that fails, for example for a helper run from the build folder, it can still read saved data. It refuses to start work.

## Shared source, not a shared library

Both programs must read the same files in the same way. Six source files are therefore compiled into both:

| File | Contains |
| --- | --- |
| `CatalogGrantStore.swift` | The permission and the photo list |
| `CatalogSetupStore.swift` | Requests for a folder |
| `AnalysisJob.swift` | The job and the result |
| `AnalysisJobStore.swift` | Reading, writing and locking |
| `AnalysisJobStore+FollowUps.swift` | Assessments |
| `MCPAssessmentStopReason.swift` | Error codes |

They are in the helper's folder, and the Xcode project has them in the app as well. Some of their types are marked `nonisolated`, since they are used from different actors in the app. The roadmap has a proper [shared module]({{< relref "/docs/reference/newfeatures.md" >}}) as a possible improvement.

## Build and test

Xcode builds the helper as its own target and puts it in `Contents/MacOS` in the app. The package can also be built and tested alone:

```sh
make test-mcp           # the helper's tests
make test-mcp-release   # the same, and the shared files compiled for Release
```

`make release-check` runs the second. Release matters because the optimizer may let go of an object earlier than in a debug build, and a lock here is held by an object. See [the worker's lock]({{< relref "/docs/mcp/jobs.md" >}}#who-is-working).

You can talk to the server yourself. Each line is one message:

```sh
(printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"1"}}}' \
  '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'; sleep 1) |
  /Applications/RawCull.app/Contents/MacOS/rawcull-mcp
```

`sleep` keeps the pipe open until the answer has come.

## Rules to keep

- Write nothing but MCP messages to standard output.
- Give the helper no right it can do without, and never access to photos.
- Check every argument again, also those the schema describes.
- Clean every text that comes from a file name or a model.
- Change a shared file with both programs in mind: an app and a helper from two versions may meet.

## Try it

Add a tool, `rawcull_ping`, that answers `pong`. Which lists and functions must you change? Run `make test-mcp`, and then the command above with your own build. Does `rawcull_status` know about it without any change?

**Tests:** [ToolHandlerTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Tests/RawCullMCPTests/ToolHandlerTests.swift), [SetupStoreTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Tests/RawCullMCPTests/SetupStoreTests.swift).

---

← Previous: [Tools]({{< relref "/docs/mcp/tools.md" >}}) · Next: [Jobs and shared files]({{< relref "/docs/mcp/jobs.md" >}}) →
