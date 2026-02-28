
- Name: **Mayowa Temitope AKINYELE**
- Period: **Feb 4 – Mar 4, 2026** (Weeks 5–8)


## What I Set Out to Do

February started with one goal: get `ckb-pop` from a concept with contracts deployed to a protocol that actually works end-to-end, on testnet, with real wallets. By the end of the month I wanted a reference dApp, a working badge mint flow, and enough infrastructure around it to hand to someone else and have them use it. I did not plan to build a CLI. I also did not plan to rewrite a contract mid-month after discovering a fundamental correctness bug.


## What I Actually Built

### ckb-pop

The protocol became a real thing this month. The contracts were deployed to Pudge testnet and the first badge minted on-chain. The code hash on the explorer matched the one I had registered locally. That was the first moment ckb-pop existed outside my machine.

My goal was about making it robust. I built the `ckb-pop-cli` and added chain rehydration to the Rust (Axum) backend. On startup , it now scans the chain and rebuilds its local SQLite cache, so a database reset does not erase the protocol's history. I added badge confirmation polling, retry logic with exponential backoff, and a localStorage fallback. I also attempted to migrate the frontend to query the chain directly and drop the backend dependency entirely. That attempt failed on reliability grounds and I reverted it. The backend is not authoritative and can be replaced, but it is still necessary for a smooth user experience. That distinction matters.

At some point,I saw a UX gap I had not anticipated: events created with the CLI were invisible on the site because My Events filters by exact creator address, and the CLI wallet and browser wallet are often different. I fixed it both ways. The CLI now prints the creator address upfront with a tip to match the browser wallet, and the site now has an "Add CLI Event by ID" input so you can track any event regardless of who created it.

Not long aftre, my reviewer and mentor resumed and pointed out that the uniqueness check in `dob-badge` was illusory. It counted cells with matching args inside the current transaction, which means a second mint in a separate transaction would pass every check. I replaced it with Type ID mechanics from `ckb-std`. The contract now derives a globally unique ID from `blake2b(first_input_outpoint || output_index)` and enforces singleton cell creation. I also applied reviewer feedback to shrink the hash fields in args from 32 to 20 bytes each, dropping total args from 96 to 60 bytes and reducing minimum cell capacity accordingly. The contracts redeployed to testnet twice, once for the Type ID switch and once for the hash reduction.

### ckb-pop-cli

The CLI was not in the original plan but became necessary once I needed a way to test the full flow without the browser UX in the way, and to support a potential `pop-kiosk` integration in terminal environments. It ended up being a full tool: CLI argument parsing with `clap`, config at `~/.ckb-pop/config.toml`, contract address registry for testnet, HMAC-SHA256 QR code generation, SHA256 type-script args, window secrets, and an async RPC client wrapping both the CKB node and the indexer.

The most interesting piece was the browser signer, for who needs the method. Private keys live in browser wallets, not on disk, so the CLI spawns a localhost HTTP server, opens a signing page in the default browser, and collects the signed transaction via a POST back to localhost. The CCC SDK bundle is embedded in the binary at compile time with `include_str!()` not CDN dependency at runtime. Writing this made me understand the practical gap between a protocol and a usable tool.

The hardest bug to find was the camelCase/snake_case mismatch between Rust's JSON serialisation and CCC's JavaScript expectations. CCC accepted the transaction and returned a result. The signature did not verify. The fields were hashed in the wrong form. It took a while to find because there was no error — just a signature that passed client-side validation and failed on-chain.


## How My Understanding of CKB Changed

At the start of February I read the RGB++ light paper and it gave me a cleaner model. RGB++ exploits the structural symmetry between Bitcoin's UTXO model and CKB's cell model. Reading it while building the CLI made me see ckb-pop differently. The event is not an NFT collection. It is a seal. Attending and scanning the QR is how you spend it. The badge is what you get back. That is UTXO-native language and it describes the protocol accurately in a way that "soulbound NFT" does not.

The Type ID work sharpened this further. I now have a clear distinction between cell-level uniqueness (what Type ID enforces — each badge cell is a singleton) and protocol-level uniqueness (what ckb-pop actually needs — one badge per attendee per event across all time). Those are not the same thing and I had conflated them in the original contract. Type ID gets you the first. The second is still an open design question.

The transaction structure RFC answered a separate class of questions I kept running into mid-implementation (implicit fees, minimum cell capacity, why the node rejects transactions silently). These are not edge cases. They are fundamentals of how CKB's economic model works, and knowing them in advance would have saved meaningful debugging time.

## What Remains Open

- **Protocol-level badge uniqueness.** Type ID makes each badge cell a singleton but does not prevent two separate transactions from minting two distinct type_id cells for the same `(event_id, recipient)` pair. The chain would accept both. I do not have a clean on-chain solution for this and I need feedback on whether the right layer to solve it is the contract, the backend, or both.
- **`badgeExistsHint` is disabled.** With type_id at bytes 0–31, the indexer cannot prefix-scan by `(event_id, recipient)`. A backend query is the obvious replacement but I have not built it yet. Until then, duplicate mint prevention falls entirely on the attendance window check.
- **Browser signer edge cases.** The CLI opens a browser tab and waits for a POST to localhost. If the tab is closed, the port is already bound, or the browser is slow, the CLI hangs or throws a confusing error. A proper timeout with a clean failure message is needed before this is safe for someone new to the tool.
- **DOB0 compliance.** Badge cells currently store a raw content hash in their data. The DOB0 render protocol defines how clients should interpret that hash and render a visual representation. What I have now is not DOB0-compliant. A wallet that understands the standard would not know how to render it.
- **Fee calculation.** I settled on 2000 shannons/KW after 1000 was rejected by the mempool. I don't have a principled formula for a given transaction size. The SDK does not abstract this.

## Next
- Expand the scope of ckb-pop while keeping the mvp minimal
- Explode `ckb-pop` to a universal, extensible pop module that can be added to different platforms by adding adapters that could be easily implemented by other platforms.
- Check out CKBoost and see how best CKB-PoP can be implemented therein while expanding to DID (Proof of Personhood).

## Proof of Participation

- Reference dApp: [ckb-pop.xyz](https://ckb-pop.xyz/#/)
- ckb-pop source: [github.com/RobaireTH/ckb-PoP](https://github.com/RobaireTH/ckb-PoP.git)
- ckb-pop-cli source: [github.com/RobaireTH/ckb-pop-cli](https://github.com/RobaireTH/ckb-pop-cli)
- Commit history: [ckb-pop](https://github.com/robaireth/ckb-pop/commits) · [ckb-pop-cli](https://github.com/RobaireTH/ckb-pop-cli/commits)
