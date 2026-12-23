# What the labels mean

| Label | Meaning |
|---|---|
| `bond:required` | The bot asked for a deposit and is waiting for it |
| `bond:posted` | The deposit is locked on Stellar. The maintainer should look at this |
| `bond:accepted` | The maintainer accepted the work and the deposit was returned |
| `bond:slashed` | The maintainer marked it as spam. The deposit is locked for good |
| `bond:expired` | Nobody answered in time, so the deposit was returned |
