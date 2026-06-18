# Proxy for Crypto

The providers (Fireblocks, Tatum, etc.) are SDK-based, not plain HTTP services. A proxy operates at the TCP/HTTP layer — it can't intercept or reroute an SDK call. You'd have to first refactor all chains to drop the SDKs and speak raw HTTP, then put a proxy in front. That's a large migration cost for a layer the application already owns.

More critically, the retry/failover logic for crypto is semantically-aware:

* safeToRetry: 'no' on a withdrawal must never be retried — double-sends are catastrophic
* reprocessDeposit is safe to retry because it's chain-observable
* The hedged reads need two in-flight requests coordinated at the application level, taking the first success — a proxy can't do that

A proxy has no way to know any of this. It would treat all failures as equivalent.

---

Where a proxy actually does help

A reverse proxy makes sense in front of raw RPC nodes — if you add Alchemy/Infura as a second Arbitrum provider (or eventually Solana, Ethereum), putting Nginx/Envoy in front of those HTTP endpoints gives you connection pooling, TLS termination, and basic health checks for free. That's a valid infrastructure complement.

---

What you already have is the right model

The CryptoReadProvider interface and FailoverProvider in failoverProvider.ts are already a smarter application-level proxy. The hard work is done. The gaps are:

1. Only one provider in Arbitrum's pool — the failover is dormant until a second adapter is added
2. 11 other chains have no resilience layer — they'd benefit from the same pattern

The better investment is extending this pattern to Ethereum and Solana (highest volume) and wiring in a second provider, rather than introducing a proxy layer that can't reason about crypto-specific error semantics.

Arbitrum — resilient/ already built, proxy would be redundant

Code: index.ts — getFireblocksService() via FireblocksReadAdapter

The entire call path goes through the Fireblocks SDK, not raw HTTP. There is no URL to put a proxy in front of. The FailoverProvider already handles circuit breaking, hedged reads, retries, and per-call timeouts in process. A proxy would add a network hop with no benefit and couldn't interact with the Fireblocks SDK auth layer. The real gap is that there's only one provider in the pool — the fix is a second adapter, not a proxy.

---
Solana — SDK-only, proxy is structurally impossible

Code: wallets.ts — import { getFireblocksService } from 'src/vendors/fireblocks'

Every operation — wallet creation, balance fetch, address lookup — is a call into getFireblocksService(). The Fireblocks SDK manages its own TLS, API key signing, and connection lifecycle. There is literally no HTTP endpoint to intercept. A proxy cannot see inside an SDK call.

---
Base — identical to Solana, 100% Fireblocks SDK

Code: wallets.ts — same getFireblocksService() pattern

Base is a copy of the same structure. All balance reads, wallet creation, fee estimation go through Fireblocks. Same conclusion as Solana — proxy has no surface to attach to.

Sui — same, full Fireblocks SDK

Code: sui/service/wallets.ts — getFireblocksService() for all ops

Sui is the newest chain and was built on the same Fireblocks pattern as Solana/Base. No raw HTTP calls. Proxy not applicable.

---
BinanceSmartChain — mixed, but the critical path blocks a proxy

Code: binanceSmartChain/service/ — Web3.js HttpProvider for reads + getFireblocksService() for wallet creation

The read path (blocks, balance checks) uses Web3.js HttpProvider(config.bsc.httpProvider). That URL could technically sit behind a proxy. But wallet creation goes through Fireblocks SDK. A proxy would only cover half the surface, and Web3.js doesn't expose AbortSignal — it manages HTTP connections internally, so a proxy-level timeout gives you no feedback you can act on in code.

---

Polygon — same split as BSC, same problem

Code: polygon/service/ — Web3.js HttpProvider for RPC + application logic on top

Same story as BinanceSmartChain. The httpProvider URL is proxiable at the network level, but Polygon also tracks block heights in Redis with custom logic and derives wallets in-process. A proxy in front of the RPC node would only address network-level connectivity — it wouldn't know about the application-level block state or catch the cases that actually matter for payments.

---

Ethereum — raw HTTP, but session stickiness kills the proxy idea

Code: api.ts — direct fetch(url, { signal: AbortSignal.timeout(30000) })

This is the best candidate on the surface — it's raw JSON-RPC over HTTP with a 30-second AbortSignal. A proxy could sit in front of config.ethereum.httpProvider. The hard blocker is sendTransaction.ts: it calls fetchStickySession() before every send. The sticky session ensures nonce continuity — the same Ethereum node must process a sequence of transactions or you get nonce gaps and dropped transactions. A proxy that routes to a different upstream node breaks this invariant silently. The proxy doesn't know about nonces; the application does.

---

Tron — raw HTTP but no timeout at all, proxy would mask the real problem

Code: api.ts — fetch(\${baseUrl}/jsonrpc\`, { method: 'POST', ... })` with no AbortSignal, no timeout

This is a raw HTTP call to config.tron.httpProvider. A proxy technically applies here. But notice there's no AbortSignal.timeout(...) — if the Tron node hangs, the fetch hangs forever. A proxy adds a connection-level timeout, but the application has no mechanism to handle a late response gracefully. The real fix is adding AbortSignal.timeout in the application code, which pairs naturally with the FailoverProvider pattern, not a proxy that just drops the connection and leaves the caller hanging.

Also, TronWeb SDK is used for transaction signing and submission — a proxy can't cover that half.

---

Bitcoin — Tatum SDK, proxy physically cannot intercept

Code: fee.ts — import { useTatumApi } from 'src/vendors/tatum'

Fee estimation, balance reconciliation, transaction building — all go through useTatumApi('Bitcoin'). Same SDK-interception problem as Fireblocks. The Tatum SDK manages its own auth and HTTP. There is no URL to intercept.

---

Litecoin — 100% Tatum SDK

Code: litecoin/hooks/balanceQueue.ts:6 — import { useTatumApi } from 'src/vendors/tatum'

Every operation — balance checks, fee estimation, subscriptions — uses useTatumApi('Litecoin'). Same conclusion as Bitcoin. A proxy adds nothing here.

---

Dogecoin — 100% Tatum SDK, identical to Litecoin

Code: dogecoin/hooks/balanceQueue.ts:7 — import { useTatumApi } from 'src/vendors/tatum'

Carbon copy of Litecoin's structure. All paths go through useTatumApi('Dogecoin'). No raw HTTP surface to proxy.

---

Ripple/XRP — WebSocket, not HTTP, proxy is wrong tool entirely

Code: api.ts — new Client(config.ripple.wsProvider) from the xrpl SDK, wss:// protocol

XRP uses a persistent WebSocket connection via withXrplClient(). Every operation — deposits, withdrawals, balance checks — opens a WebSocket, does its work, then disconnects. Standard reverse proxies (Nginx, Envoy) can proxy WebSocket, but the xrpl Client object owns the connection lifecycle: it connects, authenticates, and disconnects in a single logical transaction. A proxy adds a stateful relay in the middle of a stateful protocol with no benefit. If the node fails mid-session, the withXrplClient() wrapper needs to know to reconnect to a different node — again, application-level awareness that a proxy can't provide.


---

![img.png](img.png)

The consistent pattern: 7 of 12 chains are physically impossible to proxy because the provider is an SDK with no HTTP URL to intercept. The remaining 5 have HTTP surfaces but application-level constraints (nonce stickiness, no timeouts, split SDK/HTTP paths) that mean a proxy alone solves nothing without also changing the application code — at which point you're better off applying the same FailoverProvider pattern that Arbitrum already has.