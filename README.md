# AetherBase wallet kit

The library inside [AetherBase](https://aetherbase.xyz) that creates keys and signs transactions. It covers:

- **Key derivation:** recovery words → STARK-curve ECDSA key + Falcon-512 key.
- **Hybrid signing:** every transaction carries an ECDSA-STARK signature *and* a Falcon-512 signature.
- **Account upgrades:** the calls that move an existing Starknet account to the hybrid contract.
- **Classic accounts:** signing with the STARK key alone for wallet classes this kit has not upgraded yet.
- **Solana:** the same Falcon-512 key, adapted for Solana's ed25519 verifier and wire format.

The on-chain side lives in the separate AetherBase contracts repository.

> **Experimental and unaudited.** No security review has taken place. Keep amounts small.

## Layout

| Path | Contents |
| --- | --- |
| [`packages/kit/`](packages/kit/) | Core library. `keys.ts` (derivation), `falcon.ts` + `falcon_ref.ts` (signing), `account.ts` (upgrade and migration calls, account inspection), `classic.ts` (signing for not-yet-upgraded wallet classes), `solana.ts` (Solana ed25519 adapter for the same Falcon-512 key), `release.ts` (pinned class hashes per network). |
| [`packages/kit/wasm/`](packages/kit/wasm/) | Builds the PQClean Falcon-512 reference to WebAssembly. The result is committed as `src/falcon_wasm.ts`, with its SHA-256. |
| [`tools/independent-deriver/`](tools/independent-deriver/) | A second implementation of key derivation in Python and C. It shares no code with the TypeScript kit and is used to cross-check it. |
| [`upstream/`](upstream/) | The few files from [0xjuno/starknet-pq-account](https://github.com/0xjuno/starknet-pq-account) (MIT) that the tests compare against: the original JavaScript signer, its README and the Sepolia release. |

## How keys are made

One BIP39 phrase (24 words) gives both keys for every account. Key profile `starknet-pq-backup-v0.1`:

- **ECDSA (STARK curve):** BIP32 from the BIP39 seed, path `m/44'/9004'/0'/0/i`, then Starknet `grindKey`.
- **Falcon-512:** `HKDF-SHA512(ikm = seed, salt = "starknet-pq-backup-v0.1", info = "falcon-512/noble/account/{i}", 48 bytes)`. The 48 bytes seed the Falcon-512 reference key generation.

Falcon keys and signatures come from the **PQClean reference implementation compiled to WebAssembly**. Every signature is checked with an independent verifier (`@noble/post-quantum`) before it leaves the wallet, so a faulty signature, which can leak key bits, is never sent.

The derivation is frozen. Changing the key generation, the PQClean commit or `@noble/post-quantum` changes users' keys. The test vectors in `packages/kit/test/fixtures/` and the independent deriver exist to catch that.

## Upgrading an account another wallet controls

Ready (Argent X) and Braavos accounts are upgraded without ever seeing that wallet's recovery words:

1. AetherBase derives new keys from its own words.
2. The other wallet signs **one** transaction that installs the hybrid contract and registers the new keys, with a proof that AetherBase holds them.
3. From then on, only the AetherBase keys can sign; the old key is rejected on-chain.

The calls are built by `migrationCalls(info, keys, { handover: true, ... })` in `packages/kit/src/account.ts`.

## Build and test

Requires Node.js 20 or later.

```sh
npm ci
npm run typecheck
npm test
```

Some tests skip unless their environment is present:

- `packages/kit/test/devnet.e2e.test.ts` needs a local `starknet-devnet` forked from Sepolia.
- `packages/kit/test/sepolia.live.test.ts` needs network access to Sepolia.
- The class-hash check in `kit.test.ts` needs the contracts built next to this repository.

Independent cross-check (fetches PQClean at the pinned commit and needs a C compiler and Python 3):

```sh
npm run test:independent
```

Rebuild the Falcon WebAssembly module (needs clang with the wasm32 target and `wasm-ld`):

```sh
npm run build:falcon-wasm
```

## Security

- No audit has taken place. Please report vulnerabilities privately to the maintainers, not in a public issue.
- The wallet app and browser extension that use this kit are not open source.
- Source comments refer to a design spec and threat model (for example "spec s6" or "threat model K6"). Those documents are not published here yet.
- The package name (`@pq-vault/kit`) and some strings still use the project's earlier working name, PQ Vault.

## Credits and license

MIT; see [LICENSE](LICENSE). Built on:

- [starknet-pq-account](https://github.com/0xjuno/starknet-pq-account) by 0xjuno (MIT). The kit is a TypeScript port of its signer (`upstream/LICENSE`, `upstream/NOTICE.md`).
- [PQClean](https://github.com/PQClean/PQClean) Falcon-512 reference implementation.
- [@noble/post-quantum](https://github.com/paulmillr/noble-post-quantum), [@noble/hashes](https://github.com/paulmillr/noble-hashes) and [@scure](https://github.com/paulmillr/scure-base) libraries by Paul Miller (MIT).
- [starknet.js](https://github.com/starknet-io/starknet.js) (MIT).
