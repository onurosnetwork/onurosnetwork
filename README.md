# Onuros Network

> **Project status: experimental research and development. Not production-ready. Do not use for real funds.**

Onuros is an experimental proof-of-work and shielded-transaction blockchain project. The repositories contain protocol, circuit, wallet, miner, explorer, and mobile prototypes. The current code does **not** establish a production-secure blockchain or a production-ready wallet.

## Current verified limitations

- No complete production transaction-validity proof is available.
- The current Plonky3 AIR work covers partial balance/range constraints; it does not prove all Merkle membership, ownership, nullifier, output-opening, hash, state-transition, and authorization relations.
- Recursive checkpoint proving and verification are disabled. Checkpoint metadata is not accepted as a cryptographic proof.
- The production block verifier is not implemented. Raw block commits, normal block production, inbound P2P block acceptance, mining submission, and transaction submission are disabled or fail closed in the security review branches.
- The explorer is informational only. It does not independently verify consensus finality; its stale WASM verifier binary and browser miner are disabled.
- Desktop and browser wallet operations are disabled because the legacy interfaces used placeholder/simulated wallet behavior. Mobile biometric unlock has been disabled pending authenticator-bound secure storage.
- The standalone miner is experimental. GPU mining is not implemented, and the former faucet-based stress harness did not measure signed transaction throughput.
- MAYO-3 is an experimental candidate implementation, not a finalized NIST standard. No independent cryptographic audit or production certification is claimed.
- No current public devnet height, endpoint, block cadence, token supply, emission schedule, mining reward, TPS, privacy leakage, or finality claim is certified by this repository.

## Repository map

| Repository | Scope | Current status |
|---|---|---|
| [onuros](https://github.com/onurosnetwork/onuros) | Main Rust workspace, daemon, protocol, circuits, storage, explorer assets | Security containment/rework branch under review |
| [onuros-core](https://github.com/onurosnetwork/onuros-core) | Core protocol and consensus hardening | Draft hardening PR; not a production node |
| [onuros-mayo](https://github.com/onurosnetwork/onuros-mayo) | Experimental MAYO wrapper and arithmetic work | Candidate implementation; requires independent review |
| [onuros-wallet](https://github.com/onurosnetwork/onuros-wallet) | Rust vault/account prototype and desktop GUI | Only key/vault subset is built; legacy GUI disabled |
| [onuros-miner](https://github.com/onurosnetwork/onuros-miner) | CPU PoW client and stress harness | Input validation rework under review; GPU unsupported |
| [onuros-explorer](https://github.com/onurosnetwork/onuros-explorer) | Explorer, browser wallet, WASM assets | Informational UI; wallet, mining, and proof verification disabled |
| [onuros-mobile](https://github.com/onurosnetwork/onuros-mobile) | Mobile wallet prototype | Vault hardening under review; not approved for real funds |
| [onurosnetwork](https://github.com/onurosnetwork/onurosnetwork) | Project overview | Status documentation |

## Security review branches

These are review branches, not releases. They have not been merged or deployed:

- [Main workspace security rework](https://github.com/onurosnetwork/onuros/pull/2)
- [Core critical hardening](https://github.com/onurosnetwork/onuros-core/pull/1)
- [MAYO implementation review](https://github.com/onurosnetwork/onuros-mayo/pull/1)
- [Miner input validation](https://github.com/onurosnetwork/onuros-miner/pull/1)
- [Explorer proof-verification containment](https://github.com/onurosnetwork/onuros-explorer/pull/1)
- [Mobile vault hardening](https://github.com/onurosnetwork/onuros-mobile/pull/1)

## Safe-use statement

Do not install a node with a privileged shell pipeline, send funds, mine for rewards, or treat explorer output as verified finality based on the current repositories. Wait for a complete implementation, passing reproducible CI, independent cryptographic review, adversarial multi-node testing, signed release artifacts, and an explicitly announced production release.

## License

See each repository's license file. Most components are dual-licensed under MIT or Apache-2.0.
