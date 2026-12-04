# Zano Asset Guard

**Zano Asset Guard** is an open-source, client-side Confidential Asset (CA) security scanner, 64-character Asset ID verifier, and Ionic Swap spoofing detector built for the Zano ecosystem.

Unlike EVM networks where malicious smart contracts can drain wallets via `approve()` exploits, Zano Confidential Assets are native protocol assets secured by ring signatures and stealth addresses. However, anyone can deploy a custom CA with a lookalike ticker (such as spoofing `fUSD`). **Zano Asset Guard** helps users and OTC traders verify authentic 256-bit Asset IDs before whitelisting assets or executing peer-to-peer Ionic Swaps.

## Key Features

- **64-Hex Asset ID Validation:** Verifies cryptographic 256-bit Asset ID formatting and matches against official Zano ecosystem identifiers (`ZANO`, `fUSD`).
- **Lookalike & Unicode Homoglyph Spoof Detection:** Flags non-ASCII characters (e.g., `fUSÐ`) and unauthorized attempts to impersonate protected ecosystem tickers.
- **Wallet & Ionic Swap Triage:** Guides users on how to safely handle unlisted Confidential Assets without exposing balances.
- **EVM vs. Zano Security Reference:** Clarifies why Zano CAs eliminate smart-contract approval drain risks while emphasizing Asset ID verification.

## License

Released under the [MIT License](LICENSE).
