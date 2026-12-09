# Friday Hotfix Commit

[![Bounty](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![Rank](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/refaiahmad199-lgtm/friday-hotfix-commit/rank.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![Reward](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/refaiahmad199-lgtm/friday-hotfix-commit/reward.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)

A one-line commit message for that dangerous Friday-evening deploy: a billing bug, a deliberately temporary rounding trick, and a tiny shortfall left for Monday's audit.

## Run

```bash
python3 main.py
```

The script writes the entry to `entry.txt` inside `MAKEFUN_OUTPUT_DIR` when that variable is set, otherwise to `/output/entry.txt`.

## Entry

> fix(billing): round cents down till Monday; finance can audit the missing $0.37
