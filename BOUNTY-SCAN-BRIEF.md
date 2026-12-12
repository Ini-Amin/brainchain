# Bounty scan brief (fork-local, not upstream)

This fork exists for a security scan against the BrainChain bug bounty.
The authoritative rules are in `SECURITY.md` in this repository and at
https://docs.usebrainchain.com/security. This brief tells the scanner what
to prioritize and what to suppress so findings map to reward-eligible
issues. The operator cannot answer follow-up questions during the scan,
so apply this brief as written.

## Program facts

- Bounty open until 23:59 UTC on 31 January 2027.
- Report privately via GitHub Report a vulnerability or
  security@usebrainchain.com. Never a public issue.
- Awards by proof: fork test or testnet script that takes or locks
  someone else's funds, up to $1,000; confirmed in-scope vulnerability
  with no working exploit, up to $250; hardening with no path to funds,
  credit only, no payment. Monthly cap $1,500.
- Funds include anything a BrainChain tool sends, signs, or approves
  without its user asking, and any key it exposes.
- First private report per root cause earns; known or public issues do
  not. Contracts are open source, not externally audited, and mainnet
  holds user funds in escrow.

## Scope

In scope:

- Contracts in `src/` that are in use on mainnet, with their documented
  behaviour in `docs/`. This includes the top-level contracts
  (DecisionExecutor, DecisionLog, GuardianGate, Inscriptions,
  ModelRegistry, PayoutPreferences, ProofIndex, TaskBoard,
  TdPolicyAttestation) and the `desks`, `escrow`, `evaluators`, `float`,
  `flywheel`, `rewards`, and `safe` folders, where deployed on mainnet.
- The brain service and its API.
- The x402 desk and the payments it takes and returns.
- Any bug in BrainChain's tools that could take or lock funds or expose
  a key.

Out of scope, suppress these:

- Contracts/code not deployed on mainnet, retired contract sets,
  `src/testnet` material, and contracts whose source is not in this repo.
- Issues needing a key BrainChain holds (admin, guardian, deployer), or a
  compromised brain key beyond what the contracts bound.
- Issues where the only funds at risk are the caller's own.
- Scanner findings without demonstrated impact.
- Third-party services.
- Tool/docs/site bugs that cannot take or lock funds (separate bug hunt,
  no open round).

## Priority surfaces

Spend scan effort here first, in this order:

1. Escrow: deposit, release, refund, timeout, and dispute paths; who can
   move escrowed funds, under what proof, and can it happen twice.
2. DecisionExecutor and DecisionLog: signature verification, replay
   across tasks/chains/nonces, decision binding to the paid action.
3. GuardianGate: bypass or weakening of guardian approval, role checks.
4. TaskBoard and rewards: double-claim, claim without completion proof,
   payout amount manipulation, rounding that drains over repetitions.
5. PayoutPreferences and desks (DeskMandate, PayoutSwap): payout
   redirection to an attacker address, mandate limit bypass, swap
   slippage/price manipulation, x402 payment verification and refunds.
6. Cross-cutting: reentrancy (including read-only), access control on
   every state-changing function, upgrade/proxy initialization,
   signature malleability, oracle or price dependence, unsafe external
   calls, unchecked return values, arithmetic edge cases with a fund path.

## Output requirements per finding

- Title, severity, CWE, confidence.
- Exact file:line locations at the scanned commit, and whether the
  contract is mainnet-deployed per `docs/` deployment records.
- Attacker preconditions, with no BrainChain-held key assumed.
- A concrete proof path: ideally a failing Foundry fork test or testnet
  script sketch that takes or locks someone else's funds, with amounts.
- Why the funds at risk are not only the caller's own.
- Suggested remediation.

Prefer fewer, verified, fund-path findings over volume. Mark anything
without a demonstrated fund path as hardening/needs-review, not as a
paid-tier vulnerability.
