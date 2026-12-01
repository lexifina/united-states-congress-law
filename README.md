# Acts of Congress: law history in git

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: global-law reads this repository at `united-states/federal/statutes-at-large/`.

Acts of Congress: the Statutes at Large, public and private laws, as git history: 102,767 dated versions of 86,884 files from 1789-06-01 to 2026-11-10: session laws 86,884 files, 1789-2026.

| What | Files |
| --- | ---: |
| Session laws | 86,884 |

## Dates and authors

Each commit is one legal document version, dated (author date and `In-force:` trailer) by the day it took effect, with `In-force-basis:` saying where that date comes from and `Source:` naming the official page the text was copied from. Git cannot hold dates before 1970: earlier versions are committed on 1970-01-01 and `In-force:` holds the real day. Read the `In-force:` trailer, not the commit date.

## Source

The texts are copied from official publishers; for anything that matters, read the original. See REPRODUCE.md for how the record was made, and LICENSE for the terms.
