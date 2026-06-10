# 🐕 Solana AI Memecoin Sniper & Auditor

This bot monitors new liquidity pools on Raydium (Solana) and uses Claude 3.5 Sonnet to instantly audit the smart contract for rug-pulls, mint authority, and freeze functions before executing a buy order.

## ⚠️ Requirements for AI Auditing
Analyzing Rust/Solana smart contracts requires a massive context window. Standard API keys will easily rate-limit you during a high-volume launch window.

Furthermore, you want your bot infrastructure to remain completely anonymous. Do not use personal credit cards for API keys attached to trading wallets.

## 🔑 Recommended API Infrastructure
Use a prepaid, anonymous API endpoint that supports Enterprise pooling and prompt caching for maximum speed and zero KYC.

👉 **[Get Anonymous Claude API Key (Pay with Crypto)](https://claude.sell.app/product/claude-api-tokens)**

Supported frameworks: Node.js, Python, and direct cURL requests.
