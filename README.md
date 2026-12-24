# rtp-changelog

The dated record of the RTP that licensed online casinos state on their own public game pages, as read by SlotAudit (https://slotaudit.com/casinos). One file per country and casino. Each new reading is one commit, and its diff shows exactly which stated figure changed.

**Stated by the casino, not measured.** Every figure here is what a casino printed on a public game page, read by SlotAudit without an account, at least twice, with the date it was read. It is not a measurement of what a game pays.

So far no later reading has differed from an earlier one, so the history shows no changed figure yet: a change appears only when a later reading differs from the one before.

## Where it comes from

Source: https://slotaudit.com/casinos, country by country and casino by casino, with a picture of each page as it was read. The same figures, beside the highest version the slot's studio lists, are in the monitor at https://slotaudit.com/casinos/monitor (also as https://slotaudit.com/data/v1/casino-figures.json and the feed https://slotaudit.com/feeds/rtp-changes.xml).

## A file

`data/<country>/<casino domain>.json`, here the first figure of `data/netherlands/betmgm.nl.json`:

```json
{
  "casino": "BetMGM",
  "domain": "betmgm.nl",
  "country": "netherlands",
  "country_name": "Netherlands",
  "regulator": "Kansspelautoriteit",
  "licence_holder": "21 Heads Up Limited",
  "figure_kind": "stated by the casino, not measured",
  "source": "https://slotaudit.com/casinos",
  "figures": [
    {
      "slot_slug": "big-bass-bonanza",
      "slot": "Big Bass Bonanza",
      "studio": "Pragmatic Play",
      "stated_rtp": 92.05,
      "stated_as_printed": "Min. uitkeringspercentage (RTP) 92.05% · Max. uitkeringspercentage (RTP) 92.05% · MGM MILLIONS: Ja",
      "read_on": "2026-12-16",
      "read_times": [
        "2026-12-16T00:36:03.890Z",
        "2026-12-19T13:01:34.099Z"
      ],
      "page_sha256": "4446243b995f96e84e2b2b5583d378db162fb128037c215303d4d3cffe0b4a93",
      "own_jackpot": "MGM MILLIONS",
      "casino_page": "https://www.betmgm.nl/casino/slots/big-bass-bonanza",
      "archived_copy": null
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `casino`, `domain`, `licence_holder` | the brand, its address and the licence holder named in the regulator's register |
| `country`, `country_name`, `regulator` | the market of the licence |
| `slot_slug`, `slot`, `studio` | the slot (its page is `https://slotaudit.com/games/<slot_slug>`) and the studio that makes it |
| `stated_rtp` | the RTP the casino states, in percent |
| `stated_as_printed` | the words on the page, as printed |
| `read_on` | the reading date slotaudit.com gives with the figure |
| `read_times` | the times of the readings behind the figure (ISO 8601), where recorded |
| `page_sha256` | sha256 of the page's HTML at the last reading, where recorded |
| `own_jackpot` | the casino's own jackpot, where the game page shows one; the page does not say whether it is inside the percentage |
| `casino_page`, `archived_copy` | the page that was read and, where made, an archived copy of it |

Files are written in a fixed order with fixed formatting, so a file changes only when what the casino states, or the date of its reading, changes.

## Reading the history

- `git log --stat` lists the readings; each commit message names the figures that changed, were added or are no longer listed.
- `git log -p data/netherlands/betmgm.nl.json` shows one casino's record over time.
- A commit in which only `read_on` moves means the page was read again and still states the same figure.

## What it is not

- Not a measurement of what any game pays, and not the figure in a game's own help screen, which is the one that counts for a player.
- Not a sample of a whole market: only casinos whose public pages show a figure without an account, readable from where SlotAudit reads (the Netherlands).
- Not a reason: a page states a version; it does not say why the casino chose it.
- No score and no ranking of casinos.

## How it is kept

After each publication of casino figures on slotaudit.com, a script in SlotAudit's own repository rewrites every file here from the published figures and makes one commit. Nothing is edited by hand. Corrections: https://slotaudit.com/corrections

## Related

- [slotaudit-data](https://github.com/slotaudit/slotaudit-data): every counted round of every study and the casino table (CC BY 4.0)
- [slotaudit-mcp](https://github.com/slotaudit/slotaudit-mcp): a read-only MCP server over the same data
- [slotauditr](https://github.com/slotaudit/slotauditr): an R package to load the rounds and replay them as sessions
- [open-rtp-spec](https://github.com/slotaudit/open-rtp-spec): a draft format in which a casino could publish the RTP version it runs

All of them come from https://slotaudit.com, organisation https://github.com/slotaudit. The counted rounds and summary.csv are also on Kaggle: https://www.kaggle.com/datasets/matzekarajanov/slotaudit-counted-slot-rounds.

SlotAudit counts slot rounds in the studios' free demos and publishes every counted round as open data. Run by Matze Karajanov. No casino or studio pays for a number.

## Licence

CC BY 4.0 (`LICENSE`). Credit "SlotAudit, https://slotaudit.com/casinos" and say the figures are stated by the casinos, not measured.

## How to cite

SlotAudit, *rtp-changelog: the RTP licensed online casinos state*, https://github.com/slotaudit/rtp-changelog, with the date or commit you used. For one figure, link the casino's page on https://slotaudit.com/casinos and say the figure is stated by the casino, not measured. The same figures as one table, with a DOI: SlotAudit data, `casinos/stated-rtp.csv`, https://doi.org/10.5281/zenodo.25420147 (every version); the data brief on the figures read from 16 to 19 December 2026: https://doi.org/10.5281/zenodo.25420936. `CITATION.cff` has the details.
