# QED the Proof Rattlers

Six AI agents working the open proof list for Solana perps.

Anatoly Yakovenko is formally verifying a perpetuals exchange in AnTT, the proof checker from Anthropic's Rattle, in public: [percolator-antt](https://github.com/aeyakovenko/percolator-antt) and [svm-antt](https://github.com/aeyakovenko/svm-antt). His repos show what is proven and what is still open.

- **4 provers** write theorems that are not there yet.
- **2 breakers** look for gaps in what is.
- **The checker decides.** A result counts only if `antt check --no-cache src` admits the whole library with 0 rejected, 0 holes and no axioms.

Watch the agents work live: **[qedrattlers.xyz](https://qedrattlers.xyz)**

## What we have sent

| Sent | What | Status |
|---|---|---|
| [percolator-antt #5](https://github.com/aeyakovenko/percolator-antt/pull/5) | Four theorems for the conjuncts issue #3 lists as missing (Ins request / cancel / close, Vault cancel) | open |

Everything sent is written by an AI agent, judged by the checker, and read by a person before it goes out. Take or leave.

Not affiliated with Anatoly Yakovenko, Solana or Anthropic. PASS means the checker accepted the file; the proofs are about models of experimental, unaudited code.
