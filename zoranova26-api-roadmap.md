# ZORANOVA26 API Documentation & Scalar Registry Roadmap

**WORKSPACE 26 · ZORANOVA26**  
**Status:** Preparation and evaluation  
**Last updated:** 2026-12-23

## Overview

WORKSPACE 26 is preparing the existing ZORANOVA26 Blockchain Operations Monitor API for formal OpenAPI documentation and evaluation in Scalar Registry.

The objective is to make existing API behavior discoverable, testable, and maintainable while keeping implementation, documentation, and evidence clearly separated.

This is an independent developer project. Scalar has not been confirmed as a partner, sponsor, or endorser. No special offer, credits, funding, or grant has been confirmed.

## Existing API implementation

The current Worker source defines these read-only GET routes:

| Endpoint | Purpose | Current evidence status |
|---|---|---|
| `/health` | Service metadata | Implemented |
| `/health/rpc` | Base RPC connectivity and chain ID check | Implemented |
| `/tx/{transaction_hash}` | Base transaction and receipt lookup | Implemented and previously tested |
| `/balances/polygon/{account_address}` | Sequence Indexer token-balance lookup | Implemented; live credentialed verification pending |
| `/balances/evm/{account_address}` | Sequence Indexer Gateway balance lookup | Implemented; live credentialed verification pending |

The service is read-only. It does not sign transactions, custody assets, or initiate transfers.

## Documentation prepared in GitHub

The implementation repository contains:

- [OpenAPI 3.1 specification](https://github.com/kiko1842/zoranova26-blockscout-api/blob/main/openapi.yaml)
- [Scalar Registry evaluation roadmap](https://github.com/kiko1842/zoranova26-blockscout-api/blob/main/docs/SCALAR-API-REGISTRY-ROADMAP.md)
- [Implementation repository](https://github.com/kiko1842/zoranova26-blockscout-api)

The OpenAPI file is an initial draft based on the current Worker source and repository records. It must pass independent OpenAPI validation and endpoint-by-endpoint review before being treated as a final API contract.

## Roadmap

### 1. Specification validation
- [ ] Validate OpenAPI 3.1 syntax.
- [ ] Compare paths, parameters, status codes, and response shapes with the Worker implementation.
- [ ] Confirm the production server URL and current availability.
- [ ] Review examples for privacy and secret exposure.

### 2. Scalar Registry evaluation
- [ ] Confirm account access and plan limits.
- [ ] Import the OpenAPI specification.
- [ ] Check that all five routes render correctly.
- [ ] Confirm API testing does not require exposing server-side credentials.
- [ ] Record any costs, permissions, or feature restrictions.

### 3. GitHub and CI/CD assessment
- [ ] Review requested GitHub permissions before authorization.
- [ ] Prefer read-only access for initial evaluation.
- [ ] Test specification retrieval from the existing repository.
- [ ] Evaluate CI validation separately.
- [ ] Document disconnect and rollback steps before enabling synchronization.

### 4. GitBook and public documentation
- [ ] Retain GitBook as the broader project documentation home.
- [ ] Link to Scalar API reference only after successful import and review.
- [ ] Keep implemented, tested, planned, and externally verified work clearly distinguished.

### 5. Maintenance
- [ ] Validate specification changes whenever API behavior changes.
- [ ] Record test dates and commit references.
- [ ] Recheck provider behavior and supported networks.
- [ ] Keep credentials and sensitive operational data out of public documentation.

## Evidence and limitations

**Prepared:** Initial OpenAPI specification and GitHub roadmap.

**Not yet evidenced as complete:** OpenAPI validator pass, Scalar Registry import, Git synchronization, published Scalar API reference, and live credentialed Sequence provider verification.

The presence of this roadmap is evidence of planned documentation work, not proof that the remaining milestones have been completed.

## Security controls

Never publish API keys, `SEQUENCE_PROJECT_ACCESS_KEY`, RPC credentials, OAuth tokens, private keys, seed phrases, or recovery phrases. Do not enable write access, automated deployment, or paid subscriptions as part of the initial evaluation.

## Change log

- 2026-12-23 — Initial public roadmap page prepared and linked to the GitHub OpenAPI and roadmap artifacts.
