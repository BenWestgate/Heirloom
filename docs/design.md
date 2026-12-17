# Heirloom design

Ben Westgate, 16 December 2026

## Purpose and scope

Heirloom asks a user about the places and people they trust, has them rate realistic risks, and recommends the backup layout with the lowest chance of all-cause failure over the next year. The wizard's second job is to make users think about risks they would not have considered on their own.

"Failure" means any outcome other than: the owner (or, after death, the heirs) can recover, and nobody else can. That covers loss (no one can reach the threshold), theft (an adversary or colluding holders reach it) and coercion.

**Milestone 1 delivers** a standard-library Python core (risk model, evaluator, layout search) and a CLI wizard. A GUI follows before Heirloom ships in Bails, built on the same core.

**In scope for 1.0**

- Thresholds and share counts for codex32/SSS shares and multisig keys alike; up to 31 shares
- Copies per share, who or where gets which share(s), and plans with no sharing (the unshared secret or copies of it)
- Several independent sharings of the same secret, and multisig plans whose keys’ seeds are each copied or secret-shared
- Correlated group risk from day one
- A suggested list of heirs, an owner-alone recovery option, and semantic share indices

**Not in 1.0**: holder-derived child strings via BIP85 (waits for the codex32 application to be merged, then post-1.1), subsharing, resharing, and storage practice (paper, ink, tamper evidence), which belongs in the python-codex32 user guide.

**Non-negotiables**: runs offline (Tails, CryoStick/CipherStick), standard library only, never sees or outputs secrets, never sends holdings data anywhere, not AI-based, MIT licence.

## Inputs: holders, groups and questions

The user describes **holders** and **groups**, then rates each over the next 12 months. Answers are coarse levels anchored to frequencies, with an optional exact percentage.

**Holders** are anything that can keep a share or the secret:

- The owner's places: home safe, bank box, office drawer, a memorised passphrase
- Professionals: estate lawyer, accountant
- Heirs: the wizard suggests spouse, children, parents, siblings, grandparents and grandchildren as defaults; the user removes, renames or adds

**Devices and unlock secrets are holders too.** Every wallet runs on something, and that device and the secret that unlocks it are ways to spend the coins or to lose them:

- Devices: a hardware wallet, a Bails CipherStick or CryoStick, a computer holding a wallet file, and every backup of these. Each has a location, so it joins the same trait groups as people and places (a CipherStick at home shares the household fire).
- Unlock secrets: a PIN, a device or LUKS passphrase, a BIP39 passphrase. Each can be forgotten (loss) or learned by someone else (theft). A memorised secret sits with the owner and dies with them unless it is also written down for the heirs.

Wallet type matters. A **stateful** wallet keeps keys on the device, so a device plus its unlock secret is a spending path alongside the seed backup. A **stateless** wallet keeps nothing at rest, so recovery from the backup is the only path, and the device matters only at spend time. A stateful device can also hold what the seed backup does not, such as wallets made after the backup; Bails warns that losing every CipherStick loses coins deposited to new wallets.

