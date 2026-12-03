A common question within the mixed martial arts world is who is the greatest fighter of all time? I wanted to offer a solution to solve that. I first devised a web scraper that scrapes ufcstats.com. This would leave me with every result in UFC history, starting with the first ever fight between Gordon Gordeau and Taylor Wily, and currently ending with the most recent of Sean O'Malley and Merab Dvalishvili. I then took the data to create an elo engine ranking system in python. The code follows how normal chess elo engines work, following the common elo formula.

This repository contains all code for the project, as well as the csv files from webscraping, and then the final list of the elo's starting with the highest. 

To find your favorite fighter go to the current_fighters_elo.csv (or fighter_peak_elo.csv) file and you can search!

Youtube Video Link:
https://www.youtube.com/watch?v=PLwhzlyjEgU

## fighters.json, for mcgrathtrading.com/ufc

`export_fighters_json.py` replays the same Elo as `UPDATEDufceloengine.py` (start 1000, K 40, K x1.15 for a KO/TKO or submission; draws and no contests change nothing) over a dated fight list, and writes every fighter's rating after each bout to one `fighters.json` (fighters with fewer than 3 bouts left out, kept under 1 MB). The site at mcgrathtrading.com/ufc reads it to chart a fighter and list the all-time, per-era and per-weight-class top tens.

Inputs: `data/ufcfights.csv` (the dated list in the shape `ufcstatswebscraper.py` writes, bouts through 2025-09-13) and, for weight classes, `data/weight_classes.csv` then `newufcfights.csv`. No pandas needed:

```bash
python3 export_fighters_json.py --out ../tommcgrath-personal-website/public/ufc/fighters.json
```

To refresh: run `ufcstatswebscraper.py`, move its `ufcfights.csv` to `data/ufcfights.csv`, run the exporter as above, and open a PR on the site.

Tests (they run `UPDATEDufceloengine.py` itself on a six-bout fixture and check the exporter lands on the same ratings):

```bash
uv run --with pytest --with "pandas<3" pytest -q
```


## Where the engine scripts' input CSVs come from

Both engine scripts read a CSV that is not in the repo any more. Each is the scraper's output (`ufcstatswebscraper.py` writes `ufcfights.csv`, newest bout first) saved under another name, and each was deleted from the repo once its results were committed:

| Script | Reads | What it was | Get it back |
|---|---|---|---|
| `ufceloengine.py` | `ufcfights10_26_24.csv` | the scrape of 26 Oct 2024 (through UFC 308), deleted in 99b431b | `git show 99b431b^:ufcfights10_26_24.csv > ufcfights10_26_24.csv` |
| `UPDATEDufceloengine.py` | `ufcfights_update.csv` | an earlier scrape (through UFC 306), deleted in 7cb63a3 | `git show 7cb63a3^:ufcfights_update.csv > ufcfights_update.csv` |

For current results, use the newest scrape instead: `data/ufcfights.csv` (through 2025-09-13) has the same columns plus `event_date`, which the engine ignores, so `cp data/ufcfights.csv ufcfights_update.csv` and run `UPDATEDufceloengine.py` (the tests run it the same way on a fixture). `glickoRatings/glickoEloSystem.py` reads `ufcfights.csv` from its own folder, which is in the repo. The scripts write their outputs (`*_elo.csv`) into the folder they are run from.
