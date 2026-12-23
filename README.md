# WORKSPACE 26 — Independent Blockchain Infrastructure Builder

WORKSPACE 26 is an independent software-building initiative focused on making blockchain activity easier to inspect, verify, and understand.

Its flagship product direction is **ZORANOVA26**, an early-stage read-only platform for blockchain transaction verification, asset discovery, and wallet-deposit reconciliation.

## Public portfolio

**Live site:** https://kiko1842.github.io/  
**GitHub profile:** https://github.com/kiko1842

The site presents the product direction, technical evidence, integration maturity, limitations, and next milestones. It is intentionally transparent about what is implemented versus exploratory.

## Verified technical foundation

- **Base Mainnet:** JSON-RPC connectivity verified; chain ID 8453.
- **Alchemy:** used as the Base RPC provider.
- **Cloudflare Workers:** read-only transaction-verification service deployment documented.
- **API routes:** `GET /health`, `GET /health/rpc`, and `GET /tx/{transaction_hash}`.
- **Transaction evidence:** transaction and receipt retrieval tested.
- **Automated tests:** successful GitHub Actions runs recorded for PR #7 and PR #9 in the implementation repository.
- **Sequence Indexer:** read-only Polygon and supported-EVM balance routes implemented, with validated pagination; live credentialed provider verification remains pending.
- **Safety boundary:** the current API is read-only; it does not sign transactions or move user funds.

These statements describe specific documented engineering work. They do not imply that the complete product is finished or that every route is currently available to the public.

## API documentation roadmap

- [ZORANOVA26 API documentation and Scalar Registry roadmap](https://kiko1842.github.io/zoranova26-api-roadmap.html) — OpenAPI preparation, Registry evaluation gates, evidence status, and security controls.

## Public case study

- [Beaconcha.in Ethereum data-provider trial](https://kiko1842.github.io/beaconchain-api-trial.html) — exploratory dashboard/API research, clearly separated from verified production integrations and ownership claims.

## Current development gates

1. Complete clean-install validation with a committed dependency lockfile.
2. Recheck production Worker health and document current results.
3. Verify Sequence balance routes against the live provider using the authorized server-side secret.
4. Publish a reproducible end-to-end demonstration.
5. Test the workflow with prospective users and document feedback.
6. Evaluate funding opportunities against published eligibility requirements.

## Transparency and security

- WORKSPACE 26 is independent. It does not claim endorsement, partnership, or grant approval from Google, Circle, Alchemy, Cloudflare, Polygon, Beaconcha.in, or any other organization.
- API enablement, developer badges, support messages, and promotional offers are not proof of grants, cash rewards, or cloud credits.
- No grant, reward, token allocation, or revenue is guaranteed.
- Never publish API secrets, private keys, recovery phrases, user access tokens, or other credentials.
- The informational website does not process payments, move funds, or ask visitors to connect a wallet.
- Features are described as operational only when supported by implementation and testing evidence.

## Technology references

- [Circle Developers](https://developers.circle.com/)
- [Alchemy](https://www.alchemy.com/)
- [Cloudflare Workers](https://developers.cloudflare.com/workers/)
- [Beaconcha.in](https://beaconcha.in/)

Technical feedback, reproducible bug reports, and suggestions for a useful verification workflow are welcome through GitHub.
