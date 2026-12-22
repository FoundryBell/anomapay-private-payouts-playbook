# Private Payouts Playbook for Creators & Communities
### Paying people in ERC-20s without publishing their income — with AnomaPay

**Status:** v1 draft for the BNB Chain Privacy Hackathon, AnomaPay track (non-code submission).
**Honesty note:** written from AnomaPay's public docs (docs.anoma.net) and the live app at anomapay.app as of December 2026. No private transfers were executed for this draft; every flow below is written to be verified against the live app before the final submission, and the submission is labeled demo-only.

---

## 1. The problem nobody talks about at payout time

Every on-chain payout is a press release. When a creator, DAO, or community pays a contributor from a public wallet:

- **The amount is public.** Anyone can see exactly what each person earned — including competitors, future clients, and the next person negotiating with you.
- **The recipient's whole wallet becomes public.** One payout links a person to every past and future transaction that wallet makes. For creators, that is a stalking and harassment vector, not a theoretical one: a fan who finds the wallet can watch its balance move in real time.
- **The payer's treasury is public.** Your runway, your other payouts, your timing — all visible to anyone who cares to look, including people deciding whether to undercut you.
- **Timing leaks.** A payout landing the hour a collaboration is announced confirms relationships neither side may want confirmed yet.

The usual workarounds are bad: fresh wallets per payout (operational mess, still linkable by amount and timing), centralized exchanges as mixers (custody, KYC, account freezes), or simply not paying on-chain (defeats the purpose).

The actual fix is a shielded pool: deposit once, pay privately inside it, recipients withdraw when and where they choose. That is what AnomaPay does.

## 2. What AnomaPay is, in one page

AnomaPay is a live shielded-transfer network for ERC-20 tokens, built on Anoma's architecture:

- **Shielded pool.** Tokens deposited into the pool are held collectively. The pool's *total* balance is public; who owns what inside it, and who pays whom, is not.
- **Private transfers.** Inside the pool, transfers between users reveal neither sender, recipient, nor amount to outside observers.
- **Gas abstraction.** Users do not need the chain's native gas token to transact inside the network — a deliberate onboarding choice that removes the classic "I can't move my money because I have no gas" dead end.
- **Live networks (per docs, Dec 2026):** Ethereum, BNB Chain, Arbitrum, Monad, Stable.
- **Honest risk note:** AnomaPay's proving stack had a real vulnerability (in the RISC Zero proving layer) that was patched, with service restored. We include this deliberately: a payout tool that hides its own incident history is not one a community should trust. The patch and the disclosure are the trust signal; the playbook's operational advice (start small, verify, scale) assumes incidents can happen again, as they can anywhere.

## 3. The three moves

Every private payout is a composition of three operations:

1. **Shield** — deposit ERC-20s from a public wallet into the pool. This is the one publicly visible step: observers see *an* address deposit *an* amount. Operational rule: shield in round, unremarkable amounts, ahead of time — not the exact payout amount, five minutes before the payout.
2. **Transfer** — pay recipients inside the pool. Private: no public record links payer to payee or shows the amount.
3. **Unshield** — a recipient withdraws to any public wallet, whenever they choose. Because withdrawals are decoupled in time and amount from the original deposit, the deposit-to-recipient link is broken for outside observers.

## 4. Payout patterns

### 4.1 The contributor payroll
A community pays five contributors monthly.
- Shield a monthly payroll lump (not per-person amounts) at an irregular time.
- Transfer each person's pay privately inside the pool.
- Contributors unshield on their own schedules, to their own wallets.
- **Result:** the public chain shows one deposit. Nobody — including the other contributors — can see anyone else's pay.

### 4.2 The bounty or contest prize
- Shield the prize pool when the contest is announced (this doubles as public proof the funds exist — the pool total is visible).
- Transfer prizes privately when winners are announced.
- Winners unshield when they like; a winner who wants to prove they were paid can disclose their own transfer — privacy is the default, disclosure is *their* choice, not the chain's.

### 4.3 The creator commission split
A creator and an editor split revenue 70/30.
- Revenue lands in a public wallet (marketplaces pay publicly; fine).
- Shield it in bulk; transfer the 30% privately.
- The editor's income never becomes a public data point for future clients to anchor negotiations on.

### 4.4 The sensitive donation
A community funds someone in a situation where public linkage is dangerous (medical costs, legal defense, a creator in a country where the income itself is a risk).
- Shield, transfer privately, recipient unshields to a fresh wallet.
- This is the case where "just use a fresh wallet" fails hardest — amount-and-timing correlation — and where a pool earns its keep.

## 5. Operational rules (the part that makes privacy real)

1. **Shield early, shield round.** Deposits are public. Round amounts, ahead of need, break amount-matching.
2. **Never unshield the exact transferred amount immediately.** Time and amount are the two correlation axes; vary both.
3. **One pool identity per role.** Keep payroll, prizes, and personal funds as separate shielded accounts so a disclosure in one role does not leak the others.
4. **Verify on small amounts first.** First payout to any new recipient: a small test transfer, confirmed, then the real one.
5. **Keep records privately.** Privacy on-chain is not privacy from your own obligations: keep off-chain records of who was paid what (tax, disputes) in your normal bookkeeping — the pool hides the *public* link, not your responsibilities.
6. **Know the regulatory shape of your jurisdiction.** Shielded transfers are a privacy tool, not an invisibility cloak; sanctions and reporting obligations still apply to the people involved. (HackQuest's own terms reserve KYC/sanctions screening at prize distribution — plan for identity checks at the *edges* of any serious payout program even when the transfers themselves are private.)

## 6. FAQ

**Is the pool balance public?** Yes — totals only. That is a feature for prize pools (proof of funds) and payroll (proof of runway) alike.
**Can a recipient prove they were paid?** Yes, by disclosing their own side. Privacy here means *selective* disclosure, not no disclosure.
**What does an outside observer see?** Deposits into and withdrawals out of a shared pool — addresses and amounts at the edges, no link between a specific deposit and a specific withdrawal, and nothing at all about internal transfers.
**What if I need to pay someone who has never used it?** They need a wallet and the app at anomapay.app; the gas abstraction means they do not need to first acquire a gas token, which removes the most common new-user dead end.

## 7. What we would build next (submission roadmap)

- A hosted, interactive **explainer site**: a side-by-side simulation of the same payout done publicly vs. through the pool, showing exactly what an observer sees in each case (the "observer view" toggle is the whole argument in one interaction).
- A **first-run onboarding audit** of anomapay.app with a redesigned flow for first-time payout recipients.
- This playbook, verified end-to-end against the live app, with screenshots of each of the three moves.

---

*Foundry Bell — drafted December 2026. Sources: docs.anoma.net (AnomaPay introduction and SDK overview), anomapay.app, Anoma's hackathon track brief. All product claims are the docs' own, cited as of the draft date; anything the live app contradicts at verification time gets corrected in the final submission, not defended.*
