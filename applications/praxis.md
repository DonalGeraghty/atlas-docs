# Praxis MCP

Reviewed 2027-01-01 against the [Praxis source](https://github.com/DonalGeraghty/praxis-mcp/tree/49c3798). Praxis is a stateless Go MCP server that exposes three read-only nutrition tools. **Praxis Connect V2** is the ChatGPT-facing connector.

Praxis validates the client's Auth0 token. It separately calls Janus with a scoped nutrition credential. See the [MCP guide](../integrations/mcp.md) for tool limits and connector setup and [authentication](../security/authentication.md) for the credential boundaries.

Use the [Praxis README](https://github.com/DonalGeraghty/praxis-mcp#develop-locally) for local Go development and checks. The [December migration record](../events/2026-12.md#2026-12-29--praxis-go-migration-local-verification) preserves parity and benchmark evidence.
