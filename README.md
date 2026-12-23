# Arrabon sandbox

This repository runs the [Arrabon](https://github.com/Milliebanned/arrabon) GitHub bot against the live contract on Stellar's
test network, so you can watch it work on real issues and pull requests. (Arrabon was first called Submission Bond, which is where
the repository's name comes from.)

## Try the bot

1. [Open an issue](https://github.com/Milliebanned/submission-bond-sandbox/issues/new). Any title will do.
2. In under a minute the bot comments with the deposit it wants, normally 5 XLM, and a link to pay it.
3. Follow the link and press **Lock**. The page gives you a free test account. No wallet is needed.
4. Paste the line you get into the issue's description and save. The label changes to `bond:posted`.

The deposit is free test money. If nobody answers within 3 days, it can only go back to you.

## The rules here

* **Everybody pays, including the owner.** `trusted` and `trustedAssociations` are empty and `trustMergedElsewhere` is off, so
  the bot can be seen asking. A normal project lets its team and past contributors in free.
* The deposit is 5 XLM on Stellar testnet. It doubles for each earlier submission of yours that is still undecided.
* The rules are in [`.github/arrabon.json`](.github/arrabon.json) and in the
  [contract](https://stellar.expert/explorer/testnet/contract/CDFBEUYYQXUOTFPMZX2JE3K3W24DQV5KXUWJAPGDU3QWGGJCUBOA4I5F).

## Who made the examples

We did. The numbered demos were opened by this repository's owner, who also paid the deposits and played the maintainer.
The bot's comments, the labels and the Stellar transactions are real.