Bails’ backup instructions ([ibd-progress](https://github.com/BenWestgate/Bails/pull/424)) supply defaults for its USB sticks. A stick is useless without its passphrase, so losing one is worse than having it stolen. Unpowered flash fades (JEDEC: about a year at 30 °C), so sticks are refreshed every 6 months, matching the suggested check interval. Backups go to separate locations a few miles apart, and a stick that may have been tampered with is never booted.

The wizard asks which wallet the user runs, lists its devices and backups as holders with locations, and asks about each unlock secret: memorised or written down, where, and how strong.

**Groups** are sets of holders whose risks move together: one household, one city, one country, one side of the family, one firm. A holder can be in several groups.

**How groups are collected.** Asking about every combination of holders does not scale: 10 holders give 45 pairs and 120 triples for theft alone, and loss depends on large groups (n − k + 1 holders failing together). So groups come from two sources:

1. **Traits.** The user tags each holder with traits they already think in. Each shared trait becomes a group, rated once. Traits cover the large loss groups and give a starting estimate for every small theft group.
2. **Targeted follow-ups.** After a first search, the wizard finds the specific groups its best layouts depend on, including groups no trait describes, and asks about them by name: "Alice, Bob and Carol together could spend your coins. How likely are they to act together?" It re-runs and repeats until the recommendation stops changing, within a small question budget. With 4 or fewer holders it asks every group directly.

**Who knows whom.** For each holder the wizard asks one multi-select: “Which of the other holders does this person know?” Each set of holders who all know each other becomes a collusion group, and the largest sets get targeted follow-ups first. Holders who know none of the others cannot find each other, which is how the model credits that protection.

Follow-ups are part of the wizard's purpose: they make users consider combinations they had not thought about.

| Trait | Correlates | Example |
| --- | --- | --- |
| Household or building | Loss, theft, access | Fire, burglary, a raid |
| Town or region | Loss, access | Flood, earthquake, local lockdown |
| Country or jurisdiction | Loss, theft, access | War, seizure, capital controls, travel limits |
| Family branch | Theft (collusion) | One side of the family acting together |
| Marriage | Theft, access | Divorce turns a spouse and in-laws against you |
| Employer or firm | Loss, theft | Two partners at one law firm; the firm closes |
| Institution | Loss, access | Two boxes at one bank; the bank fails or is drilled |
| Generation | Loss | Grandparents die within a few years of each other |
| Travels with the owner | Loss (inheritance) | Owner and spouse die in the same accident |
| Known as a Bitcoin holder | Theft | Targeted robbery and coercion |
| Who knows whom (per-holder multi-select) | Theft (collusion) | Holders who know each other hold shares can find each other |

**Inverse correlation.** Some pairs are less likely to fail together than chance: feuding family branches watch each other, holders who do not know the others exist cannot collude, and holders in distant countries rarely share a disaster. The common-shock model treats independence as its floor, so 1.0 captures these as the absence of a shared group. Modelling true negative correlation is an open question.

**Rating scale (proposed, to be user-tested)**

| Level | Wording shown | Yearly probability shown |
| --- | --- | --- |
| Very low | About once in 100 years | 1% |
| Low | About once in 30 years | 3% |
| Medium | About once in 10 years | 10% |
| High | About once in 4 years | 25% |
| Very high | About every other year | 50% |

An advanced field accepts any percentage typed instead. The 2023 spec used 5%, 10% and 20%; the wider range covers safe-deposit boxes at the low end and careless holders at the high end.

**Questions per holder**

1. Loss: chance this holder loses or destroys what you give them.
2. Theft: chance it is stolen, leaked or shared against your wishes, including treachery, robbery and coercion.
3. Access (only when the liquidity horizon is under 12 months): chance you or your heirs can get it back within 30 or 60 days of needing it. Otherwise access = 1 − (loss + theft).

**What each holder keeps.** One question per holder: paper, metal, or (from 1.1) a share derived via BIP85 from the holder’s own distributed backup. The answer only nudges the suggested loss and theft levels. Metal lowers loss from fire and flood but can raise theft, since it is harder to hide and shows up to metal detectors. A holder whose share derives from their own robust backup gets lower loss and theft. The optimiser does not choose a medium.

**Questions per group**

1. Shared loss: chance the whole group is lost at once (fire, flood, war, a lockdown).
2. Collusion: chance these people work together against you. No outsider is needed.&#32;
3. Shared outside theft: chance one outside thief or raid reaches several members, high for two holders in the same small town, low for holders in different countries.
4. Shared access loss: chance the group is cut off together, such as travel limits on another country.

**Global questions**

- Must you be able to recover alone? Yes suits savings; no suits inheritance.
- Must your heirs be able to recover alone? No suits savings, yes suits inheritance.
- Which is worse for you, losing the coins or having them stolen? Answers: theft is much worse, theft is a bit worse, equally bad (the default), loss is a bit worse, loss is much worse. This sets the loss-versus-theft weight.
- **Inheritance pass**: re-answer loss and access from your heirs' point of view, assuming you die suddenly this year.

The exercise is meant to be repeated yearly, since risks change.

## Risk model

Correlation is modelled with **common shocks**: every holder and every group has its own independent yearly events, and a group event hits all its members at once. This turns the user's group ratings directly into model inputs, with no correlation coefficients to explain.

**Events, each independent of the others**

- Holder *i*: lost (probability from its loss rating), compromised (from its theft rating), unreachable (from its access rating, when asked)
- Group *g*: all members lost, all members compromised together (collusion, or one outside theft reaching the whole group), all members unreachable

A holder ends the year in one of three states: **safe**, **lost** (gone or unreachable) or **compromised** (an adversary holds a copy). Compromised outranks lost. A compromised holding is also treated as lost to the owner, since thieves keep what they take (except a memorised passphrase if any).

**Scoring a layout.** A layout says which holders get which shares of which sharing (threshold *m* of *n*), or the unshared secret. For each combination of events:

- **Theft** if, for any sharing, the compromised holders together hold at least *m* distinct shares (or any holder of the unshared secret is compromised). By default all adversaries are assumed to pool what they take, which is the cautious choice.
- **Loss** if no theft and, for every sharing, the safe holders together hold fewer than *m* distinct shares.
- **Success** otherwise.

```latex
P_\text{fail} = w_L \, P(\text{loss}) + w_T \, P(\text{theft})
```

The weights come from the "which is worse" question; equal weights give Eyal's failure probability. The report always shows the unweighted total and the loss/theft split.

**Two scenarios.** The owner-alive scenario uses the normal ratings, and the owner counts as a holder of their own places. The inheritance scenario uses the heirs'-view ratings with the owner removed. Both are reported; the optimiser minimises a blend of the two (see open questions).

**Computing it.** With up to about 10 holders and a handful of groups, the probability is computed exactly by enumerating group events, then combining holder states with a dynamic programme over share counts. Beyond that, a seeded Monte Carlo estimate is used and labelled as an estimate.

**Horizon.** The optimiser minimises failure over one check interval, 6 months suggested. Loss resets at each check, since a lost share is noticed and replaced, so loss is a per-interval risk. Theft does not reset: a leaked share stays leaked until the user sweeps funds or makes a new sharing, so compromise is accumulated since the last resharing.

**Check interval.** Poelstra recommends a schedule: each holder digs out their share, fills in a codex32 quick check worksheet (about 10 minutes by hand) and reseals it. In the TABConf 6 workshop he says “every three or six months” and uses six months as his example; on the Stephan Livera podcast he says “every year or every six months”. The 2022 codex32 book gives no interval. The wizard suggests every 6 months, accepts 3 to 12, and uses the chosen interval as the loss interval. A check also proves each holder can still find and handle their share.

**Spend-time risk.** Spending is a risk event, and it is where multisig and secret sharing differ. A secret-shared seed must be reassembled on one device to sign, so a compromised device, app or coordinator sees the whole secret. A *k*-of-*n* multisig signs on *k* separate devices and never brings the keys together, which is why Poelstra calls multisig “universally better” when it is usable. With no spend in the interval, the two carry the same risk.

The wizard asks two questions:

1. How likely are you, or your heirs, to need to spend or move these coins within the check interval? Same five-level scale.
2. How concerned are you about the device or software you would use then being compromised? Not concerned, somewhat, or very.

The model adds one spend event with probability *s* per interval. At that event an assembled secret is stolen with probability *c*. A multisig is stolen only if *k* signers are compromised: *c* to the power *k* for independent signers, plus a shared term for a common coordinator or firmware vendor (*c*/10 across different vendors, *c* for one vendor). A spend also adds loss: multisig needs its wallet descriptor (all public keys) to survive, and a recovery can fail. Starting values, our own estimates to be validated: *c* = 0.1%, 1% and 5% per spend for the three answers.

No published per-recovery compromise rate exists. The magnitudes rest on these data points: [Chainalysis counted 158,000 personal wallet compromises](https://www.theblock.co/post/382477/crypto-hack-2025-chainalysis) with at least 80,000 victims and $713 million taken in 2025; [a fake Ledger Live app in the Mac App Store](https://dev.to/simon_paxton/fake-ledger-app-stole-95m-through-seed-phrase-theft-2g25) took over $9.5 million from 50+ people who typed their seed while restoring (April 2026); and [Dark Skippy](https://cointelegraph.com/news/dark-skippy-method-can-steal-bitcoin-hardware-wallet-keys) (2024) showed malicious signer firmware can leak a seed in two signatures. Each struck at the moment a seed is entered or used.

**Spending paths.** The owner, or later the heirs, can spend if any path survives. A thief can spend if any path falls to them.

- Seed backup: the threshold of shares, or one copy of the secret
- Device (stateful wallets only): one working device or device backup, plus its unlock secret
- When a BIP39 passphrase is used, every path also needs it

Loss means no path survives. Theft means an adversary completes any path. A stolen encrypted device or backup completes a path when its unlock secret is also compromised, or is weak enough to guess.

**Passphrase strength.** The model assumes the attacker knows one of the wallet’s addresses, so every guess can be checked offline. How strong a passphrase must be depends on its key stretching:

| Protected by | Cost per guess | Guess rate | Strong enough for 100 years against 1,000 rigs |
| --- | --- | --- | --- |
| BIP39 passphrase | PBKDF2-HMAC-SHA512, 2,048 rounds | about 1.4 million a second per RTX 5090, including address derivation | about 62 bits, or 5 random words from a 7,776-word list |
| LUKS2 (Bails, Tails) | argon2, about 2 s and up to 1 GiB per guess by default | memory-bound, tens a second per large server (our estimate) | about 48 bits, or 4 random words |

The last column is our arithmetic from the guess rates. The user describes how a passphrase was made (for example, 4 random words, or a phrase they chose), never the passphrase itself, and a standard-library estimator turns that into bits. Below the line, a stolen device or backup counts as compromised with the chance of cracking it within the horizon. Sources: [BIP39 guess rates](https://blog.codeminer42.com/coldcards-rng-what-about-your-passphrase/), [cryptsetup LUKS2 defaults](https://answers.launchpad.net/bugs/1820049).

**Robustness.** Coarse ratings are uncertain, so each candidate is also scored with every rating moved one level up and down, one at a time. The report flags a recommendation that would change under such a shift.

## Layout space and search

The search covers every plan shape, not only shares, and is exact for the realistic maximum of 10 holders.

**Plan shapes searched**

- The unshared secret with one holder, or copies with several
- One *m*-of-*n* sharing, with any share given to several holders and any holder given several shares
- Two or more independent sharings of the same secret (for example 2-of-3 among family plus 2-of-3 among professionals)
- Mixes, such as a sharing plus one copy of the secret in a hidden location.
- Multisig, with "share" read as "key"; the output names which one
- Multisig with secret-shared keys: each key’s seed is held whole, copied, or split as its own codex32 sharing, for example a 2-of-3 whose third, emergency key is split 2-of-3 among family. Poelstra endorses this pattern for an emergency key and recommends secret sharing for seeds kept at rest for years. To bound the search, each key’s backup is one sharing with a threshold of 3 or less

**Search strategy**

1. Exact: for each (*m*, *n*) with *n* up to the holder count plus a small margin, search assignments of share sets to holders. Symmetry (holders with identical ratings and groups) and branch-and-bound on the best score so far keep this fast at 10 holders.
2. Beyond about 10 holders or 31 shares: a seeded local search (start from the best small plan, then move, add, remove or duplicate a share) in the spirit of Eyal's evolutionary search. Larger inputs are allowed but have no speed guarantee.
3. Candidates are ranked by the simplicity rule below.

**Practical priors from the codex32 authors.** Andrew Poelstra's guidance (see Sources) shapes the defaults without limiting the search:

- Thresholds of 2 or 3, scored as described under Thresholds below.
- Share counts of about 4 or 5. Few people can name 10 holders they would each trust; past 10 a plan is probably distributing too much.
- Copies of one share to a correlated group. People who know each other and share a threat model (for example friends in the Bitcoin industry) get copies of the same share, so their joint compromise counts as one. Distinct shares go to the least correlated holders. The search seeds its local search with this pattern and the report explains it.
- Comprehensibility, applied through the simplicity rule below.

**Simplicity rule.** Heirs and lawyers must follow the plan from written instructions, so Heirloom recommends the simplest plan whose all-cause failure is not significantly higher than the lowest found. Not significantly higher means the 90% interval of the paired difference includes zero. The interval comes from re-scoring both plans over ratings sampled across each rating’s level band, plus Monte Carlo error where that is used. Complexity is compared in this order:

1. Structure: the secret or one sharing, then several sharings, then multisig, then multisig with secret-shared keys
2. Threshold tier: 3 or less, then 4 or more
3. Distinct shares or keys, then the number of holders who learn the threshold

When the lowest-risk plan differs from the recommendation, the report shows it as a footnote with its risk.

**Thresholds.** The codex32 book says the threshold “should be two or three”, calls more than 3 “not recommended”, and warns that higher values “are a bad trade-off between usability and robustness (which are damaged) and security (which is improved)” and “increase the chance of key loss”. Its main worksheets cover only 2 and 3. Poelstra says going from 1 to 2 is a huge gain, 2 to 3 a smaller one, and beyond that gathering shares costs more than it protects. python-codex32 makes any threshold easy to compute, but hand recovery still happens: after a share is compromised, resharing should be done by hand so the secret never touches a computer again. So Heirloom:

- Scores thresholds only through real effects: each extra share needed adds coordination failure (loss and access ratings) and hand-recovery effort and error at resharing time
- Puts thresholds of 4 or more in a more complex tier, so the simplicity rule keeps 2 or 3 unless a higher threshold is clearly safer
- Never penalises the share count directly, following Poelstra’s “have as many shares as you practically can”, and flags plans needing more than 10 holders

**Validation.** With all groups removed, results must match Eyal's independent-key results for up to 5 keys. Hand-worked cases with one strong group (a household fire, a colluding family branch) check that correlation changes the answer in the expected direction.

## Outputs

The wizard outputs a layout, a risk report and printable instructions. It never sees or outputs a secret.

**Layout**: the plan shape, threshold and share count per sharing, and for each holder which shares (or the secret) they keep.

**Semantic share indices.** Each holder or group holding the same share gets the codex32 share index letter that matches their name or place where possible (A for Alice, C for Carol, H for home safe, F for friends, P for passphrase). Rules:

- Indices come from the bech32 alphabet, which has no b, i, o or 1; s is reserved for the secret.
- If the first letter is unavailable or taken, try the next letters of the name, then any free letter, and show why.
- A holder with several shares gets several letters from their name.
- Multisig plans label keys by holder instead.

**Risk report**

- Total chance of failure this year, split into loss and theft, for the owner-alive and inheritance scenarios
- The same figures for the common fixed choices (1-of-1, 2-of-3, 3-of-5) so the user sees what the tailored plan gains
- Which single holder or group contributes most to each risk
- A robustness note when a one-level change in a rating would change the recommendation

**Printable instructions**, one sheet per holder: their name, the share header and index, what to store and how, when to release it and to whom, and how to confirm the requester's identity and safety, written for a careful but non-technical reader such as an estate lawyer, pointing to the codex32 booklet for checks and recovery, and including the remote handover rules (in-person handover, then transmission over encrypted messaging only after a video or even police wellness/welfare check).

**Inheritance advice.** The report recommends a timelocked transaction to each heir as the primary inheritance path, so that the threshold and the share layout can stay known to as few people as possible.

## Architecture and interfaces

One small library does all the work; the CLI and the later GUI only ask questions and show results.

**Package `heirloom`** (standard library only, Python 3.11+, available on Debian 12 and newer, which covers current Tails)

- `model`: holders, groups, ratings, the level-to-probability table; load and save as JSON so the yearly re-run starts from last year's answers
- `risk`: the common-shock evaluator (exact and Monte Carlo)
- `search`: plan enumeration, branch-and-bound, local search
- `indices`: semantic index assignment
- `report`: risk summary and per-holder instruction sheets as plain text and Markdown or html
- `cli`: the question flow, also usable non-interactively with a JSON file

**CLI flow**

1. Purpose: savings, inheritance or both; must you recover alone?
2. Your places, then professionals, then heirs (from the suggested list), and what each will keep (paper or metal); then the wallet type, its devices and backups, and how each is unlocked
3. Traits: the user tags each holder (household, town, country, family branch, employer, institution, generation), then one “who does this person know?” multi-select per holder; each shared trait or set of acquaintances becomes a group, rated once
4. Ratings per holder, then per trait group, then loss-versus-theft weight and the two spending questions. A first search runs, then targeted follow-ups ask about the specific groups the best layouts depend on, until the recommendation stops changing
5. Inheritance pass
6. Recommendation, report and instruction sheets

**GUI.** Built before Heirloom ships in Bails, on the same library. Tkinter is the leading candidate if it is present on Tails; this needs checking before the GUI starts.

**Testing.** `unittest` only; Eyal's independent cases and hand-worked correlated cases as fixtures; deterministic seeds for every Monte Carlo test.

## Roadmap

1. **Design review** (this doc) by Ben and Bruce; repository created with README and licence.
2. **Core library**: model, evaluator, search, indices, with tests against Eyal's cases.
3. **CLI wizard**: question flow, report, instruction sheets. Milestone 1 ends here.
4. **GUI and Bails integration**, replacing Bails' fixed 1-of-1, 2-of-3, 3-of-5 and custom choices; python-codex32 links to Heirloom.
5. **After 1.1**: holders who derive their string from their own backup via BIP85, once the codex32 application is merged. Later still: subsharing and resharing.

## Open questions

- [ ] Are the five rating levels and their percentages right, and do users pick better with frequency wording than with low/medium/high? Needs a small trial.
- [ ] Should all thieves be assumed to pool their shares (cautious, the current default), or should outside thieves and colluding holders be separate adversaries?
- [ ] How should the owner-alive and inheritance scenarios be blended: by the owner's own chance of dying this year, by a user-chosen priority, or by showing both and letting the user pick?
- [ ] codex32 headers reveal the threshold to every holder. Is that acceptable, or should instructions avoid printing it where possible?
- [ ] Robustness rule: minimise the worst case over one-level rating shifts, the average, or only warn?
- [ ] Should deposit access (public keys more reachable than the spending quorum) be in 1.0 or later?
- [ ] Is the LUKS2 guess-rate estimate right? It needs a benchmark of argon2 at Bails’ settings.
- [ ] Is Tkinter available on Tails for the GUI?

* [ ] Are the starting spend-time compromise levels (0.1%, 1% and 5% per spend) reasonable? No published per-recovery rate exists.
* [ ] Is 90% the right confidence level for the simplicity rule, and is the complexity order right (for example, is multisig harder for heirs than two sharings)?

## Sources

- [Bails discussion #90, Storage threat model tutorial](https://github.com/BenWestgate/Bails/discussions/90)
- [Bails issue #403](https://github.com/BenWestgate/Bails/issues/403)
- [Ittay Eyal, On Cryptocurrency Wallet Design (2021)](https://drops.dagstuhl.de/entities/document/10.4230/OASIcs.Tokenomics.2021.4)
- [arXiv 2509.25408, choosing a threshold](https://www.arxiv.org/abs/2509.25408)
- Andrew Poelstra on codex32: Stephan Livera Podcast episode 506; a codex32 book interview; the TABConf 6 workshop on hand-computed secret sharing and checksums (transcripts in the project files)
- [codex32 (BIP93)](https://github.com/BlockstreamResearch/codex32)
- codex32 book, 2022-09-26 edition (project files)
- [Chainalysis 2025 theft figures, via The Block](https://www.theblock.co/post/382477/crypto-hack-2025-chainalysis)
- [Fake Ledger Live app on the Mac App Store, April 2026](https://dev.to/simon_paxton/fake-ledger-app-stole-95m-through-seed-phrase-theft-2g25)
- [Dark Skippy disclosure, via Cointelegraph](https://cointelegraph.com/news/dark-skippy-method-can-steal-bitcoin-hardware-wallet-keys)
