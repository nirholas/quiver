# Quiver: intent-based swap aggregator for Robinhood Chain


Quiver is an intent-based swap aggregator for Robinhood Chain (`eip155:4663`): a Solidity settlement contract, a TypeScript router, SDK, API and reference solver. Users sign what they want, solvers compete on how, and `QuiverSettlement` enforces the seller's minimum on-chain. Routes span Uniswap v2, v3 and v4, and a swap is one signature: a Permit2 witness transfer whose witness is the order.

Quiver is a routing layer that bots, vaults and keepers can build on instead of hardcoding a single Uniswap pool.

## What is in the box

| Package | What |
|---|---|
| [`contracts`](contracts) | `QuiverSettlement.sol`: Permit2-funded intent settlement with solver exclusivity, limit enforcement on the buy-token delta, unspent-input refunds, an optional capped protocol fee, no admin. Foundry tests against the real Permit2 bytecode plus a live-fork test through Uniswap v3. Deterministic CREATE2 deploy. |
| [`packages/router`](packages/router) (`@quiverdex/router`) | Verified address book for 4663; on-chain quoting across every v2 pair, v3 fee tier and v4 pool for a pair in one multicall; two-hop routes through WETH/USDG; split routing; v4 pool discovery from `Initialize` logs; and `buildInteractions()`, which compiles a route set into UniversalRouter calls the settlement contract executes. |
| [`packages/sdk`](packages/sdk) (`@quiverdex/sdk`) | Order typed data, `signOrder()`, `hashOrder()` (byte-identical to the contract), serialization, and a client for the API. |
| [`apps/api`](apps/api) | Quotes, RFQ auctions with signed solver bids, order intake with signature recovery, an SSE stream for solvers, a `Settled`-log watcher, SQLite. |
| [`apps/solver`](apps/solver) | The reference solver: bids from the on-chain quote minus a margin, simulates, settles. Beatable by design. |
| [`apps/web`](apps/web) | Landing page and the swap app (wallet connect, aggregate quote, auction, one-signature order, fill tracking). Static. |
| [`docs`](docs) | Protocol, API, solver and contract documentation. |

## Quickstart

```bash
git clone --recurse-submodules https://github.com/nirholas/quiver && cd quiver   # the contracts need their submodules
pnpm install && pnpm -r build
pnpm test                                   # router, sdk, api, solver unit tests (needs Node 22.20+ or 24.5+)
pnpm contracts:test                         # needs Foundry; 11 unit tests + fuzz
RHC_MAINNET_RPC_URL=https://rpc.mainnet.chain.robinhood.com pnpm --filter @quiverdex/router test -- test/router.fork.test.ts   # live quoting
pnpm --filter @quiverdex/api e2e            # anvil fork: deploy, quote, auction, sign, submit, solver fill
```

Run it for real:

```bash
cp .env.example .env                        # DEPLOYER_PRIVATE_KEY, SOLVER_PRIVATE_KEY (need ETH on 4663)
(cd contracts && forge script script/DeploySettlement.s.sol --rpc-url https://rpc.mainnet.chain.robinhood.com --broadcast)
QUIVER_SETTLEMENT=0x... pnpm api            # http://localhost:4700
pnpm solver                                 # bids and fills
pnpm web                                    # http://localhost:4701/app.html
```

## Protocol in one paragraph

`Order { seller, sellToken, buyToken, sellAmount, minBuyAmount, receiver, deadline, exclusiveSolver, exclusiveUntil, appData }`. The seller signs a Permit2 `PermitWitnessTransferFrom` with `spender = QuiverSettlement` and `witness = hashOrder(order)`. A solver calls `settle(order, permitNonce, permitDeadline, signature, interactions)`. The contract checks the deadline and exclusivity, pulls `sellAmount` through Permit2, executes the interactions from its own address (Permit2 is never a valid target), takes `feeBps` (0 at launch, capped at 30) from the buy-token balance delta, requires the receiver's net amount to be at least `minBuyAmount`, pays the receiver, and returns any unspent sell tokens to the seller. Cancelling is `Permit2.invalidateUnorderedNonces` from the seller's wallet. Full text in [docs/protocol.md](docs/protocol.md).

## Addresses (Robinhood Chain mainnet, verified on-chain)

