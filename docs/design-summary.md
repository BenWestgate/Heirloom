# Heirloom: design summary for review

Ben Westgate, 16 December 2026

## What we're asking for

A concept ACK or NACK on Heirloom, and a cursory ACK or NACK on the approach below. Detailed review comes later; no code exists yet. A [longer design doc](design.md) has the detail for anyone who wants it.

## Problem and goal

Most people pick a backup scheme (1-of-1, 2-of-3, 3-of-5) without reference to the places and people they actually have. The right layout depends on how likely each holder is to lose a share, leak it or be cut off, and above all on how those risks move together: two relatives in one town share a flood and may share a motive.

Heirloom is a small offline wizard that asks about the user's places, professionals and heirs, has them rate those risks, and recommends the layout with the lowest chance of failure. Failure means either nobody can recover (loss) or someone other than the owner, or later the heirs, can (theft). It covers codex32/SSS shares and multisig keys alike, and outputs a layout, never a secret.

It has a second purpose: making users think about risks they would not have considered. Bails will ship it in place of its fixed choices, and python-codex32 will link to it.

## Approach

1. **Holders.** The user lists their own places (home safe, bank box, a memorised passphrase), professionals (lawyer, accountant) and heirs, starting from a suggested list of close family. The wallet’s devices (hardware wallet, USB stick, computer), their backups, and the PINs or passphrases that unlock them are holders too.
2. **Ratings.** For each holder: the yearly chance of loss and of theft (including robbery and coercion), and of being unreachable when quick access matters. Answers are five frequency-anchored levels ("about once in 30 years") with an optional exact percentage. Whether a holder keeps paper or metal nudges the suggested levels. A separate pass re-rates from the heirs' view, assuming the owner dies this year.
3. **Correlation from traits.** The user tags holders with traits they already think in: household, town, country, family branch, employer, bank, plus one “who does this person know?” multi-select per holder. Each shared trait or set of acquaintances is a group with its own shared-loss, collusion and shared-theft ratings.
4. **Search.** The optimiser scores every feasible plan: the unshared secret or copies of it, any *m*-of-*n* with duplicate shares, several independent sharings, multisig, and multisig whose keys are each secret-shared. It is exact up to about 10 holders and heuristic beyond.
5. **Targeted follow-ups.** The optimiser finds the few specific groups its best layouts depend on, including ones no trait covers, and asks about them by name: "Alice, Bob and Carol together could spend your coins. How likely are they to act together?" It repeats until the answer stops changing, within a short budget.
6. **Output.** The layout, with share indices chosen to match holders (A for Alice); the total failure risk split into loss and theft, compared with 2-of-3 and 3-of-5; a note when a one-level change in any rating would change the answer; and a printable sheet per holder.

**Risk model in one paragraph.** Correlation uses common shocks: each holder and each group has independent yearly events, and a group event hits every member at once. Group ratings feed the model directly, with no correlation coefficients for users to understand. Loss is scored per check interval (6 months suggested), because a lost share is noticed and replaced; theft accumulates until the user reshares. Spending is a risk event too: a secret-shared seed is reassembled on one device, while multisig never brings keys together, so the user’s chance of spending in the interval and their concern about the signing device set how much that matters. A stateful wallet adds a second spending path, device plus unlock secret; a stolen device counts as compromised when its passphrase is weak for its key stretching (BIP39’s is light, LUKS2’s heavy), assuming the attacker knows an address. With independent holders the score reduces to Ittay Eyal's wallet-design failure probability, which serves as the test baseline.

## Key choices and scope

- **Offline and minimal.** Python standard library only, so it runs on Tails and air-gapped devices. It never asks for or sends holdings data. MIT licence.
- **Library first.** A core library and CLI come first; a GUI on the same library follows before it ships in Bails.
- **Short wizard over exhaustive questioning.** Rating every combination of 10 holders would mean hundreds of questions. Traits plus targeted follow-ups keep it to minutes, and every question affects the result.
- **Defaults from codex32 practice.** Following Andrew Poelstra's guidance: thresholds of 2 or 3, about 4 or 5 shares, copies of one share to a group that would fail together, distinct shares to the least correlated holders, a quick check every 6 months with the codex32 worksheets, and plans simple enough for an estate lawyer to follow. Where multisig is usable for spending, plans can secret-share each key’s seed for the backups, a pattern Poelstra endorses for an emergency key.
- **Simplest plan that is not significantly riskier.** Heirloom recommends the simplest plan whose failure risk is within the confidence interval of the lowest-risk plan found, and shows that plan as a footnote. Thresholds of 4 or more count as more complex, because resharing after a compromise should still be done by hand.
- **Coarse, robust answers.** Users can't give precise probabilities, so the optimiser prefers layouts that stay good if a rating is off by a level.
- **Loss vs theft weight.** One question sets how much worse theft is than loss, or the reverse; "equally bad" is the default.
- **Inheritance advice.** The report recommends a timelocked transaction to each heir as the main inheritance path, so the threshold can stay known to few people.

**Not in 1.0:** holder-derived strings via BIP85 (after 1.1, once the codex32 application is merged), subsharing, resharing, and storage practice, which belongs in the python-codex32 guide.

**Plan:** (1) design review and repository, done pending review; (2) core library with tests; (3) CLI wizard, completing milestone 1; (4) GUI and Bails integration.

## Questions for reviewers

1. Is the goal worth a separate tool, and is the failure definition (loss or theft, weighted) the right objective?
2. Is the common-shock model with trait groups and targeted follow-ups a sound way to capture correlation without overwhelming users?
3. Should all thieves be assumed to pool their shares (cautious), or should outsiders and colluding holders be separate adversaries?
4. codex32 headers show every holder the threshold. Acceptable, or something to work around?
5. What would make you not use or recommend this?

## Sources

- [Bails discussion #90, Storage threat model tutorial](https://github.com/BenWestgate/Bails/discussions/90)
- [Bails issue #403](https://github.com/BenWestgate/Bails/issues/403)
- [Ittay Eyal, On Cryptocurrency Wallet Design (2021)](https://drops.dagstuhl.de/entities/document/10.4230/OASIcs.Tokenomics.2021.4)
