# lily-ledger

## About this project

This repository is the public record of a statistical model that studies stocks listed on the Nepal Stock
Exchange (NEPSE). It exists so that anyone can check the model's track record for themselves, without having
to trust the person who runs it.

**What the model does.** After each trading day, the model ranks the NEPSE-listed stocks it covers by the
return it expects from each one over the next 10 trading days, compared with the market as a whole. It
ranks stocks against each other; it does not forecast whether the market as a whole will rise or fall.

**How each day is sealed.** Before the next trading session opens, that day's predictions are saved in one
file and sealed. Only the file's fingerprint (its SHA-256 hash) is published here, and the fingerprint is
timestamped on the Bitcoin blockchain with OpenTimestamps. The fingerprint reveals nothing about the
predictions, but it changes completely if a single character of the file changes. So once a fingerprint is
public, the predictions behind it can no longer be changed without anyone noticing.

**When the predictions are published.** The sealed file is published only after the outcome is known, that
is, after the 10-day holding period (plus a short buffer) has ended. Anyone can then compute its fingerprint
and compare it with the one published here weeks earlier. Nothing in this repository is a live
recommendation.

**When the record starts.** The verified record started on **4 November 2026**. From that day on, every
NEPSE trading day is either sealed in `ledger.json` or listed in `missed.json`. A missed day can never be added
later, so gaps stay visible instead of being filled in after the outcome is known.

**What is in this repository**

| path | contents |
|---|---|
| `ledger.json` | one entry per sealed day: the date, the number of predictions, the fingerprint, when it was sealed, and the earliest planned publication date |
| `proofs/` | one OpenTimestamps proof per sealed day, tying its fingerprint to a Bitcoin block |
| `revealed/` | the sealed prediction files themselves, each published only after its outcome is known |
| `reveals.json` | one record per published file: the date, its fingerprint, the trading session that ended its waiting period, and when it was published |
| `missed.json` | trading days on which no predictions were sealed in time (reason: "not committed in time"); never removed, never filled in later |
| `test-stamp/` | a single stamp of a meaningless random file, made to test the timestamping set-up; not a prediction |

The rest of this page explains the technical details and how to check a day yourself.

## How it works

NEPSE trades Monday to Friday, 11:00-15:00 Nepal time, except on public holidays.

1. **Same evening.** After the model runs on a trading day, every prediction for that day goes into one
   **canonical file**, and the file's SHA-256 hash (the *commitment*) is added to `ledger.json`. The file is
   also stamped with **OpenTimestamps**, and the proof is saved as `proofs/<pred_date>.ots`. Both are pushed
   here before the next session opens: 11:00 Nepal time on the next day NEPSE actually trades (the next
   weekday, or the one after a public holiday). A day that misses this deadline is never committed; it is
   listed in `missed.json` instead.
2. **While the holding period runs** (10 trading days plus a buffer), the file itself stays private. Only its
   hash is public.
3. **After the outcome is known**, the file is published in `revealed/<pred_date>.csv`. Anyone can hash it and
   compare the result with the commitment made weeks earlier.

## Why the `.ots` proofs matter: git dates are not proof

A git commit's date is written by whoever makes the commit, and it can be set to any value. History can also be
rewritten and force-pushed. So the dates in this repository's history, on their own, prove nothing about when a
prediction was made.

The proof of time is the **OpenTimestamps** file in `proofs/`. Each proof ties that day's commitment hash to a
Bitcoin block. Once the block is mined, nobody can produce a valid proof for a hash that did not exist before
that block, and that includes the author of this repository. A proof contains only the hash, never the
predictions, so it is published as soon as it is made.

A new proof is "pending" for the first few hours, until the calendar servers' Bitcoin transaction confirms.
It is then upgraded in place to a complete proof.

Each file starts with a random salt line. On a day with few predictions, the salt stops anyone from guessing
the contents and checking guesses against the hash.

## `ledger.json` fields

| field | meaning |
|---|---|
| `pred_date` | trading day the predictions were made for (after that day's close) |
| `n_predictions` | number of rows in the canonical file |
| `commitment` | SHA-256 of the canonical file, lowercase hex |
| `committed_at_utc` | when the commitment was recorded (UTC) |
| `model_version` | model version that produced the predictions |
| `reveal_date` | earliest planned reveal date: 12 weekdays (Monday-Friday, skipping announced holidays) after `pred_date`. The file is revealed only once 12 real sessions have passed and every outcome has settled, so the real date can be later. The 2026-11-04 entry was planned on the old Sunday-Thursday week (2026-11-22); its 12th session was 2026-11-27 |
| `late` | always `false`: a day not committed before the next session opened is never added here; it goes to `missed.json` |

## `missed.json` fields

| field | meaning |
|---|---|
| `pred_date` | a NEPSE trading day, on or after the start of the record, for which no commitment was published before the next session opened |
| `reason` | `not committed in time` |

`missed.json` only grows. A day listed there can never appear in `ledger.json`.

## `reveals.json` fields

A day is revealed once the 12th NEPSE session after `pred_date` has closed and every prediction in its file
has a final outcome (settled, or unsettleable because the stock did not trade). The file in `revealed/` is
the exact sealed file, byte for byte.

| field | meaning |
|---|---|
| `pred_date` | the revealed day |
| `sha256` | SHA-256 of `revealed/<pred_date>.csv`; equals that day's `commitment` in `ledger.json` |
| `embargo_end_session` | the 12th NEPSE session after `pred_date` |
| `revealed_at_utc` | when the file was published |

`reveals.json` only grows, and a revealed file is never changed. `ledger.json` is never edited when a day is revealed.

## Canonical file format

- UTF-8, `\n` line endings, final newline.
- Line 1: `salt:` followed by 64 lowercase hex characters.
- Line 2: `Symbol,Pred_Date,Expected_Alpha,Alpha_Signal,Stock_Condition,Regime,Model_Version`.
- Then one row per prediction, sorted by Symbol. Dates are `YYYY-MM-DD`; Expected_Alpha has exactly 6 decimals.
- A field containing a comma is wrapped in double quotes, e.g. `"overbought, at 52W high"`.

## Verify a revealed day

Windows PowerShell:

```powershell
(Get-FileHash -Algorithm SHA256 .\revealed\2026-11-04.csv).Hash.ToLower()
```

macOS / Linux:

```sh
sha256sum revealed/2026-11-04.csv
```

The result must equal that day's `commitment` in `ledger.json`.

Then check **when** it existed:

- **In a browser:** open https://opentimestamps.org, drop `revealed/<pred_date>.csv` and
  `proofs/<pred_date>.ots` on the page, and read the Bitcoin block time it attests.
- **On the command line:** `ots verify proofs/<pred_date>.ots -f revealed/<pred_date>.csv`, using any
  OpenTimestamps client.

The attested time must come before the next NEPSE session after `pred_date`. Note that the block time is an
upper bound; the stamp was made at or before it. A proof is checked against Bitcoin, not against this
repository, so it remains valid even if this repository were edited.

Even before a day is revealed, anyone can confirm what its proof commits to. `ots info proofs/<pred_date>.ots`
prints the file hash, which equals that day's `commitment`.

`test-stamp/` holds one stamp of a meaningless random file. It was made to test the setup and is not a prediction.

Do not open and re-save a revealed file in Excel or any editor before hashing it. Any change, even to line
endings, changes the hash.

## Disclaimer

This repository publishes the historical record of a statistical model for research and educational
purposes. It is not investment advice or a recommendation to buy or sell any security.
