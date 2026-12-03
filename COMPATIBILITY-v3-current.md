# Compatibility Matrix

What versions of the runtime, the Canton platform, the Daml contracts,
the x402 wire protocol, and the published packages work together. This is
the reference for "will version X of the client talk to version Y of the
facilitator on network Z", and the checklist to re-run before any major
platform upgrade.

Last updated: 2026-12-03. Package versions are npm `latest` on that date;
wire fields match the live `GET https://facilitator.ftptech.xyz/supported`.
Section 1 is read from the source repository's manifests and lockfile on
the same date. MainNet dates come from the Canton Foundation SV operations
calendar (https://sv-cal.canton.foundation), converted from US Eastern to UTC.

## 1. Runtime and toolchain

| Layer | Required | Resolved version |
|---|---|---|
| Node.js | `>=22` (root `engines`) | `node:22-alpine` image tag; CI runs Node 22 |
| Package manager | pnpm 9.12.0 (pinned via `packageManager`, installed by corepack) | same; the facilitator `Dockerfile` also corepack-pins `pnpm@9.12.0` |
| PostgreSQL | 16.x | `postgres:16` in the mainnet-standalone and pay-proxy composes; `postgres:16-alpine` in the devnet, testnet and facilitator composes |
| Docker base image | `node:22-alpine` (build + runtime stages) | same |
| Rust | 1.99.1, only in a build stage of the facilitator image | `rust:1.99.1-slim-bookworm` |
| TypeScript | 6.0 | 6.0.3 |
| Test runner | vitest 2.1 | 2.1.9 |
| Lint | eslint 10 / typescript-eslint 8, `--max-warnings 0` | 10.15.0 / 8.72.2 |

Two packages set their own Node floor: `@ftptech/canton-agent-wallet` and
`@ftptech/canton-x402-mcp` declare `node >=20.18.1`, what their `undici` 7
dependency needs, because agents and MCP hosts install them standalone.
`@ftptech/canton-party-replication` declares `>=22`. The other published
packages declare no `engines`.

## 2. Canton platform, Daml, and Splice

| Component | Version | Notes |
|---|---|---|
| Canton participant | 3.6, 3.7 | Canton 3.6 disables `/v2/updates/transaction-by-id` and the top-level ACS `filter`/`verbose` fields; 3.7 removes them. Anything that calls a participant directly needs `@ftptech/x402-canton-ledger` 0.6.2 or later (section 7). Onboarding on a protocol version 37 synchronizer needs Canton 3.7.1 or later and ledger 0.6.6. MainNet adopts protocol version 37 in a logical synchronizer upgrade on 2026-12-12 at 14:00 UTC, after a topology freeze from 2026-12-11 14:00 UTC. Every participant needs Splice 0.10.x (Canton 3.7) for it |
| Splice | 0.10.x | MainNet moved to the 0.10 line on 2026-11-16, and its Daml models are in effect since 2026-12-01 (operational parties, section 6). Splice 0.9.0 removed Scan v0/v1 `holdings/state`; the facilitator reads Scan v2 |
| Daml SDK (contracts) | 3.4.11 | pinned in every `daml.yaml` and in CI; minimum 3.4.11 (`3.4.0` does not exist) |
| Daml-LF target | 2.1 (`--target=2.1`) | required for the Canton 3.4/3.5 line |
| OpenJDK (to build a DAR) | 21 | Canton 3.4+ will not start on 17 |

### Daml packages

The `transfer-factory` money path uses **no custom DAR**. It settles
entirely through Splice token-standard interfaces plus the Amulet
`TransferPreapproval`, all resolved at runtime via `#package-name`
references, so the stack survives Splice package upgrades without a
recompile. (The legacy `x402-direct` DAR that backed `allocation-direct`
has been retired and is no longer in the repository.)

The Daml SDK / LF / JDK rows above are the toolchain for the repo's
remaining auxiliary DARs (the provider / marker-sim / escrow / cip56-test
packages under `packages/daml*` and `daml/`), none of which the money
path uploads.

At runtime the transfer-factory path binds these Splice interfaces and
templates (suffix-matched against the Scan-resolved templateIds), never a
repo-built package:

| Interface or template (via `#package-name`) | Used for |
|---|---|
| `Splice.Api.Token.TransferInstructionV1`: `TransferFactory` (choice `TransferFactory_Transfer`) and `TransferInstruction` | the payment the payer signs and the facilitator relays |
| `Splice.AmuletRules:AmuletRules`, choice `AmuletRules_CreateTransferPreapproval` | merchant self-provisions its `TransferPreapproval` |
| `Splice.Amulet:Amulet` | payer holdings + the facilitator's fee inputs |
| `Splice.AmuletRules:TransferPreapproval` | the live merchant preapproval that lets the incoming transfer resolve `direct` |

A CIP-56 registry token resolves its transfer factory and preapproval on
its own registry (`CANTON_X402_TOKEN_REGISTRIES`).

## 3. x402 wire protocol

| Property | Value |
|---|---|
| x402 version | 2 |
| Scheme | `exact` (only) |
| Headers | `PAYMENT-REQUIRED` (402 challenge), `PAYMENT-SIGNATURE` (payment), `PAYMENT-RESPONSE` (settlement). The v1 `X-PAYMENT` header is not supported |
| 402 challenge | `accepts[]` carried in the `PAYMENT-REQUIRED` header (base64 JSON) |
| `accepts[].extra` | `assetTransferMethod`, `feePayer`, `synchronizerId`, `instrumentId {admin, id}`, `executeBeforeSeconds`, `memo` (optional) |
| Payload carriage | inline only (`/supported` advertises `carriages: ["inline"]`) |
| Payload fields | `assetTransferMethod`, `preparedTransaction` (base64 gzip), `preparedTxHash`, `signature`, `hashingSchemeVersion` (optional). There is no `payer` field; the facilitator derives the payer from the signed transfer. `payer` appears only in the `/verify` and `/settle` responses |
| Asset | `CC` (also accepts `canton-coin` and the `<admin>::Amulet` form) or a CIP-56 token as `<admin>::<id>` plus `extra.instrumentId` (section 3.1) |
| Amount encoding | atomic integers on the wire, 10^10 units per token for every instrument (1 CC = `"10000000000"`, 0.0025 USDCx = `"25000000"`) |
| Header size | every hop must accept a `PAYMENT-SIGNATURE` header of at least 16 KiB (a real one is about 8-10 KiB). nginx: `large_client_header_buffers 4 16k;` |

The upstream x402 spec (`specs/schemes/exact/scheme_exact_canton.md` in
x402-foundation/x402, added in #2634 and revised in #3242 on 2026-10-28)
covers Canton Coin and CIP-56 registry tokens. Both name the instrument in
`extra.instrumentId`. `/supported` names the facilitator party in
`extra.feePayer` and in `signers` under `canton:*`.

### 3.1 Instruments on MainNet

All instruments use 10 decimals. Do not use 6-decimal USDC units.

| Symbol | Admin | Id | In `/supported` |
|---|---|---|---|
| CC | `DSO::1220b1431ef217342db44d516bb9befde802be7d8899637d290895fa58880f19accc` | `Amulet` | implied, not listed |
| USDCx | `decentralized-usdc-interchain-rep::12208115f1e168dd7e792320be9c4ca720c751a02a3053c7606e1c1cd3dad9bf60ef` | `USDCx` | admin + instrumentId |
| CBTC | `cbtc-network::12205af3b949a04776fc48cdcc05a060f6bda2e470632935f375d1049a8546a3b262` | `CBTC` | admin + instrumentId |
| USDXLR | `excellar-issuer::12203d1e36930ee0e3fbb898add7e222a47ae9d2a5f0f6187e3a446ea32f871ce2ca` | `USDXLR` | admin + instrumentId |
| cETH | `rails-cethMain-1::12200350ba6e96e3b701c3048b5aa013a8c1c08833e8ebf54339cff581055c29003a` | `cETH` | admin + instrumentId |
| eXAG | `ember-silver::1220ad9c097ae75192b4716854fa413aa8582c86a62b16714663cdab55e025cc79c4` | `eXAG` | admin + instrumentId |
| eXAU | `ember-gold::1220ad9c097ae75192b4716854fa413aa8582c86a62b16714663cdab55e025cc79c4` | `eXAU` | admin + instrumentId |
| TRKXRWA | `trakx-issuer::1220f2acce9d7491505ee5fabb548e9975bbf0f8efaae98404d7399922fb48a03aeb` | `TRKXRWA` | admin + instrumentId |
| cSOL | `rails-csol::1220422e7e9e1ec4a30bd850c92ff5fd1fcac1eddb694aa202ce9b75c5e4f31a0058` | `cSOL` | admin + instrumentId |
| BETH | `beth-network::1220704c3cebc23916785557ebe79a5c7f68d034890a5b15690ea7ce050c7d463075` | `BETH` | admin + instrumentId |
| HANDL | `handl-issuer::12207ac147ad3e95894e7a507da3f04a819e8996f0bdf31c084ab3b77e51746b03cf` | `HANDL` | admin + instrumentId |
| (not named) | `rails-csol::12200350ba6e96e3b701c3048b5aa013a8c1c08833e8ebf54339cff581055c29003a` | (not named) | admin only |

The last row is a second registrar under the `rails-csol` name. The
wallet's `cSOL` is the `rails-csol::1220422e…` instrument.

A payer paying in a token uses `canton-agent-wallet pay --asset <SYM>` and
must list the instrument in `CANTON_AGENT_PAYABLE_INSTRUMENTS`
(`<admin>|<id>,...`). See section 6 for the minimum versions.

### Wire history (the breaking boundaries)

| Date | Change | Package boundary |
|---|---|---|
| 2026-06-29 | scheme `exact-canton` renamed to `exact` | core/client 0.3.0 |
| 2026-07-09 | `payload.payer` dropped (a legacy `payer` is ignored) | client 0.6.1 |
| 2026-08-23 | inline carriage only; the stash `submissionRef` carriage removed | core/client/agent-wallet 1.0.0 |
| 2026-11-08 | a repeat of a settled payment is refused with `invalid_exact_canton_payment_already_settled` and its original `updateId`. This is the facilitator default, `CANTON_X402_SETTLE_ANSWERS=spec`; `legacy` keeps the recorded success | express 0.2.9, next 0.2.8 |

A client on the `exact-canton` string will not match a facilitator that
advertises only `exact`. A client that sends the stash carriage is
refused with `invalid_exact_canton_missing_proof`. Production advertises
`exact` with the inline carriage only.

## 4. Payment method (`assetTransferMethod`)

The facilitator speaks ONE method: **`transfer-factory`**. The legacy
`allocation-direct`, `external-party-amulet-rules` (v1) and
`cip56-transfer-factory` methods have been removed from the type union;
`transfer-factory` is the sole `exact`-scheme settlement path.

| Method | Sponsored gas | Client nonce | Merchant preapproval | Settle mechanism |
|---|---|---|---|---|
| `transfer-factory` | yes (facilitator relays) | none (per-holding + `executeBefore` deadline) | yes | payer signs a relay-prepared `TransferFactory_Transfer`; the facilitator relays it (interactive ExecuteSubmission) in ONE tx; no custom DAR, no custody |

The merchant MUST hold a live `TransferPreapproval` for each instrument it
accepts. For Canton Coin it self-provisions one with
`canton-agent-wallet preapproval`: its OWN key, single controller
(`actAs=[party]`, `provider = receiver = party`), no operator token, so the
incoming transfer resolves `direct` and settles in a single
facilitator-relayed transaction. A CIP-56 token needs
`preapproval --admin <registrar> --id <instrument>` once per token. A
preapproval lasts 30 days by default (`--days`); renew it before it
expires. Without it the transfer resolves to a two-step Pending and
`/settle` fails closed with `invalid_exact_canton_preapproval_missing`.

`/supported` advertises `transferMethods: ["transfer-factory"]` and
`carriages: ["inline"]`.

## 5. Networks

Auth is enforced per network. The faucet is a single env-gated feature
(`CANTON_X402_FAUCET_ENABLED`, default OFF), NOT a per-network code branch;
the faucet column below is intended availability, not a hard switch.

| Network | `transfer-factory` | Faucet (intended) | Auth (enforced) |
|---|---|---|---|
| LocalNet | yes | n/a | unsafe HMAC |
| DevNet | yes | yes | OIDC |
| TestNet | yes | yes | OIDC |
| MainNet | yes | no | OIDC |

`CANTON_NETWORK` takes `canton:devnet`, `canton:testnet` or
`canton:mainnet`, the identifiers in the upstream spec. The hosted
facilitator advertises `canton:mainnet`.

On `canton:mainnet`, `canton-agent-wallet` 2.12.0 and later sign a new
wallet's hosting only for participants the wallet pins: `FTP-validator-2`
or `FTP-validator-1` alone, or the co-validated set below. A relay on
another MainNet participant cannot create wallets with these versions.
DevNet and TestNet keep the earlier check when the caller names the
network (`--network` or `CANTON_AGENT_NETWORK`); without that the wallet
applies the MainNet check.

### Co-validated onboarding (agent-wallet 2.12.0)

| Wallet | Relay | Result |
|---|---|---|
| 2.12.0 or later | `CANTON_X402_COVALIDATORS` set to the pinned set | the party is hosted on `FTP-validator-2`, `nodejumper-main-1` and `qasara-validator-1`, each confirming, threshold 2 |
| 2.12.0 or later | without it | one host, no error |
| 2.11.x or earlier | any | one host. A relay offers co-validation only to a wallet that sends the capability `covalidation-v1:<hash>` |

A finalize the relay cannot confirm leaves `pendingOnboarding` in
`wallet.json`, and the next command resumes it. Do not roll a relay back
below the co-validation release while `CANTON_X402_COVALIDATORS` is set.

## 6. Published packages

All under the `@ftptech` scope on npm, Apache-2.0. Internal dependencies
use the `workspace:^` protocol, which resolves to a caret range at publish
time so patch releases propagate to fresh installs.

| Package | Version | Depends on (internal, published range) | Role |
|---|---|---|---|
| `x402-canton-core` | 1.9.3 | (none) | wire types and verify-before-sign checks for the `exact` scheme |
| `x402-canton-ledger` | 0.6.6 | (none) | JSON Ledger API v2 + Scan client |
| `x402-canton-client` | 1.4.0 | core ^1.9.0, ledger ^0.6.5 | buyer-side payment scheme |
| `x402-canton-express` | 0.2.10 | core ^1.9.2 | merchant middleware for Express |
| `x402-canton-next` | 0.2.8 | core ^1.9.0 | merchant middleware for Next.js |
| `canton-agent-wallet` | 2.13.0 | core ^1.9.3, client ^1.4.0, ledger ^0.6.6 | self-custody wallet CLI and payer library (`makePayingFetch`) |
| `canton-x402-mcp` | 2.10.0 | core ^1.9.3, agent-wallet ^2.12.0 | MCP server wrapping the wallet |
| `canton-party-replication` | 1.1.0 | (none) | operator kit for moving a party to another node |

Merchant plugins for the official x402 SDKs in other languages, also
Apache-2.0:

| Package | Version | Needs | Works with |
|---|---|---|---|
| Go module `github.com/FTP-Tech-LLC/x402-canton-merchant/go` | v0.1.1 | Go 1.26.10, `github.com/x402-foundation/x402/go/v2` v2.31.0 | `net/http`, gin, echo v4 |
| PyPI `ftptech-x402-canton` | 0.1.1 | Python 3.10, `x402>=2.28,<2.29` | FastAPI, Flask |

Third-party pins live in the package that actually uses them:

- **facilitator** (private, not published): `fastify ^5.12.8`, `pg ^8.23.1`, `undici ^7.30.2`, `pino ^10.4.0`, `prom-client ^15.1.3`.
- **agent-wallet**: `@canton-network/core-tx-visualizer` and `@canton-network/core-ledger-proto` at `~1.4.0` (tilde: patch drift only), `undici ^7.30.2`.
- **ledger**: `@canton-network/core-tx-visualizer ~1.4.0`.
- **mcp**: `@modelcontextprotocol/sdk ^1.32.2`, `zod ^3.25.76`.
- **party-replication**: `@grpc/grpc-js 1.14.7`, `@grpc/proto-loader 0.8.1`, exact pins.
- **pay-proxy** (private): shares `fastify ^5.12.8`, `pg ^8.23.1`, `undici ^7.30.2`.

The facilitator and pay-proxy services are not published to npm; they
ship as Docker images built from the same workspace.

### Minimum versions against the current facilitator

| Use | Minimum | Why |
|---|---|---|
| Any payment | `x402-canton-client` 1.0.0, `canton-agent-wallet` 1.0.0, `canton-x402-mcp` 1.0.0 | inline carriage only; older clients default to the removed stash carriage |
| Merchant middleware | `x402-canton-express` 0.2.9, `x402-canton-next` 0.2.8 | they read the facilitator's default settle answers. Older versions need `CANTON_X402_SETTLE_ANSWERS=legacy` on the facilitator, and before 0.2.3 they miss the payment-gate and settle-replay fixes |
| CIP-56 token payments | `canton-agent-wallet` 1.4.3 (core 1.2.1) | earlier versions refuse to sign current registry-token transfers |
| CBTC | `canton-agent-wallet` 2.3.2 and core 1.3.1 | CBTC changed its reward beneficiary on 2026-10-14 |
| Splice 0.10 operational parties (MainNet from 2026-12-01) | `canton-agent-wallet` 2.8.2 (core 1.9.2) | earlier versions refuse a payment to a merchant whose preapproval provider's featured app right names operational parties |
| TRKXRWA, BETH, cSOL | `canton-agent-wallet` 2.10.0 | the first version that knows these tokens |
| HANDL | `canton-agent-wallet` 2.11.0 | the first version that knows HANDL |
| Co-validated onboarding | `canton-agent-wallet` 2.12.0, `canton-x402-mcp` 2.10.0 | section 5 |
| Moving a party to another node | `canton-agent-wallet` 2.13.0 (`rehost sign`), `canton-party-replication` 1.1.0 | the table below |
| Direct participant access on Canton 3.6 | `x402-canton-ledger` 0.6.2 | `eventFormat` ACS reads and `update-by-id` |
| Onboarding on a protocol version 37 synchronizer | `x402-canton-ledger` 0.6.6 and Canton 3.7.1 on the participant | `generate-topology` takes `protocolVersion`, so the relay keeps the v30 topology format that agent wallets check |

The wallet and MCP talk only to the relay, so the ledger floor applies to
code that calls a participant directly.

### Moving a party to another node

| Piece | Works with |
|---|---|
| `canton-agent-wallet rehost sign` (2.13.0 or later) | topology v30 (protocol versions 34-36) and v31 (protocol version 37); shapes `add`, `final`, `abort`; no relay or node needed |
| `canton-party-replication` 1.1.0 | Canton 3.7 or later (Splice 0.10.x), admin API v30, Node 22 or 24. The topology version follows the synchronizer id (`::37-N` is v31); `--topology-pv` overrides it |
| `import` on the target | refused after the activation, whatever the node's version: isolate the target before the source loads |
| `import-snapshot` | needs `enable-repair-commands` on the target |

The kit was run on a LocalNet at protocol versions 36 and 37 (Canton
3.7.5, one source on 3.7.2). On MainNet, a co-host ran its read-only
`psid` and `status` against its participant on 2026-12-03 and saw the
co-validated hosting; a full move has not been run on MainNet.

## 7. JSON Ledger API v2 surface

The facilitator + ledger client use a small slice of the JSON Ledger
API v2. The endpoint-specific body shapes matter and are easy to get
wrong. The shapes below are the ones that work on Canton 3.6.

| Endpoint | Body shape / note | Used for |
|---|---|---|
| `/v2/state/ledger-end` | offset read | ledger-end before an interactive execute / preapproval; readiness |
| `/v2/state/active-contracts` | filter inside `eventFormat` (`filtersByParty`, `verbose`), accepted since Canton 3.3; the top-level `filter`/`verbose` fields are rejected on 3.6. Large parties are read in `?limit=N` slices (200 per read). Ledger 0.6.1 or later | ACS reads (holdings, preapprovals, fee inputs) |
| `/v2/interactive-submission/prepare` | prepare | transfer-factory pay, relay submit and merchant self-preapproval prepare |
| `/v2/interactive-submission/execute` | execute; requires `deduplicationPeriod` (`{Empty:{}}`) | transfer-factory settle relay, relay execute and self-preapproval commit |
| `/v2/updates/update-by-id` | `TRANSACTION_SHAPE_ACS_DELTA` with a wildcard filter per requesting party by default; `TRANSACTION_SHAPE_LEDGER_EFFECTS` for full effects. Replaces `/v2/updates/transaction-by-id`, which Canton 3.6 disables. Ledger 0.6.2 or later | the settle funds-moved gate (a **participant** read, not Scan) |
| `/v2/updates` | one bounded page in the ledger-effects shape. Ledger 0.6.3 or later | the relay's Tradecraft fills feed |
| `/v2/events/events-by-contract-id` | can read a contract through its interfaces, views included | relay reads of registry holdings beyond the first slice |
| `/v2/commands/submit-and-wait-for-transaction` | wrapped: `{commands: {commandId, actAs, commands, ...}}` | non-interactive submits: markers, the faucet, the legacy merchant registry and provider preapproval |
| `/v2/commands/completions` | every completion for a commandId after an offset | a marker's outcome after a lost answer |
| `/v2/parties/external/generate-topology`, `/v2/parties/external/allocate` | `protocolVersion` (Canton 3.7.1 or later) sets the topology format. Ledger 0.6.6 or later | relay onboarding; `allocate` is also the one call to each co-validating host |
| `/v2/parties/{party}` | party details (`isLocal`) | the relay's check that a co-validated party is active |
| `/v2/users/{id}/rights` | user rights | relay onboarding grants |

Not on the money path anymore: the Scan `getUpdateById` read
(`/api/scan/v2/updates/...`) that backed the removed cip56 verify path has
no live caller. And `submit-and-wait-for-transaction-tree` is not used
anywhere; it is listed only as an upgrade tripwire (deprecated in 3.4,
removed in 3.5, and common in older Canton snippets, so any external
script still calling it breaks on a 3.5 participant). Before any
participant major upgrade, follow the participant upgrade steps in the
[maintenance playbook](https://github.com/FTP-Tech-LLC/x402-canton-maintenance-playbook/blob/main/maintenance-playbook.md).

## 8. Support and upgrade policy

- Published packages follow semver. Internal dependencies use the
  `workspace:^` protocol (caret at publish); a minor bump of `core`
  reaches dependents on their next install.
- `@canton-network/*` are tilde-pinned (`~1.4.0`) in `ledger` and
  `agent-wallet`: patch drift only, no automatic minor upgrades.
- The money path ships **no custom DAR**: it binds Splice interfaces by
  `#package-name`, so it rides Splice package upgrades without a
  recompile. Re-vet only if a Splice interface's package name or a bound
  choice signature (`AmuletRules_CreateTransferPreapproval`,
  `TransferFactory_Transfer`) changes. The auxiliary DARs still target LF 2.1
  across the Canton 3.4.x/3.5.x lines.
- A scheme-name or envelope-field change is a breaking change and gets a
  major bump on `core` plus a coordinated facilitator redeploy, because
  it moves the `exact` boundary in section 3.
