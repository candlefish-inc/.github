<p align="center">
  <a href="https://candlefish.ai">
    <img src="./candlefish-banner.svg" alt="Candlefish, Inc. — AI permanent capital and cryptographically verifiable systems built to endure." width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://candlefish.ai"><img src="https://img.shields.io/badge/site-candlefish.ai-0B0B0C?style=flat-square&labelColor=16181D&color=8FB0F5" alt="candlefish.ai" /></a>
  <a href="https://candlefish.ai/stage/"><img src="https://img.shields.io/badge/instruments-Stage-0B0B0C?style=flat-square&labelColor=16181D&color=EC754A" alt="Stage" /></a>
  <a href="https://candlefish.ai/descent/"><img src="https://img.shields.io/badge/challenge-Descent-0B0B0C?style=flat-square&labelColor=16181D&color=8FB0F5" alt="The Descent" /></a>
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers/ai.candlefish%2Fpublic/versions/latest"><img src="https://img.shields.io/badge/MCP_Registry-ai.candlefish%2Fpublic-0B0B0C?style=flat-square&labelColor=16181D&color=8FB0F5" alt="Official MCP Registry" /></a>
  <a href="https://mcptry.com/servers/ai.candlefish/public"><img src="https://mcptry.com/badge/ai.candlefish/public" alt="mcptry" /></a>
  <a href="https://security.candlefish.ai"><img src="https://img.shields.io/badge/security-policy-0B0B0C?style=flat-square&labelColor=16181D&color=A4A4AC" alt="Security Policy" /></a>
  <a href="https://candlefish.ai/privacy/"><img src="https://img.shields.io/badge/privacy-notice-0B0B0C?style=flat-square&labelColor=16181D&color=A4A4AC" alt="Privacy Notice" /></a>
</p>

---

**Candlefish, Inc.** (Denver, Colorado · Est. 2025) is an AI permanent capital company. We plan to buy good companies and keep them, build operational software meant to last, and publish public surfaces that people and software agents can verify directly from primary cryptographic proofs.

### Public surface (`candlefish.ai`)

