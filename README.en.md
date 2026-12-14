# CNH Plus

### CNH Plus for Claude, ChatGPT and AI agents

Driver's license (CNH) data from the CPF: number, registration, RENACH, category, first license, issue and expiry dates, with the driver's registration data. Built for the holder to check their own license. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `CNH Plus` and **URL** `https://api.mcp.ai/p_cnh_plus`.

### Cursor

[➕ Install CNH Plus in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=cnh_plus&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9jbmhfcGx1cyJ9)

### VS Code (Copilot Chat)

[➕ Install CNH Plus in VS Code](vscode:mcp/install?name=cnh_plus&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_cnh_plus%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_cnh_plus
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
My driver's license data, CPF 12345678909
When does my license expire? CPF 12345678909
```

---

## 1 tool available

| Tool | Description |
|---|---|
| `cnh_plus_consultar` | Dados da Carteira Nacional de Habilitação (CNH) a partir do CPF: número, registro, RENACH, categoria, primeira habilitação, emissão e validade, com os dados cadastrais do condutor. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Prepaid credit wallet, pay per use. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Read-only**, no tool changes data at the source.
- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.

**Can I use it with my own agent (not Claude/Cursor)?**
Yes, any client that speaks MCP over HTTP. URL: `https://api.mcp.ai/p_cnh_plus`.


---

## Support

- 📧 [cnh_plus@mcp.ai](mailto:cnh_plus@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/cnh_plus-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_cnh_plus` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
