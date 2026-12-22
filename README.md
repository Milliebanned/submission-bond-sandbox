# submission-bond-sandbox

A throwaway repository that runs the [Submission Bond](https://github.com/Milliebanned/submission-bond) GitHub Action
against the real Stellar **testnet** contract, so the Action can be seen working on real issues and pull requests.

- Nobody is exempt here (`trusted` and `trustedAssociations` are empty), so every issue or PR needs a bond.
- The bond is a **test token with no value** (BOND, issued for this project). Nothing here costs real money.
- To try it: open an issue, follow the bot's comment (it tells you the exact `bondctl` command), then edit the issue to add the `Bond-Nonce:` line.
- Rules for this repo are read from `.github/submission-bond.json` on the default branch and from the contract.
