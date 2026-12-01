# Review evidence for #29 / PR #44

Screenshots taken from the branch, served locally (`site/` on 127.0.0.1), with
the chain read from the same Sepolia explorer the live site uses.

| file | what it shows |
|---|---|
| `p-html-odiseo159-beep.png` | `/p/odiseo159-beep` from this branch, real chain data. The v3 and v4 bounty #1 rows carry their escrow label. |
| `p-html-credited-before.png` | Same page with a `PaymentCredited` event injected for the v4 bounty #1, on the code before `acd5240`. The v4 row reads **Self-funded** with `0.0004925 ETH`, i.e. a delivered payment. |
| `p-html-credited-after.png` | The same injected event on the code after `acd5240`. The v4 row reads **Credited, waiting to be withdrawn** with `0.0004925 ETH, credited`, and the row is not counted as earned. |

The `PaymentCredited` event is injected because the v4 escrow has not emitted
one on chain yet: its log holds `BountyPosted`, `DeadlineExtended`,
`SettlementProposed` and `BountySettled` for bounty #1, and nothing else. The
injection only changes the label and the accounting; the row count stays the
same, which is the point of the second fix.

Harness: `tools/review_harness/` in the side-hustle workspace
(`/Users/hqyx/Downloads/打工项目/tools/review_harness/`).
