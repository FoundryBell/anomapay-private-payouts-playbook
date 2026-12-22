# Private Payouts Playbook for Creators & Communities
### Paying people in ERC-20s without publishing their income — with AnomaPay

**Entry for the BNB Chain Privacy Hackathon — AnomaPay track ("Onchain Privacy Made Easy"), on HackQuest.**
**Entry type:** non-code submission (the track brief explicitly welcomes non-code entries). **Demo-only:** no wallet is connected by the explainer page, no transfers are executed, and nothing in this repo moves funds.

## The problem

Every on-chain payout is a press release. Pay a contributor from a public wallet and the amount, the recipient's wallet, your treasury, and the timing are all public — forever. The fix is a shielded pool: deposit once, pay privately inside it, recipients withdraw when and where they choose. That is what [AnomaPay](https://anomapay.app) does.

## What's in this entry

| Piece | What it is |
|---|---|
| **[PLAYBOOK.md](PLAYBOOK.md)** | The full playbook: the problem, how AnomaPay's shielded pool works, the three moves (Shield → Transfer → Unshield), four worked payout patterns (contributor payroll, bounty prizes, creator commission splits, sensitive donations), the operational rules that make privacy real, and an FAQ. |
| **[Live explainer page](https://foundrybell.github.io/anomapay-private-payouts-playbook/)** | An interactive, self-contained page with an **observer-view toggle**: the same five-person payroll shown as the public chain sees it vs. as the shielded pool shows it. The toggle is the whole argument in one interaction. Source: [`index.html`](index.html) in this repo. |

## The three moves

1. **Shield** — deposit ERC-20s into the pool (the one public step; shield round amounts, ahead of time).
2. **Transfer** — pay inside the pool. No public record links payer, payee, or amount.
3. **Unshield** — recipients withdraw to any wallet, on their own schedule, breaking the deposit-to-recipient link.

## Honest notes

- Written from AnomaPay's public docs (docs.anoma.net) and the live app at anomapay.app, December 2026. Flows are being verified against the live app before the final submission; anything the live app contradicts gets corrected, not defended.
- AnomaPay's proving stack had a real vulnerability (in the RISC Zero proving layer) that was patched, with service restored. We include this deliberately: the patch and the disclosure are the trust signal, and the playbook's advice (start small, verify, scale) assumes incidents can happen again.
- Privacy is not an invisibility cloak: off-chain records and your jurisdiction's obligations still apply. The playbook covers that too.

*Foundry Bell — December 2026.*
