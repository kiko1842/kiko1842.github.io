# WORKSPACE 26 — Independent Blockchain Infrastructure Builder

WORKSPACE 26 is an independent software-building initiative focused on making blockchain activity easier to inspect, verify, and understand.

Its primary product direction is **ZORANOVA26**: a practical platform for blockchain transaction verification, asset discovery, and wallet-deposit reconciliation.

## Product direction

ZORANOVA26 is being developed around a clear user problem: blockchain information is fragmented across networks, wallets, applications, and explorers. Users need evidence-based answers about what happened on-chain, which network was involved, and whether a transaction or deposit can be independently verified.

The product direction is to provide a simple browser experience backed by verifiable infrastructure.

## Verified technical foundation

The following work has been documented and tested:

- **Base Mainnet:** JSON-RPC connectivity verified; Chain ID 8453.
- **Alchemy:** used as the Base RPC provider.
- **Cloudflare Workers:** read-only transaction-verification service deployed.
- **API routes:** `GET /health` and `GET /tx/{transaction_hash}`.
- **Transaction evidence:** transaction and receipt retrieval tested.
- **Regression tests:** seven local regression tests passed.
- **Safety boundary:** the current verification API is read-only; it does not sign transactions or move user funds.

These statements describe the verified technical foundation. They do not imply that every planned product feature is already available to the public.

## Current development

### ZORANOVA26
Consolidating the existing transaction-verification work into a demonstrable, user-friendly product. The next priorities are to validate the public demonstration, document API behavior, and test the complete user workflow.

### Circle Wallets
Circle support confirmed that the reviewed Developer Console account is enabled for User-Controlled Wallets on Mainnet and identified Base Mainnet (`BASE`) and Arc Mainnet (`ARC`) as supported networks for that wallet product.

The Circle application integration is still in progress. No Circle User-Controlled wallet has yet been created or funded as part of this project. Google Social Login and the Circle Web SDK must be completed and tested before describing this integration as operational.

### Other networks and integrations
Polygon and other networks remain areas for research or planned expansion unless a specific integration is independently demonstrated and documented. Network coverage is not claimed merely because an API, SDK, or developer account exists.

## Roadmap

1. Consolidate the existing Base transaction-verification service and its test evidence.
2. Publish a working demonstration with clear limitations and reproducible verification steps.
3. Complete and test Circle authentication and read-only wallet/balance verification.
4. Validate the user problem with prospective users and document feedback.
5. Evaluate grants, credits, and ecosystem programs against their published eligibility rules.

## Transparency and security

- This is an independent project. It does not claim endorsement, partnership, or grant approval from Google, Circle, Alchemy, Cloudflare, Polygon, or any other organization.
- A support confirmation, developer badge, API enablement, or promotional offer is not the same as a grant, cash reward, or cloud credit.
- No grant, reward, token allocation, or revenue is guaranteed.
- Never publish API secrets, private keys, recovery phrases, user access tokens, or other credentials in this repository.
- Do not send funds or connect a wallet to this informational website.
- Features will be described as operational only after implementation and testing evidence is available.

## Links

- **Website:** https://kiko1842.github.io/
- **GitHub profile:** https://github.com/kiko1842
- **Repository:** https://github.com/kiko1842/kiko1842.github.io
- **Google Cloud:** https://cloud.google.com/
- **Circle Developers:** https://developers.circle.com/
- **Alchemy:** https://www.alchemy.com/
- **Cloudflare Workers:** https://developers.cloudflare.com/workers/

## Feedback

Technical feedback, reproducible bug reports, and suggestions for a useful verification workflow are welcome through GitHub Issues.