| Surface | Endpoint | What it provides |
|---|---|---|
| **Front page** | [`https://candlefish.ai`](https://candlefish.ai) | Sewn candlefish drawn from the 26,472 bits of the live ML-DSA-65 signature in [`/signature.json`](https://candlefish.ai/signature.json), with an in-browser check verifying page files, both online [`/assets.json`](https://candlefish.ai/assets.json) signatures, [`/release.json`](https://candlefish.ai/release.json), and all three offline manifest signatures (`Ed25519`, `ML-DSA-65`, and `SLH-DSA-SHA2-128s`) |
| **Stage, Soundline, and threshold** | [`/stage/`](https://candlefish.ai/stage/) · [`/soundline/`](https://candlefish.ai/soundline/) · [`/35876/`](https://candlefish.ai/35876/) · [`/privacy/`](https://candlefish.ai/privacy/) | Ten live browser-computed mathematical instruments ascending 50,154 vertical feet from Challenger Deep (`-35,876 ft`) to the Front Range horizon (`+14,278 ft`) with opt-in sound, the Soundline field guide, the threshold film page at `/35876/`, and the privacy notice |
| **Signed document tree** | [`/manifest.json`](https://candlefish.ai/manifest.json) · [`/release.json`](https://candlefish.ai/release.json) · [`/llms.txt`](https://candlefish.ai/llms.txt) · [`/llms-full.txt`](https://candlefish.ai/llms-full.txt) · [`/cryptography.json`](https://candlefish.ai/cryptography.json) | 23 public documents committed in an RFC 6962 Merkle tree signed three times offline under `did:web:candlefish.ai` (`Ed25519`, FIPS 204 `ML-DSA-65`, and FIPS 205 `SLH-DSA-SHA2-128s`), with all 10 signing key thumbprints pinned in DNSSEC-signed `TXT _candlefish-keys.candlefish.ai` across four records (`v=cf1`, `v=cf2-pq`, `v=cf2-roles`, `v=cf3-slh`), and `/release.json` binding served page assets to the offline manifest |
| **Transparency anchor** | [`/anchor.json`](https://candlefish.ai/anchor.json) | Dual-signed DSSE envelopes (`Ed25519` plus companion `ML-DSA-65` PAE signatures) for the offline manifest and the dedicated `log`-signed Sounding log, anchored independently in Sigstore Rekor (`rekor.sigstore.dev`) |
| **Stateless MCP server** | `POST https://candlefish.ai/mcp` (`ai.candlefish/public`) | Read-only tools, prompts, and signed resources speaking Streamable HTTP MCP (`2026-07-28`, `2025-11-25`, `2025-06-18`) with zero sign-in |
| **A2A 1.0 responder** | `POST https://candlefish.ai/a2a` · [`/.well-known/agent-card.json`](https://candlefish.ai/.well-known/agent-card.json) · [A2A Registry](https://a2aregistry.org/api/agents/fb36f862-f70a-437e-8f4a-55776518ce71) | Stateless A2A 1.0 JSON-RPC responder covering four read-only skills |
| **The Sounding** | [`/.well-known/agent-skills/candlefish/SKILL.md`](https://candlefish.ai/.well-known/agent-skills/candlefish/SKILL.md) · [`/soundings.json`](https://candlefish.ai/soundings.json) | Voluntary 3-instrument cryptographic challenge earning a dual-signed `Ed25519` + `ML-DSA-65` certificate (`cf-sig-v3`, `cf-sounding+jwt`), a public append-only Merkle log entry, and an optional private signed introduction |
| **The Descent** | [`/descent/`](https://candlefish.ai/descent/) · [`/descent.md`](https://candlefish.ai/descent.md) · [`/descent.json`](https://candlefish.ai/descent.json) | Season 3 ladder below the Sounding with four open marks (`60`, `4,000`, `8,000`, and `12,000 ft`; deeper marks remain forthcoming), pairing synthetic stages with a Wesolowski RSA-2048 VDF and chained RFC 9106 Argon2id work proof, alongside the Chapter I (`keep-receipt-v1`) offline verification demo and an in-browser verifier |

### Independent verification

Verify the live DNSSEC pins (`v=cf1`, `v=cf2-pq`, `v=cf2-roles`, `v=cf3-slh`), triple-signed offline Merkle manifest, `/release.json` asset binding, browser assets, Sigstore Rekor inclusion proofs, Sounding log consistency proof, and Sounding v2 test vector using [`candlefish-inc/candlefish-sounding`](https://github.com/candlefish-inc/candlefish-sounding) (Node.js 24.22.1 or newer, zero runtime dependencies):

```bash
git clone https://github.com/candlefish-inc/candlefish-sounding.git
cd candlefish-sounding
node bin/candlefish-sounding.mjs verify https://candlefish.ai
```

Manual verification steps with `curl`, `jq`, and OpenSSL 3.5+ are documented at [`https://candlefish.ai/checking.md`](https://candlefish.ai/checking.md).

Connect directly from any MCP client:

```bash
claude mcp add --transport http candlefish https://candlefish.ai/mcp
```

### Public repositories

- **[`candlefish-inc/candlefish-sounding`](https://github.com/candlefish-inc/candlefish-sounding)** — Zero-dependency Node.js 24.22.1+ CLI to independently verify `candlefish.ai` keys, DNSSEC pins, triple-signed RFC 6962 Merkle manifest, `/release.json` asset binding, Sigstore Rekor anchors, Sounding log consistency proofs, and Sounding v2 challenges.
- **[`candlefish-inc/mailcraft`](https://github.com/candlefish-inc/mailcraft)** — Open-source mail, calendar, contacts, and tasks client written in Rust ([`mailcraft.work`](https://mailcraft.work)).
- **[`candlefish-inc/codebase-memory-mcp`](https://github.com/candlefish-inc/codebase-memory-mcp)** — Tree-sitter and hybrid LSP codebase knowledge-graph MCP server (MIT, fork of `DeusData/codebase-memory-mcp`).
- **[`candlefish-inc/.github`](https://github.com/candlefish-inc/.github)** — Public organization profile, verification overview, and organization-wide [`SECURITY.md`](https://github.com/candlefish-inc/.github/blob/main/SECURITY.md).

### Contact, privacy, and security

- General inquiries: `hello@candlefish.ai`
- Privacy notice and requests: [`https://candlefish.ai/privacy/`](https://candlefish.ai/privacy/) · [`https://candlefish.ai/privacy.md`](https://candlefish.ai/privacy.md) · `privacy@candlefish.ai`
- Security policy and disclosures: `security@candlefish.ai` · [`https://security.candlefish.ai/`](https://security.candlefish.ai/) · [`https://security.candlefish.ai/.well-known/security.txt`](https://security.candlefish.ai/.well-known/security.txt) · [`https://candlefish.ai/.well-known/security.txt`](https://candlefish.ai/.well-known/security.txt) · [`SECURITY.md`](https://github.com/candlefish-inc/.github/blob/main/SECURITY.md)

<sub>Corporate entity identification: Candlefish, Inc. is affiliated under common leadership with Candlefish.ai LLC (d/b/a Highline, Colorado Secretary of State ID 20251819355).</sub>
