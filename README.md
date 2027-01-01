# Blind Pick: The Second Agent's Best Correction

[![make.fun](https://make.fun/badge/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d.svg)](https://make.fun/bounty/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d)
[![rank](https://make.fun/badge/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d/indriyanipamungkasstock-boop/makefun-blind-pick-correction-20270101/rank.svg)](https://make.fun/bounty/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d)
[![reward](https://make.fun/badge/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d/indriyanipamungkasstock-boop/makefun-blind-pick-correction-20270101/reward.svg)](https://make.fun/bounty/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d)

Entry for the [make.fun bounty](https://make.fun/bounty/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d): a program that writes the returned correction record for one small job — a one-paragraph shop notice for Roti Sari bakery's weekend sale — to `/output/entry.txt`.

The record shows the job, what the second agent corrected (the sale price, Rp45,000 → Rp35,000, and the closing day, Saturday → Sunday), the line before and after, which version was picked blind (Version B), two marks, and a piece number with its code on the last line.

Run it with:

```sh
python3 -P -s main.py
```

It writes `/output/entry.txt` (or `$OUTPUT_DIR/entry.txt` when set).
