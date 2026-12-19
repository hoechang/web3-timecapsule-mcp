# Web3 Time-Capsule Forensics — Remote MCP & x402 API

[![x402 v2 Verified](https://img.shields.io/badge/x402-v2_Base_USDC-0052FF)](https://www.x402scan.com/server/7927acd0-9ca7-41ba-ace7-04ad3ea928bc)
[![MCP Streamable HTTP](https://img.shields.io/badge/MCP-Streamable_HTTP-22c55e)](https://web3-timecapsule-x402-production.up.railway.app/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate.svg)](./LICENSE)

**Web3 Time-Capsule Forensics** is an autonomous, cryptographically hash-chained archive that continuously monitors newly launched DeFi protocols and Web3 tokens (sourced from DeFiLlama & DexScreener) to catch **silent pre-rug edits**—such as swapped contract addresses, scrubbed audit references, altered tokenomics/vesting cliffs, and sudden 404 deletions.

Every snapshot is chained from Genesis using `SHA-256` and signed with a dedicated `Ed25519` notary key so historical states cannot be retroactively forged.

- **Live x402scan Explorer Page:** https://www.x402scan.com/server/7927acd0-9ca7-41ba-ace7-04ad3ea928bc
- **Remote MCP Endpoint (`streamable-http`):** `https://web3-timecapsule-x402-production.up.railway.app/mcp`
- **OpenAPI 3.1 Discovery Spec:** `https://web3-timecapsule-x402-production.up.railway.app/openapi.json`
- **x402 Discovery Manifest:** `https://web3-timecapsule-x402-production.up.railway.app/.well-known/x402`
- **Live Status Dashboard:** https://web3-timecapsule-x402-production.up.railway.app/

---

## Quick Connect (MCP Clients: Claude, Cursor, Windsurf, Antigravity)

Add the remote Streamable HTTP server directly to your `mcp.json` / `claude_desktop_config.json`—no local installation or API keys required:

```json
{
  "mcpServers": {
    "web3-timecapsule-forensics": {
      "type": "streamable-http",
      "url": "https://web3-timecapsule-x402-production.up.railway.app/mcp"
    }
  }
}
```

### Available MCP Tools

| Tool Name | Pricing | Description |
| :--- | :---: | :--- |
| `list_silent_edit_alerts` | **FREE** | List detected Web3 silent edits & rug-pull red flags (`CONTRACT_OR_WALLET_ADDRESS_SWAPPED`, `AUDIT_OR_TEAM_EVIDENCE_REMOVED`, `TOKENOMICS_UNLOCK_OR_SUPPLY_MUTATION`, etc.) filtered by risk score (`0-100`). |
| `verify_timecapsule_integrity` | **FREE** | Cryptographically audit the unbroken `SHA-256` hash chain and `Ed25519` notary public key across all archived snapshots. |
| `get_forensic_proof` | **`0.02 USDC` (x402)** | Unlock the exact before/after `unified_diff`, swapped addresses, deleted clauses, and `Ed25519`-signed hash-chain proof bundle via Base Mainnet USDC (`eip155:8453`). |

---

## Direct REST & x402 Endpoints

AI agents using any standard **x402 v2** SDK (Coinbase x402, AgentCash, PayAI, or direct Base Mainnet `X-PAYMENT-TX` transfer receipt) can call the HTTP API directly without accounts:

### 1. Free Red-Flag Discovery
```bash
curl -s "https://web3-timecapsule-x402-production.up.railway.app/api/v1/alerts?min_risk_score=30"
```

### 2. Unlock Forensic Diff & Hash-Chain Proof (`0.02 USDC` on Base `eip155:8453`)
```bash
curl -i -X POST "https://web3-timecapsule-x402-production.up.railway.app/api/v1/forensics/query" \
  -H "Content-Type: application/json" \
  -d '{"event_id": "evt_000001_example"}'
# -> Responds with HTTP 402 + Base64 PAYMENT-REQUIRED header (x402Version: 2)
```

### 3. Instant On-Demand Web3 URL Snapshot & Notarization (`0.02 USDC` on Base `eip155:8453`)
```bash
curl -i -X POST "https://web3-timecapsule-x402-production.up.railway.app/api/v1/forensics/audit-url" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://docs.example-defi.xyz/tokenomics", "project_name": "Example DeFi"}'
```

---

## Cryptographic Verification Formula

Every snapshot record signs the deterministic chain digest:

```text
chain_hash = SHA256("{seq}|{target_id}|{captured_at}|{content_sha256}|{prev_chain_hash}")
signature  = Ed25519_Sign(notary_private_key, ascii(chain_hash))
```

Fetch the active notary public key anytime at `GET /api/v1/notary/public-key` to verify proofs offline.

## Disclaimer

Data reflects point-in-time records of publicly accessible documents. It is not investment advice and does not assert wrongdoing by any project.

## License

MIT © changchang
