---
CIP: "?"
Title: Web-Wallet Bridge - Adding and switching networks
Category: Wallets
Status: Proposed
Authors:
  - Philip DiSarro <philipdisarro@gmail.com>
Implementors: []
Discussions:
  - Earlier proposal for network selection during wallet connection: https://github.com/cardano-foundation/CIPs/pull/209
  - Prior discussion of network determination: https://github.com/cardano-foundation/CIPs/pull/972
Created: 2026-12-08
License: CC-BY-4.0
---

## Abstract

A dApp can ask a Cardano wallet to save a supported L2 or sidechain with `addNetwork` and select it with `switchNetwork`. Both calls identify the network by its stable `chainId`. Adding supplies the connection details. Switching takes only the ID. The wallet uses its existing network selector and prompts the user before changing the active network.

## Motivation: Why is this CIP necessary?

Two Midgard rollups can settle on the same Cardano testnet. A dApp needs to tell the wallet which rollup to use, even when the wallet has never seen it. CIP-0030 and CIP-0142 let a dApp read the connected Cardano network ID and magic. To use a new rollup, a dApp also needs a way to suggest its endpoint and request a switch. [CIP-0030](../CIP-0030/README.md) · [CIP-0142](../CIP-0142/README.md)

## Specification

Capitalised requirement terms follow [BCP 14](https://www.rfc-editor.org/info/bcp14).

### Wallet interface

An implementing wallet exposes the following methods at `window.cardano[walletKey].networks.v1` before connection. Before CIP number assignment, prototypes use `provider.experimental.networks.v1`. A dApp checks for both methods on the provider the user selected. Incompatible changes require a new version.

```ts
interface AddNetworkRequest {
  chainId: string;
  blockExplorerUrls?: string[];
  chainName?: string;
  iconUrls?: string[];
  nativeCurrency?: {
    name: string;
    symbol: string;
    decimals: number;
  };
  rpcUrls?: string[];
}

interface WalletNetworksV1 {
  addNetwork(request: AddNetworkRequest): Promise<null>
  switchNetwork(request: { chainId: string }): Promise<null>
}
```

Each L2 or sidechain chooses a distinct positive integer for each deployment and publishes it as a lowercase hexadecimal string matching `^0x[1-9a-f][0-9a-f]{0,63}$`. The ID stays the same when an operator or URL changes. Wallets MUST reject noncanonical input and compare IDs as strings. A wallet MAY also accept canonical CIP-0034 identifiers for its configured Cardano L1 networks. For example, `switchNetwork({ chainId: "cip34:0-1" })` selects Cardano pre-production. [CIP-0034](../CIP-0034/README.md)

`rpcUrls` lists interchangeable RPC services for the requested chain. Each entry MUST be an absolute HTTPS or WSS URL. The wallet uses the supplied RPC URL as given, including its path. A new chain requires at least one RPC service. If the dApp omits `rpcUrls`, the wallet MAY use services it already knows for that ID. If none are available, or if the dApp supplies an empty list, it MUST reject with `InvalidRequest`.

The remaining fields are optional display metadata. `chainName` is a plain-text label. `blockExplorerUrls` links to block explorers and `iconUrls` links to images. Entries in either list MUST be absolute HTTPS URLs. If `nativeCurrency` is supplied, its name and symbol MUST be nonempty strings and its decimals a nonnegative integer giving the number of decimal places used to display amounts. Wallets MAY use trusted metadata of their own. A suggested name, symbol or icon MUST NOT override the chain ID or a known currency denomination.

### Checking an RPC service

Before saving a new chain, the wallet MUST query each RPC service for the ID of the chain it serves. The wallet uses an integration it supports. For example, an EVM-compatible sidechain exposes `eth_chainId`. For Cardano L2 services without a native chain-ID method, this CIP proposes `cardano_chainId`: a JSON-RPC 2.0 call with an empty parameter list and the canonical chain ID string as its result. A Midgard RPC service can implement this method. [EIP-695](https://eips.ethereum.org/EIPS/eip-695)

```json
{"jsonrpc":"2.0","id":1,"method":"cardano_chainId","params":[]}
```

```json
{"jsonrpc":"2.0","id":1,"result":"0x1234"}
```

Use the fallback only when there is no native method or the service reports method-not-found (−32601). The wallet MUST reject a mismatch, malformed reply or failed check with `VerificationFailed`, even if another service matches. A matching reply catches configuration errors. It does not authenticate the operator or establish that the wallet can transact on the chain.

### Adding a network

1. Validate the request. Obtain authorisation for the requesting origin before contacting suggested hosts or revealing saved chains. Show the origin, chain ID and RPC hosts when requesting approval. The wallet MAY also show the suggested display metadata.
2. Look up the network by `chainId`. An authorised repeat add succeeds with `null` and preserves the saved configuration. A repeated request cannot replace RPC services or currency metadata.
3. For a new entry, verify the RPC services and ensure the wallet can transact on the chain using a supported integration. Reject an unsupported chain with `UnsupportedNetwork`. Save only with explicit user approval, then resolve with `null`. Concurrent adds for the same ID MUST preserve the first saved configuration. Adding leaves the active network and sessions intact. Failure saves nothing.

### Switching networks

A wallet MAY apply a switch globally or within its existing connection scope (for example, per origin). Before revealing the current network or whether a target is configured, the wallet MUST obtain authorisation for the origin. For a change it MUST show the requesting origin, destination chain ID and scope of the change, including whether other connected sites will be affected. Obtain user confirmation before switching. Switching to an unknown ID rejects with `UnknownNetwork`. An authorised switch to the already active ID resolves with `null` and keeps existing sessions usable.

On approval, make the target active and invalidate sessions whose selected network changed. Cancel their pending signature prompts and uncommitted network requests. Work already submitted stays on its original network. The wallet MUST serialize conflicting switches and ensure an old request cannot be signed or submitted on the new network. Resolve with `null` only after the switch takes effect. A rejected switch preserves the selection and sessions.

A dApp whose session was invalidated reconnects through the selected network’s connector. Stale CIP-0030 handles reject with `APIError.AccountChange` (`-4`). Account access and signing remain subject to the connector’s usual permissions.

### Errors and privacy

Reject the Promise with `{ code: string, message: string }`. Use the following codes. A wallet MAY return `Refused` to avoid disclosing saved networks to an unauthorised caller.

| Code | Reason |
| --- | --- |
| `InvalidRequest` | Malformed input |
| `UnsupportedNetwork` | Unsupported protocol or connector |
| `UnknownNetwork` | Switch target is not configured |
| `VerificationFailed` | Endpoint identity check failed |
| `Refused` | User or wallet declined |
| `InternalError` | Unexpected wallet failure |

Wallets MUST derive the requesting origin from a secure browser context. Wallet-initiated identity and metadata requests to suggested URLs MUST omit account data and ambient credentials and prevent access to loopback, private and link-local services, including through redirects or DNS resolution. Icons MUST be rendered as inert images.

### Example

These prototype calls use illustrative IDs and hosts. Each network publishes its own values.

```js
const networks = cardanoProvider.experimental.networks.v1
await networks.addNetwork({
  chainId: "0x1234",
  rpcUrls: ["https://rpc.midgard.example/rpc"]
})
await networks.switchNetwork({ chainId: "0x1234" })
```

## Rationale: How does this CIP achieve its goals?

EIP-3085 separates saving a network from selecting it under EIP-3326. The same split lets a Cardano wallet add a rollup while another dApp continues using L1. A deployment ID survives changes of node host. The add request uses the EIP-3085 field names and types, so dApps can reuse their network configuration. The wallet chooses the integration it can use for that chain. Transaction encoding and replay protection remain properties of each protocol. [EIP-3085](https://eips.ethereum.org/EIPS/eip-3085) · [EIP-3326](https://eips.ethereum.org/EIPS/eip-3326)

Putting network selection before `enable()` lets a user configure a target without granting account access on the currently selected network. Existing dApps can continue to use CIP-0030 unchanged. A wallet can implement this interface with its existing global or per-site selector. [Earlier CIP-0030 network selection discussion](https://github.com/cardano-foundation/CIPs/pull/209)

## Path to Active

### Acceptance Criteria

- [ ] Two independent wallets and one dApp add and switch to the same Midgard test deployment.
- [ ] The same dApp adds a second supported Cardano L2 or sidechain using the same two methods.
- [ ] Published conformance results cover the cases below, including both wallet selection models.

### Implementation Plan

Publish fixture configurations and node responses, prototype the two calls and run these cases against the wallets. Record versions and results in the proposal discussion.

| Case | Expected result |
| --- | --- |
| Add a new Midgard chain with only its ID and a working RPC URL | The wallet checks the ID at that URL and saves the chain on approval. |
| A native query reports a different ID, but the fallback would match | Add rejects without consulting the fallback. |
| A second RPC URL reports a different chain ID | Add rejects. No partial entry is saved. |
| Repeat an add with a different RPC URL or currency symbol | The saved configuration is preserved. |
| Omit `rpcUrls` for an unknown chain and the wallet has no endpoint for it | The wallet rejects with `InvalidRequest`. |
| Globally switch A to B while two sites have open A sessions | Both sessions are invalidated. Pending A signatures cannot complete on B. |
| Switch A to B for one origin only | That origin’s old session becomes stale. The other origin continues using A. |
| Decline a switch, or approve one to the already active ID | The current sessions remain usable. |

## Copyright

This CIP is licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/legalcode).
