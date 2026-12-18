![Public Sign (_pubsign)](./pubsign-banner-dark.png#gh-dark-mode-only)
![Public Sign (_pubsign)](./pubsign-banner-light.png#gh-light-mode-only)

Anchor. Sign. Check. Making sure web records are what they claim to be.

[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-io.github.pubsign%2Fpubsign-297a3a)](https://registry.modelcontextprotocol.io/v0/servers?search=pubsign)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/pubsign/pubsign/badge)](https://scorecard.dev/viewer/?uri=github.com/pubsign/pubsign)
[![IETF Draft](https://img.shields.io/badge/IETF-draft--heggie--pubsign--00-141413)](https://datatracker.ietf.org/doc/draft-heggie-pubsign/)

- **Developer Docs:** [https://docs.pubsign.org](https://docs.pubsign.org/) (Quickstart, Platforms & CMS, MCP, REST API, SDKs)
- **Website & Conformance:** [https://pubsign.org](https://pubsign.org) (`10/10` Golden Conformance Vectors, CC0-1.0, [JSON Schema](https://pubsign.org/schemas/pubsign-v1.json))
- **Remote MCP Server (Zero Auth, Official MCP Registry `io.github.pubsign/pubsign`):** `https://mcp.pubsign.org/mcp` (`check_domain`, `get_signed_facts`, `run_conformance_vectors`)
- **System Status:** [https://status.pubsign.org](https://status.pubsign.org/)
- **IETF & IANA:** [`draft-heggie-pubsign-00`](https://datatracker.ietf.org/doc/draft-heggie-pubsign/) (IANA `#1499625` `_pubsign` DNS TXT, `#1499710` `/.well-known/pubsign`)

### Connect via MCP (Claude Code, Cursor, VS Code)
```bash
claude mcp add --transport http pubsign https://mcp.pubsign.org/mcp
```
```json
{
  "mcpServers": {
    "pubsign": {
      "url": "https://mcp.pubsign.org/mcp"
    }
  }
}
```

### Global Language & SDK Ecosystem (`v0.2.1`, 10/10 Golden Conformance Vectors)
- **JavaScript / TypeScript (npm):** [`pubsign/pubsign`](https://github.com/pubsign/pubsign) (`npm install pubsign`, `npx pubsign init <domain>`, `npx pubsign doctor <domain>`)
- **Python (PyPI):** [`pubsign/pubsign-py`](https://github.com/pubsign/pubsign-py) (`pip install pubsign`)
- **Go (`pkg.go.dev`):** [`pubsign/pubsign-go`](https://github.com/pubsign/pubsign-go) (`go get github.com/pubsign/pubsign-go@v0.2.1`)
- **Rust:** [`pubsign/pubsign-rs`](https://github.com/pubsign/pubsign-rs) (pure Rust, `v0.2.1`)
- **PHP:** [`pubsign/pubsign-php`](https://github.com/pubsign/pubsign-php) (zero-dependency `ext-sodium`, `v0.2.1`)
- **Java:** [`pubsign/pubsign-java`](https://github.com/pubsign/pubsign-java) (zero-dependency JDK 17+, `v0.2.1`)
- **C# / .NET, Ruby & Others:** Zero-auth REST API & OpenAPI 3.1 examples at [docs.pubsign.org/sdks](https://docs.pubsign.org/sdks#other-languages)
