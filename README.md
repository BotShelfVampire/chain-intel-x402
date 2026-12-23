# chain-intel-x402

Part of the [SwapRoute](https://botshelfvampire.github.io/) family of non-custodial crypto tools.

Live API: `https://chain-intel-x402.netlify.app` (13 paid endpoints, `$0.002`–`$0.10` per call)

Keyless pay-per-call multi-chain on-chain intelligence, token risk verdict, DeFi TVL pulse, EVM/Solana transaction decoding, and smart-contract security preflight API implementing **x402 V2** with Bazaar discovery.

## Payment Networks & Facilitator

- **Protocol**: x402 V2 (`exact` scheme, USDC)
- **Facilitator**: `https://facilitator.payai.network` (live mainnet)
- **Solana Mainnet** (`solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`): `27f9r4obVczWnFMiUxq34jMN5eve5CuNTWYhY7EyCQsR`
- **Base Mainnet** (`eip155:8453`): `0xa22BbF67c85264e2606E133315858f9567DEfF8D`

## Paid Endpoints

| Method | Path | Price (USDC) | Description |
| --- | --- | --- | --- |
| `GET` | `/v1/balance` | `$0.005` | Native + USDC/USDT balances on Ethereum, Base, BNB, Solana, Tron, Bitcoin |
| `GET` | `/v1/portfolio` | `$0.01` | Auto-detect chain & multi-chain portfolio with live USD valuation |
| `GET` | `/v1/tx` | `$0.005` | EVM transaction status, method decode, gas fee, and ERC-20 transfer logs |
| `GET` | `/api/v1/solana/token-authority` | `$0.005` | Solana SPL & Token-2022 mint/freeze authority, supply, extensions, rug-risk flags |
| `GET` | `/api/v1/solana/priority-fee` | `$0.002` | Live Solana priority-fee percentiles and compute-unit fee recommendations |
| `GET` | `/api/v1/x402/preflight` | `$0.003` | Pre-payment x402 endpoint compliance inspector for a public https URL |
| `GET` | `/api/v1/solana/wallet-intel` | `$0.005` | Solana wallet SOL balance, executable check, recent activity, risk flags |
| `GET` | `/api/v1/solana/tx-audit` | `$0.005` | Solana transaction decoder: status, fee, compute units, SOL balance deltas |
| `GET` | `/api/v1/token/verdict` | `$0.005` | Live Solana & EVM token liquidity, volume, FDV, and deterministic risk verdict |
| `GET` | `/api/v1/market/defi-pulse` | `$0.003` | Live DeFi TVL chain rankings & market share via DeFiLlama |
| `POST` | `/api/v1/security/contract-preflight` | `$0.02` | Static security preflight for Solidity & Solana/Anchor Rust source code |
| `GET` | `/api/v1/solana/deep-due-diligence` | `$0.05` | Institutional Solana token due diligence: mint/freeze authority, DEX liquidity & market verdict, priority fees, optional wallet intelligence |
| `POST` | `/api/v1/security/pre-trade-audit` | `$0.10` | Unified pre-trade safety & liquidity audit: contract preflight, token verdict, chain DeFi TVL pulse, Solana priority fees |

## Free Discovery Endpoints

- `GET /` — Human-readable API documentation
- `GET /health` — Service health JSON
- `GET /.well-known/x402.json` (alias `/.well-known/x402`) — x402 V2 manifest
- `GET /openapi.json` — OpenAPI 3.1 specification
- `GET /pricing` — Price list for all paid endpoints
- `GET /terms` — Terms of use

## Production

- Public URL: `https://chain-intel-x402.netlify.app`
- CORS enabled for browser x402 clients (`PAYMENT-REQUIRED` / `PAYMENT-RESPONSE` exposed).

## Run & Test

```bash
npm test
npm start
```


## Quickstart (x402 v2)

1. Call a paid endpoint without payment. The server answers `HTTP 402` with a base64 `PAYMENT-REQUIRED` header listing the accepted USDC payments on Solana Mainnet and Base Mainnet.

```bash
curl -i "https://chain-intel-x402.netlify.app/api/v1/solana/deep-due-diligence?mint=EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v"
```

2. Decode the challenge, sign a payment with an x402 client wallet, and retry with the `PAYMENT-SIGNATURE` header (legacy clients: `X-PAYMENT`).

```bash
curl -si "https://chain-intel-x402.netlify.app/api/v1/solana/priority-fee" \
  | grep -i '^payment-required:' | cut -d' ' -f2 | base64 -d
```

### Node.js client (automatic payment)

```bash
npm install @x402/fetch @x402/svm @x402/evm
```

```js
import { wrapFetchWithPayment, x402Client } from "@x402/fetch";
import { registerExactSvmScheme } from "@x402/svm/exact/client";
import { registerExactEvmScheme } from "@x402/evm/exact/client";

const client = new x402Client();
registerExactSvmScheme(client, { signer: solanaSigner }); // Solana signer that authorizes the USDC transfer
registerExactEvmScheme(client, { signer: evmSigner });    // EVM account that signs the USDC EIP-3009 authorization

const fetchWithPayment = wrapFetchWithPayment(fetch, client);
const res = await fetchWithPayment("https://chain-intel-x402.netlify.app/api/v1/security/pre-trade-audit", {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({ chain: "solana", address: "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v", action: "swap" }),
});
console.log(await res.json());
```

## Machine Discovery

- OpenAPI 3.1: https://chain-intel-x402.netlify.app/openapi.json (snapshot: [`openapi.json`](./openapi.json))
- x402 resources: https://chain-intel-x402.netlify.app/.well-known/x402
- x402 manifest: https://chain-intel-x402.netlify.app/.well-known/x402.json
- LLM guide: https://chain-intel-x402.netlify.app/llms.txt (copy: [`llms.txt`](./llms.txt))
- Pricing: https://chain-intel-x402.netlify.app/pricing
- Terms: https://chain-intel-x402.netlify.app/terms


Optional support: [donate](https://botshelfvampire.github.io/donate/) (receive-only addresses on 10 networks). To put the SwapRoute swap on a site, app or Telegram mini app, see the [embed guide](https://botshelfvampire.github.io/embed-guide/).

## License

MIT

## Paid downloads

[SwapRoute Kits](https://chain-intel-x402.netlify.app/kits) sells one-time developer downloads, paid per download in USDC over x402: the x402 Seller Kit ($1.00) and the Address Check Kit ($0.50).
