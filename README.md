# cursor-demo

A small demo repository created from **Cursor** using the **GitHub MCP** integration. The README below summarizes the **Model Context Protocol (MCP)**.

---

## What is the Model Context Protocol?

**MCP** is an open standard for connecting AI applications (hosts) to external data and tools (MCP **servers**). Instead of hard-coding every integration, the host discovers what a server offers and calls it through a well-defined protocol—often over **stdio** (local processes) or **HTTP/SSE** (remote servers).

Think of MCP as a **USB-C for AI**: one shape on the assistant side, many capabilities on the server side.

## Why it matters

- **Composable tools**: Search code, file tickets, query databases, or call proprietary APIs—each as an MCP server.
- **Structured contracts**: Tools declare **names**, **arguments** (JSON Schema), and **descriptions** so models can choose the right call safely.
- **Resources & prompts** (optional): Servers can expose read-only **resources** (URIs) and reusable **prompt templates**, not only imperative tools.
- **User control**: Servers run with whatever credentials and scope you configure in the host (e.g. Cursor), not baked into the model.

## Core building blocks

| Concept | Role |
|--------|------|
| **Host** | The AI app (e.g. Cursor) that runs MCP clients and orchestrates the model. |
| **Client** | One connection from the host to a single MCP server. |
| **Server** | Implements MCP: advertises capabilities and handles requests. |
| **Tools** | Callable functions the model can invoke (e.g. `search_repositories`, `create_issue`). |
| **Resources** | Addressable content the model (or user) can read by URI. |
| **Prompts** | Named, parameterized prompt templates the server can register. |

## Typical message flow

1. Host starts or connects to an MCP server.
2. **Handshake**: protocol version, server **capabilities**, optional auth.
3. Host lists **tools** / **resources** / **prompts**.
4. The model (or host) issues **tool calls**; the server runs them and returns **structured results**.
5. The model uses those results in its reply.

## MCP and Cursor

In **Cursor**, MCP servers are configured in settings; each enabled server becomes available to the agent. This repo was created and updated using GitHub MCP tools from the chat.

## Learn more

- [Model Context Protocol — official site & spec](https://modelcontextprotocol.io)
- [MCP specification (GitHub)](https://github.com/modelcontextprotocol/specification)
- [Cursor MCP documentation](https://docs.cursor.com/context/model-context-protocol)

## License

This README is documentation-only; add a license file if you turn this into a real project.
