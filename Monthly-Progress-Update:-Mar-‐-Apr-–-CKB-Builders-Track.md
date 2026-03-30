- Name: **Mayowa Temitope AKINYELE**
- Period: **Mar 5 – Apr 1, 2026** (Weeks 9–12)


## What I Set Out to Do

This month started as a transition month for me, I really learned a lot in speed. I was moving out of `ckb-pop` as my main focus and into something larger: building [NERVE](https://github.com/RobaireTH/NERVE), an agent marketplace protocol on CKB for the CKB Hackathon. The plan was to define the protocol shape early, get the main flows working on testnet, and avoid building a pile of disconnected demos that only looked coherent from a distance.

I also wanted to use the month to clarify a deeper question I had been circling around since `ckb-pop`: what kind of objects am I really building on CKB? Presence badges, capability proofs, job results, reputation updates, and identities all look different on the surface, but they all come back to one thing: provenance. So beyond hackathon speed, I wanted a clearer mental model for why these things belong on CKB in the first place.


## What I Actually Built

### NERVE (Nervos Enforced Reputation & Value Exchange)

This month was largely the month NERVE became real.

The first week was architecture week. I sketched and scaffolded the NERVE monorepo with a Rust core service, TypeScript MCP bridge, contracts workspace, scripts, and an OpenClaw workspace for agent runtime context. I added the initial contract set: `agent_identity`, `job_cell`, `reputation`, and `capability_nft`. The important part here was not code volume. It was making sure identity, jobs, reputation, and capability claims were not just backend ideas but explicit protocol objects with state transitions.

Then came the hackathon week. NERVE stopped feeling like a protocol sketch and started behaving like a system. I added the early `nerve-core` structure for transaction building, signing, and broadcasting. I expanded the `nerve-mcp` layer so agents and external clients could discover state and interact with the marketplace. I also added deployment flow and environment handling for testnet contracts, and built out the CLI and demo scripts enough to run serious testnet paths.

The protocol surface grew quickly after that. I added capability NFT minting with signed attestations, the dispute-windowed reputation flow (`create -> propose -> finalize`), onboarding and discovery routes, sub-agent spawning, parent-child identity relationships, revenue share fields, and badge minting support around completed work. I also tightened TTL checks, destruction rules, and state transition rules in the contracts.

Payments took a large part of the month as well. I added Fiber support, direct payment flows, `pay-agent`, hold-invoice escrow, and later restored the mock AMM path because I needed a deterministic DeFi demo route I could actually trust under hackathon conditions. UTXOSwap was ecosystem-aligned, but the mock AMM path was the one I could make reliable enough to demonstrate without pretending a third-party route was ready when it was not.

By the end of the month, the main NERVE demo path was live-tested: identity creation, job creation, result submission, reward settlement, badge minting, reputation updates, sub-agent spawning, direct Fiber payments, hold-invoice escrow, and the mock AMM swap path.

### ckb-pop and the provenance direction

The last week brought me back to `ckb-pop`, but from a different angle.

I spent time on the Learning CKB lessons around Omnilock, Token DEX, NFT marketplaces, and mainnet deployment. I also went through the Spore docs, the DOB decoder standalone server, and some of the broader Nervos knowledge-base readings. What this changed for me was the way I think about provenance on CKB.

For `ckb-pop`, I started to see the badge flow less as "just mint a proof" and more as "define a verifiable object". The object has to be ownable, legible, renderable, and durable. That made `Spore`, `DOB`, and decoder infrastructure feel much more relevant to the future direction of `ckb-pop`. I did not implement that migration this month, but I now have a clearer sense of where it should go if I want presence proofs to become richer protocol objects.

For NERVE, the same thinking applied even more strongly. Agent identity, capability proofs, job outputs, and reputation are all provenance objects in different forms. That line of thought helped me connect the hackathon build to a longer-term protocol direction rather than seeing it as a temporary sprint artifact.


## How My Understanding of CKB Changed

This month sharpened several things for me.

The first is that CKB works best when I respect explicit state transitions. Reputation should not be another mutable backend score. Jobs should not be arbitrary flags in a database. Identity should not be an application assumption. The more I turned those things into protocol objects, the more coherent the system became.

The second is that a prompt-level or app-level rule is not protection. A contract refusing the invalid transition is protection. That distinction came up repeatedly this month in NERVE and echoed lessons I had already learned in `ckb-pop`.

The third is about sequencing. Fixed sleeps are not a synchronisation strategy on CKB testnet. If the next step depends on a live cell, I need to poll the chain or indexer until the state actually exists. This sounds obvious when written down, but it cost real debugging time before it became instinctive.

The fourth is around provenance itself. Spore, DOB, and the decoder server made me think about digital objects beyond storage. If the object matters, then the path from stored bytes to rendered meaning matters too. That is an important shift for how I think about proofs on CKB.

The last shift is operational. Mainnet deployment is not just "use the right RPC and deploy carefully". It is code hash continuity, deployment records, hardware wallet use, multisig governance, monitoring, and emergency response. That belongs to protocol trust, not just deployment hygiene.


## What Remains Open

- **Architectural coherence in NERVE.** Identity layout, job data layout, capability claims, and reputation structure all touch one another. Every time one changes, contracts and bridge logic risk drifting apart.
- **The happy-path bias.** NERVE currently proves the happy path much better than the adversarial one. Result comparison is still shallow, social trust still carries some weight, and abandoned jobs mostly degrade reputation. That is acceptable for now, but not sufficient long term.
- **Provenance object standardisation.** I can see why `Spore` and `DOB` make sense for provenance, but I still need to decide how much of that should be pulled into `ckb-pop` and whether NERVE should use the same object logic or a different one.
- **Mainnet governance choices.** `data1` immutability gives the cleanest trust story, but `type`-based upgradeability gives the safer early-stage engineering path. That tradeoff is now much more concrete to me.
- **Wallet and onboarding flexibility.** `Omnilock` made the path clearer, but neither `ckb-pop` nor NERVE has fully taken advantage of it yet.


## Next

- Continue hardening NERVE beyond the hackathon demo path, especially around adversarial flows and protocol coherence.
- Refine the provenance direction for `ckb-pop`, especially how `Spore`, `DOB`, and decoder infrastructure can improve proof legibility and durability.
- Revisit onboarding and wallet support with `Omnilock` in mind so both projects can serve users outside a narrow CKB-native flow.
- Push both systems closer to mainnet-quality thinking: code hash verification, deployment records, governance choices, and operational monitoring.


## Proof of Participation

- NERVE source: [github.com/RobaireTH/NERVE](https://github.com/RobaireTH/NERVE)
- NERVE docs: [nerve-docs.vercel.app](https://nerve-docs.vercel.app)
- ckb-pop source: [github.com/RobaireTH/ckb-PoP](https://github.com/RobaireTH/ckb-PoP)
- ckb-pop build: [ckb-pop.vercel.app](https://ckb-pop.vercel.app/#/)
- NERVE flow diagrams: [Excalidraw](https://excalidraw.com/#json=vXxT0PwGFgISrZIAW17nd,K-Lo5qEvbGGsin8YOHm2cw)
