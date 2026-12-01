# Google Ads search terms review

Give your assistant a Google Ads search terms export. Your assistant flags searches that look off-target and gives a reason for each proposed exclusion. It suggests negative keywords with match types and checks them for literal conflicts with protected searches and supplied keywords. You decide what to add in Google Ads.

## Example

**Example (made-up plumbing account, October):** about $140 of $1,420.50 (9.9%) goes to 4 searches you can exclude, for example two job searches covered by one phrase negative `"jobs"`. The checker rejected the phrase negative `"free"` because it matched the keyword `"free estimate"` and the converting search `free estimate plumber`. The vague search "pipe help" is left for you to judge. See the [example export](tests/example-made-up-account.csv).

The 8 searches are below; five of the export's nine columns and its three total lines are left out:

| Search term | Keyword | Cost (USD) | Conversions |
| --- | --- | ---: | ---: |
| emergency plumber near me | [emergency plumber] | 1,200.50 | 2 |
| plumber jobs | [emergency plumber] | 60.00 | 0 |
| apprentice plumber jobs | [emergency plumber] | 30.00 | 0 |
| free plumbing video | [emergency plumber] | 35.00 | 0 |
| free estimate plumber | "free estimate" | 50.00 | 1.5 |
| pipe help | [emergency plumber] | 10.00 | 0 |
| sample river plumbing | [local plumber] | 20.00 | 0 |
| diy drain repair | [drain service] | 15.00 | 0 |

The labels and the proposed negatives come from our bundled [test plan](tests/example-review.json), which includes proposals the checker should reject. The result, shortened from the checker's output:

```
Off-target: 4 searches, $140.00 of $1,420.50 (9.9%)

Passed the checks:
  "jobs"                 phrase  covers 2 searches  $90.00
  [free plumbing video]  exact                      $35.00
  [diy drain repair]     exact                      $15.00

Rejected:
  "free"                    would block the keyword "free estimate" and a converting search
  [free estimate plumber]   would block a converting search
  [local plumber]           is one of your keywords

For you to judge: pipe help
```

To reproduce it, run this from the repository folder:

```
python skills/google-ads-search-terms-review/scripts/conflicts.py tests/example-made-up-account.csv tests/example-review.json --row-type 13=summary --row-type 14=summary --row-type 15=summary
```

## Install (3 steps)

1. Download this repository (`git clone https://github.com/Pipeyield/google-ads-search-terms-review`, or **Code → Download ZIP**). Copy the `skills/google-ads-search-terms-review/` folder into `.claude/skills/` (this project) or `~/.claude/skills/` (all projects). Other assistants that read skills: import the same folder and keep `SKILL.md`, `references/` and `scripts/` together.
2. In Google Ads, open **Campaigns → Insights and reports → Search terms**. Choose a date range, such as the last 90 days, and download a CSV or Excel `.xlsx` file.
3. Attach or paste the report and ask your assistant to review it. In Claude Code, you can also run `/google-ads-search-terms-review`. Tell it what you sell and where.

For a checked review, use an assistant that can run Python 3.10+ on your computer. The bundled scripts use only Python's standard library and have no upload step. Run them on local copies, because opening a file on a mapped drive can contact a network share. The skill requires no Pipeyield account or sign-in and does not connect to your Google Ads account. Your assistant's provider processes the export under its own data terms. Python 3.10+ must be on the path for the commands shown here, or your assistant can use the interpreter’s full path. If local Python cannot run, quote available searches in source order under **Unchecked** for manual review. Give no intent labels, totals or negative keywords.

## What it can't tell

The review uses your export, your keyword and keep lists, and the business details you provide. It cannot identify individual customers or inspect live bids, budgets, change history, or unreported searches. The assistant can misread a search. Check high-spend rows before you exclude them.

## Known limits

Check the result against your export. These are the cases we know of where it can be wrong, mostly **without a warning**. The exact conditions are in [docs/known-limits.md](docs/known-limits.md).

**A negative that blocks a search you want to keep can be approved when:**
- you listed one form of a word but not its singular, plural or synonym: the check compares literal words;
- invisible characters change how words split and also hide a search operator such as `site:` or a minus;
- in Arabic, matching needs both leaving out a mark such as a hamza and another word order;
- another invisible character, or a look-alike such as a letter from another alphabet, hides a keep or keyword;
- in Excel, the search or keyword is shown through a number format (shown as `00010`, read as `10`), carries phonetic guides, is a `TRUE`/`FALSE` cell or is stored with `_xHHHH_` escapes;
- the search's only conversion figure is negative: it protects a search only when `Conversions` or `All conv.` is above zero;
- in Excel, a confirmed total line has a formula keyword whose saved result is out of date;
- in Excel, the file names non-standard internal parts, so the scripts read other text or sheets than Excel shows.

**Searches and spend can be read wrong when:**
- a total line uses wording the scripts don't recognize, or has an invisible character inside "Total", so it is counted as a search;
- an Excel file has phonetic guides on a figure, `TRUE`/`FALSE` costs, a grouped thousand saved as text (`01.234` is read as 1.234), an out-of-date formula in a header, error cells such as `#N/A`, or non-standard internal file names; hidden and filtered-out rows are counted too;
- a text report mixes decimal marks or encodings (or isn't saved as UTF-8, or as UTF-16 with a byte order mark), has a line holding only `Search term` above a tab- or semicolon-separated header, has a quoting error that lets another separator pick a lower header, or has a field over 131,072 characters, which can drop a record.

In the whole-word check, ASCII plus signs, and forms the script turns into them, can split off what follows. A negative can therefore be approved and earn spend credit for what follows, such as `17` on `C++17 jobs`. A negative counts as covering a search only when whole words match. For this, a vowel mark, accent mark or joiner stays inside its word, as in Hindi or Tamil; another invisible character does not split one; and, between two letters or digits, neither does a run of apostrophes and their look-alikes, such marks and joiners, and punctuation or symbols outside ASCII, such as the Catalan middle dot. A word that holds one may therefore earn no spend credit. A very small share or 30-day figure can show as zero.

**Currency can be wrong or unchecked:** in Excel, number formats from a non-standard styles file or a cell's base style, conditional formatting, the format of a cost saved as text, or a symbol in only one section of a format (or one that only reserves space) are not read as Excel shows them. Any three-letter code that fits the cost symbol is accepted. The currency of a `Total` or `Total:` summary line is not checked in a text report. In Excel, it is not compared with the searches' currency.

**Dates:** a date range in a wording the scripts don't know, such as non-English month names, can go unnoticed. Blank cells at the end of a line above the header, such as trailing commas, can stop its date range from being used as the report window. Dates on a confirmed total line other than `Total` or `Total:` count toward a window taken from the row dates. In Excel's 1900 date system, day numbers 1 to 60 are read one day early.

**Also:**
- Report headings must be in English.
- Without an `All conv.` column, no negative is approved until you add it, or are told what is missed and accept it. A conversion recorded only there then protects nothing.
- The checker can leave an exact negative in the paste list that a phrase negative already covers ([issue #1](https://github.com/Pipeyield/google-ads-search-terms-review/issues/1)). Leave it out when you paste.
- The path checks don't detect a mapped network drive or a network folder mounted on Linux or macOS, and don't protect against another program changing a link during a run. Use local copies.
- Large or unusual files stop the run: over 25 MB or 200,000 rows, among other [limits](docs/known-limits.md).
- Tested only on Windows with Python 3.10, with made-up data and small hand-built Excel workbooks, none saved by Excel or downloaded from Google Ads.

Pipeyield offers a free web review. https://pipeyield.com/review?utm_source=github&utm_content=skill
