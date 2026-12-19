![Public Sign (_pubsign)](./pubsign-banner-dark.png#gh-dark-mode-only)
![Public Sign (_pubsign)](./pubsign-banner-light.png#gh-light-mode-only)

Anchor. Sign. Check. Open, DNS-anchored HTTP signing for web publishers and AI agents.

[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-io.github.pubsign%2Fpubsign-297a3a)](https://registry.modelcontextprotocol.io/v0/servers?search=pubsign)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/pubsign/pubsign/badge)](https://scorecard.dev/viewer/?uri=github.com/pubsign/pubsign)
[![IETF Draft](https://img.shields.io/badge/IETF-draft--heggie--pubsign--01-141413)](https://datatracker.ietf.org/doc/draft-heggie-pubsign/)

- **Docs & Quickstart:** [docs.pubsign.org](https://docs.pubsign.org/) ([MCP](https://docs.pubsign.org/mcp), [SDKs](https://docs.pubsign.org/sdks), [REST API](https://docs.pubsign.org/api), [Platforms](https://docs.pubsign.org/platforms))
- **Spec & Conformance:** [pubsign.org](https://pubsign.org/) (`10/10` Golden Vectors, CC0-1.0, [JSON Schema](https://pubsign.org/schemas/pubsign-v1.json))
- **Remote MCP (`io.github.pubsign/pubsign`):** `https://mcp.pubsign.org/mcp` (zero auth, `$0`)
- **Status & Standards:** [status.pubsign.org](https://status.pubsign.org/) | IANA `#1499625` (`_pubsign` TXT) & `#1499710` (`/.well-known/pubsign`)

### Connect via MCP
```bash
claude mcp add --transport http pubsign https://mcp.pubsign.org/mcp
```

### Official SDKs (`v1.1.0`, 10/10 Conformance Vectors)
- **JavaScript / TypeScript:** [`pubsign/pubsign`](https://github.com/pubsign/pubsign) (`npm install pubsign`)
- **Python:** [`pubsign/pubsign-py`](https://github.com/pubsign/pubsign-py) (`pip install pubsign`)
- **Go:** [`pubsign/pubsign-go`](https://pkg.go.dev/github.com/pubsign/pubsign-go) (`go get github.com/pubsign/pubsign-go@v1.1.0`)
- **PHP:** [`pubsign/pubsign-php`](https://packagist.org/packages/pubsign/pubsign) (`composer require pubsign/pubsign`)
- **Rust:** [`pubsign/pubsign-rs`](https://crates.io/crates/pubsign-rs) (`cargo add pubsign-rs`)
- **Java:** [`pubsign/pubsign-java`](https://central.sonatype.com/artifact/org.pubsign/pubsign) (`org.pubsign:pubsign:1.1.0`)

## Official Plugin & Error Reference
- [pubsign/pubsign-plugin](https://github.com/pubsign/pubsign-plugin): Official Claude, ChatGPT, Codex, and Cursor plugin (`v1.1.0`) powered by `https://mcp.pubsign.org/mcp`.
- [Error Codes](https://docs.pubsign.org/errors) | [Versioning & Compatibility](https://docs.pubsign.org/versioning)

- **Live in Claude Directory:** Search **Pubsign** in Claude Code, Cowork, or Claude apps (`pubsign/pubsign-plugin`)
- **CLI Quick Check:** `npx pubsign check pubsign.org` | `npx pubsign dev`
