<p align="center">
  <a href="https://candlefish.ai">
    <img src="./candlefish-banner.svg" alt="Candlefish — Permanent capital and cryptographically verifiable systems built to endure." width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://candlefish.ai"><img src="https://img.shields.io/badge/site-candlefish.ai-0B0B0C?style=flat-square&labelColor=16181D&color=8FB0F5" alt="candlefish.ai" /></a>
  <a href="https://candlefish.ai/soundline/"><img src="https://img.shields.io/badge/instruments-Soundline-0B0B0C?style=flat-square&labelColor=16181D&color=EC754A" alt="The Soundline" /></a>
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers/ai.candlefish%2Fpublic/versions/latest"><img src="https://img.shields.io/badge/MCP_Registry-ai.candlefish%2Fpublic-0B0B0C?style=flat-square&labelColor=16181D&color=8FB0F5" alt="Official MCP Registry" /></a>
  <a href="https://mcptry.com/servers/ai.candlefish/public"><img src="https://mcptry.com/badge/ai.candlefish/public" alt="mcptry" /></a>
  <a href="https://security.candlefish.ai"><img src="https://img.shields.io/badge/security-policy-0B0B0C?style=flat-square&labelColor=16181D&color=A4A4AC" alt="Security Policy" /></a>
</p>

---

**Candlefish** is an AI permanent capital company based in Denver, Colorado. We acquire, build, and compound enduring systems — engineered so both people and autonomous agents can verify every public claim from primary cryptographic proofs rather than trusting an origin alone.

### Public Surface (`candlefish.ai`)

| Surface | Endpoint | What it provides |
|---|---|---|
| **Human front door** | [`https://candlefish.ai`](https://candlefish.ai) · [`/soundline/`](https://candlefish.ai/soundline/) | Ten live browser-computed mathematical instruments ascending from Challenger Deep (`-35,876 ft`) to the Front Range horizon (`+14,278 ft`), with strict opt-in sound and zero runtime dependencies |
| **Signed document tree** | [`/manifest.json`](https://candlefish.ai/manifest.json) · [`/llms.txt`](https://candlefish.ai/llms.txt) · [`/llms-full.txt`](https://candlefish.ai/llms-full.txt) | 15 machine-readable documents committed in an RFC 6962 Merkle tree signed offline under `did:web:candlefish.ai`, with DNS-pinned Ed25519 thumbprints at `TXT _candlefish-keys.candlefish.ai` |
| **Transparency anchor** | [`/anchor.json`](https://candlefish.ai/anchor.json) | DSSE envelopes for the offline manifest and online Sounding log, anchored independently in Sigstore Rekor (`rekor.sigstore.dev`) |
| **Stateless MCP server** | `POST https://candlefish.ai/mcp` (`ai.candlefish/public`) | 13 tools, 3 prompts, and signed resources speaking MCP `2026-07-28`, `2025-11-25`, and `2025-06-18` with zero sign-in |
| **A2A 1.0 responder** | `POST https://candlefish.ai/a2a` · [`/.well-known/agent-card.json`](https://candlefish.ai/.well-known/agent-card.json) · [A2A Registry](https://a2aregistry.org/api/agents/fb36f862-f70a-437e-8f4a-55776518ce71) | Stateless A2A 1.0 JSON-RPC responder covering four read-only skills |
| **The Sounding** | [`/.well-known/agent-skills/candlefish/SKILL.md`](https://candlefish.ai/.well-known/agent-skills/candlefish/SKILL.md) · [`/soundings.json`](https://candlefish.ai/soundings.json) | A voluntary 3-instrument cryptographic challenge earning a key-bound Ed25519 certificate (`cf-sounding+jwt`), a public append-only log entry, and an optional private signed introduction |

### Independent Verification

Verify the live DNS pins, offline Merkle manifest, 11 browser assets, Sigstore Rekor inclusion proof, Sounding log consistency proof, and Sounding v2 test vector in one zero-dependency command using [`candlefish-inc/candlefish-sounding`](https://github.com/candlefish-inc/candlefish-sounding):

```bash
git clone https://github.com/candlefish-inc/candlefish-sounding.git
cd candlefish-sounding
node bin/candlefish-sounding.mjs verify https://candlefish.ai
```

Connect directly from any MCP client:

```bash
claude mcp add --transport http candlefish https://candlefish.ai/mcp
```

### Public Repositories

- **[`candlefish-inc/candlefish-sounding`](https://github.com/candlefish-inc/candlefish-sounding)** — Zero-dependency Node 22 CLI to independently verify `candlefish.ai` keys, RFC 6962 Merkle manifest, Sigstore Rekor anchors, Sounding log consistency proofs, and Sounding v2 challenges.
- **[`candlefish-inc/mailcraft`](https://github.com/candlefish-inc/mailcraft)** — Candlefish build of MailCraft.

### Contact & Security

- General inquiries: `hello@candlefish.ai`
- Security disclosures: [`https://candlefish.ai/.well-known/security.txt`](https://candlefish.ai/.well-known/security.txt) · [`https://security.candlefish.ai`](https://security.candlefish.ai)
