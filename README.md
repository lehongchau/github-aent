# Model Context Protocol (MCP)

Model Context Protocol (MCP) is an open protocol that standardizes how AI models (and AI assistants/clients) securely discover and interact with external tools, data sources, and resources at runtime.

## Why MCP?
- Unifies how tools and data are exposed to models across ecosystems
- Encourages security by default via explicit capability exposure and scoping
- Enables portability of tools and servers between model providers and clients
- Reduces custom integration work through a standard schema and transport

## Core Concepts
- **Servers**: Processes that expose tools, resources, prompts, and/or model backends
- **Clients**: Agents or applications that connect to servers to invoke capabilities
- **Tools**: Discrete functions the server exposes (e.g., search, database query)
- **Resources**: Readable datasets or documents (e.g., files, URLs, blobs)
- **Prompts**: Templated prompt assets discoverable and reusable by clients
- **Transport**: Bi-directional JSON-RPC over stdio, WebSocket, or other channels

## Capabilities
- Tool discovery and invocation
- Resource listing and retrieval (with optional streaming)
- Prompt discovery and rendering
- Model listing and inference routing (when provided by server)
- Events and notifications (observability, progress, cancellation)

## Security & Isolation
- Explicit capability declaration: clients see only what the server exposes
- Per-request scoping and parameter validation
- Sandboxed execution environments for tools
- Least-privilege design; no ambient filesystem or network access unless granted

## Interop & Ecosystem
- Works with multiple model providers and agent runtimes
- Portable server implementations across languages
- Extensible schemas with versioned capabilities

## Minimal Flow
1. Client discovers server (e.g., via registry or local config)
2. Client connects over a supported transport
3. Server advertises capabilities (tools/resources/prompts/models)
4. Client invokes tools or reads resources; server streams results
5. Either side can send events; client can cancel or subscribe to progress

## References
- MCP spec and docs: https://modelcontextprotocol.io
- Open-source servers and clients: https://github.com/modelcontextprotocol
- Intro blog and examples: https://aider.chat/docs/mcp/

---

If you plan to contribute, feel free to open issues or PRs.
