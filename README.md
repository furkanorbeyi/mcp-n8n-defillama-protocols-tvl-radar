# DeFiLlama Protocols TVL & Growth Radar API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://api.llama.fi/protocols` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/defillama-protocols-tvl-radar
- **Apify Actor ID:** `furkan_orbeyi/defillama-protocols-tvl-radar`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-defillama-protocols-tvl-radar": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/defillama-protocols-tvl-radar"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "id": "2269",
  "name": "Binance CEX",
  "address": null,
  "symbol": "BNB",
  "url": "https://www.binance.com",
  "description": "Binance is a cryptocurrency exchange which is the largest exchange in the world in terms of daily trading volume of cryptocurrencies",
  "chain": "Multi-Chain",
  "logo": "https://icons.llamao.fi/icons/protocols/binance-cex",
  "audits": "0",
  "gecko_id": null,
  "cmcId": null,
  "category": "CEX",
  "chains": [
    "Ethereum",
    "Bitcoin",
    "Solana",
    "Binance",
    "Tron",
    "Ripple",
    "Doge",
    "Arbitrum",
    "Zcash",
    "Base",
    "Sui",
    "Near",
    "Arc",
    "Avalanche",
    "Plasma",
    "Aptos",
    "Litecoin",
    "Stellar",
    "TON",
    "Algorand",
    "Bitcoincash",
    "Hedera",
    "Optimism",
    "Polkadot",
    "Sonic",
    "World Chain",
    "Cardano",
    "Celo",
    "Polygon",
    "Sei",
    "Starknet",
    "Ronin",
    "Kava",
    "zkSync Era",
    "Chiliz",
    "Tezos",
    "Manta",
    "Klaytn",
    "Scroll",
    "Robinhood Chain",
    "Op_Bnb",
    "Fantom"
  ],
  "module": "binance/index.js",
  "twitter": "binance",
  "listedAt": 1668170565,
  "methodology": "All assets in wallets mentioned in Binance PoR api & wallets holding backing of binance pegged tokens are included in the tvl. We are not counting the Binance Recovery Fund wallet. On Ethereum, we also include staked ETH tracked via known withdrawal addresses.",
  "misrepresentedTokens": false,
  "tvlCodePath": "https://github.com/DefiLlama/DefiLlama-Adapters/blob/main/projects/binance/index.js",
  "slug": "binance-cex",
  "tvl": 107749432107.59593,
  "chainTvls": {
    "Op_Bnb": 0,
    "Bitcoin": 38143588894.23881,
    "Cardano": 66952107.496536694,
    "Zcash": 917237407.6230807,
    "Binance-OwnTokens": 20578575498.016384,
    "Celo": 64120067.803974055,
    "Bitcoincash": 137003361.25123808,
    "Arc": 402154025.44105643,
    "Litecoin": 245767128.88625452,
    "Klaytn": 5586420.190854674,
    "Chiliz": 12753999.93485554,
    "Tezos": 10393408.328535844,
    "Plasma": 333483181.2242802,
    "Tron": 2531946189.9338055,
    "Sonic": 98902829.41333261,
    "Robinhood Chain": 210295.18688347965,
    "Sei": 44400252.63328931,
    "Kava": 25809407.25804425,
    "Arbitrum": 929887496.1018022,
    "Hedera": 114316406.18470311,
    "Doge": 1009707462.3511851,
    "Polkadot": 105387873.02794227,
    "Near": 459459692.4907053,
    "World Chain": 68648508.70651998,
    "Avalanche": 385927543.7368935,
    "Ronin": 25878834.190872226,
    "Starknet": 27814631.549889356,
    "Scroll": 3452947.1119819004,
    "TON": 181894539.30323917,
    "Ripple": 2158543709.691086,
    "Stellar": 208713790.1471846,
    "Algorand": 160932494.1276579,
    "Manta": 8885325.245766437,
    "Optimism": 107833222.61715442,
    "Polygon": 63906561.50422026,
    "Fantom": 0,
    "Sui": 540020277.4626065,
    "zkSync Era": 13435669.151966527,
    "Op_Bnb-OwnTokens": 33839081.02034,
    "Aptos": 272118183.2064478,
    "Ethereum": 50119781277.57074,
    "Binance": 3154410714.758778,
    "Base": 541275202.3762226,
    "Solana": 4046890768.1355634,
    "OwnTokens": 20612414579.036724
  },
  "change_1h": 0.3012113742439908,
  "change_1d": -2.0260640158838186,
  "change_7d": 0.5503641936966801,
  "tokenBreakdowns": {},
  "mcap": null,
  "_sourceUrl": "https://api.llama.fi/protocols",
  "_extractedAt": "2026-12-02T12:43:41.087Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~defillama-protocols-tvl-radar/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
