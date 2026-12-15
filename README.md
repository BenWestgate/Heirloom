# Heirloom

Heirloom helps you decide how to back up a secret, such as a Bitcoin seed,
so that you (or, later, your heirs) can always recover it and nobody else can.

It asks about the places and people you trust, has you rate how likely each
is to lose your backup, leak it or be cut off from you over the next year,
and how those risks move together in groups. It then recommends the backup
layout with the lowest overall chance of failure:

- the threshold and number of shares (codex32/SSS shares or multisig keys)
- how many copies of each share to make
- who or where keeps which share, or the unshared secret
- whether to make more than one independent sharing

It also reports how much of the remaining risk comes from loss and how much
from theft, and prints instructions for each heir and custodian.

## Status

Design stage, open for concept and approach review: start with the
[design summary](docs/design-summary.md); the [full design](docs/design.md)
has the detail. No code yet. Milestone 1 is a core library and a command-line
wizard; a graphical interface follows for use in
[Bails](https://github.com/BenWestgate/Bails).

## Principles

- Runs offline, including on Tails, using only the Python standard library.
- Never sees, stores or outputs a secret: it only recommends a layout.
- Never sends your answers anywhere.
- Small and reviewable.

## Background

- [Storage threat model tutorial (Bails discussion #90)](https://github.com/BenWestgate/Bails/discussions/90)
- [Bails issue #403](https://github.com/BenWestgate/Bails/issues/403)
- Ittay Eyal, [On Cryptocurrency Wallet Design](https://drops.dagstuhl.de/entities/document/10.4230/OASIcs.Tokenomics.2021.4) (2021)

## License

[MIT](LICENSE)