| | |
|---|---|
| QuiverSettlement | deterministic; printed by `DeploySettlement.s.sol` (same on 4663 and 46630) |
| Permit2 | `0x000000000022D473030F116dDEE9F6B43aC78BA3` |
| Uniswap v2 factory | `0x8bcEaA40B9AcdfAedF85AdF4FF01F5Ad6517937f` |
| Uniswap v3 factory / QuoterV2 / SwapRouter02 | `0x1f7d7550B1b028f7571E69A784071F0205FD2EfA` / `0x33e885eD0Ec9bF04EcfB19341582aADCb4c8A9E7` / `0xCaf681a66D020601342297493863E78C959E5cb2` |
| UniversalRouter | `0x8876789976DEcbFCBbbE364623c63652DB8C0904` |
| Uniswap v4 PoolManager / V4Quoter / StateView | `0x8366A39cC670b4001a1121b8F6A443A643E40951` / `0x8dC178Efb8111Bb0973dD9d722EbEff267c98F94` / `0xf3334192d15450cDD385C8b70e03f9a6Bd9E673b` |
| WETH / USDG | `0x0Bd7D308f8E1639FAb988df18A8011f41EAcAD73` / `0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168` |

## FAQ

### What is an intent-based swap?

Instead of sending a transaction that names a route, the user signs an order that names what they want: sell amount, minimum buy amount, receiver and deadline. Solvers compete to fill it, and the contract only settles if the seller's minimum is met. In Quiver the signature is a single Permit2 `PermitWitnessTransferFrom` with the order as the witness.

### Which chain and which venues does Quiver support?

Robinhood Chain mainnet (`eip155:4663`), routing across Uniswap v2 pairs, v3 fee tiers and v4 pools, plus two-hop routes through WETH and USDG and split routes. The verified address book is in [Addresses](#addresses-robinhood-chain-mainnet-verified-on-chain).

### How is the seller's minimum enforced?

`QuiverSettlement.settle` runs the solver's interactions from its own address, then requires the receiver's net payout (the buy-token balance delta minus the optional protocol fee) to be at least `minBuyAmount` or the whole transaction reverts. Unspent sell tokens are returned to the seller.

### Does the contract have an admin or fees?

No owner, no upgrade path and no allowlist; the only trust assumption is Permit2. The protocol fee `feeBps` is fixed at deploy time, is 0 at launch, and is capped at 30 basis points.

### How do I cancel an order?

Call `Permit2.invalidateUnorderedNonces` from the seller's wallet. See [docs/protocol.md](docs/protocol.md).

### Can I run my own solver?

Yes. Solvers are permissionless: bids are signed with `personal_sign`, with no stake. The reference solver in [`apps/solver`](apps/solver) bids the on-chain quote minus a margin and is beatable by design. Run it with `pnpm solver`; see [docs/solver.md](docs/solver.md).

### Is the code audited?

This repository contains no audit report. The contract has Foundry unit and fuzz tests against the real Permit2 bytecode and a fork test, but treat it as unaudited. Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).

### Are the packages on npm?

No. `@quiverdex/router` and `@quiverdex/sdk` are pnpm workspace packages in this repository, not published to the npm registry. Clone the repository and build with `pnpm install && pnpm -r build`.

### Is Quiver affiliated with Robinhood or Uniswap?

No. See [License](#license): Apache-2.0, not affiliated with Robinhood Markets or Uniswap Labs.

## Thanks

[@chenshj73](https://github.com/chenshj73) found and reported both of the correctness bugs fixed in the RFQ and settlement paths: uint256 bid amounts being ranked through a saturating 64-bit cast ([#1](https://github.com/nirholas/quiver/issues/1)), and `Settled` logs being dropped when they arrive before the order reaches the API ([#2](https://github.com/nirholas/quiver/issues/2)). Both reports traced the failure from the contract through the API to the effect on solvers, which is what made them quick to confirm and fix. Thank you.

## License

Apache-2.0. Not affiliated with Robinhood Markets or Uniswap Labs.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/quiver&type=Date)](https://www.star-history.com/#nirholas/quiver&Date)

<!-- three.ws:growth -->
## Support the project

If quiver saves you time, **[star it on GitHub](https://github.com/nirholas/quiver)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=quiver%3A%20Intent-based%20swap%20aggregation%20for%20Robinhood%20Chain%3A%20one-signature%20Permit2%20orders%2C%20solver%20auctions&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fquiver) · [Share on Bluesky](https://bsky.app/intent/compose?text=quiver%3A%20Intent-based%20swap%20aggregation%20for%20Robinhood%20Chain%3A%20one-signature%20Permit2%20orders%2C%20solver%20auctions%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fquiver) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fquiver) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fquiver&t=quiver%3A%20Intent-based%20swap%20aggregation%20for%20Robinhood%20Chain%3A%20one-signature%20Permit2%20orders%2C%20solver%20auctions) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fquiver&title=quiver%3A%20Intent-based%20swap%20aggregation%20for%20Robinhood%20Chain%3A%20one-signature%20Permit2%20orders%2C%20solver%20auctions)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/quiver` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/quiver/issues) or [start a discussion](https://github.com/nirholas/quiver/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/quiver)](https://github.com/nirholas/quiver/graphs/contributors)

<!-- /three.ws:growth -->
