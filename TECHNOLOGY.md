# Technology Notes

This snapshot reflects the project stack record dated 16 October 2026. It does not confirm a current release, deployment, or device acceptance.

- **Web:** HTML/CSS, existing JavaScript, and 38 TypeScript Web Core modules. A full TypeScript rewrite is not recorded.
- **Wallet:** A separate JavaScript UI and crypto worker uses ethers 6.15.0. The recorded scope is limited to chain 97 test-native signing and receipt handling. Public asset sending and mainnet, token, or NFT signing are not claimed.
- **Backend:** Node.js is used locally. The stack record identifies a bundled JavaScript Cloudflare Worker as the public backend; Java is not recorded as the current backend.
- **Mobile:** Kotlin is a candidate library and Swift code is partial. No released or device-accepted mobile app is recorded.
- **Smart contracts:** Solidity 0.8.30 candidate contracts have local compile evidence. No public deployment is recorded.
- **Data:** SQLite is used locally; the stack record identifies Durable Objects SQLite for public canonical records. Migration to D1, R2, AWS, or PostgreSQL is not recorded as accepted.
