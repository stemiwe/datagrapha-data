# datagrapha datasets

The data behind the animated charts on the [datagrapha YouTube channel](https://www.youtube.com/@datagrapha2183).
Each folder holds the cleaned data of one video, so you can build your own charts or check ours.

| Folder | What's in it | Video |
|---|---|---|
| [`reddit/`](reddit) | Posts and comments per month for the 329 biggest subreddits and Reddit as a whole (2008–2026), a list of ~3,700 subreddits with creation date and subscribers, early subscriber counts 2008–2012 from the Wayback Machine | [What is the biggest subreddit?](https://www.youtube.com/watch?v=YPa4dqQvsO0) |
| [`cities/`](cities) | Population of ~400 cities from the first towns to today, averaged over up to 9 sources per city and year, plus the source list and 85 history events | [Largest cities in history](https://www.youtube.com/watch?v=cukmeWXlupM) |
| [`games/`](games) | Cumulative sales curves of 180 best-selling video games (1971–2026), market split by platform, 78 milestones | [Best-selling video games](https://www.youtube.com/watch?v=9RVziW4n4Iw) |
| [`movies/`](movies) | Worldwide gross of ~580 top films (1939–2026) with release date and country, re-releases, Oscar winners in the main categories | [Box office and Oscars](https://www.youtube.com/watch?v=E3qisOs_pJY) |
| [`marathon/`](marathon) | Men's marathon world record progression since 1960 | [Marathon world records](https://www.youtube.com/watch?v=PXpCUP8dHFY) |
| [`moore/`](moore) | Transistor counts of ~415 CPUs and GPUs (1971–2026) with designer and process | [Moore's law](https://www.youtube.com/watch?v=nUGxeyUKcZA) |
| [`energy/`](energy) | 37 turning points of the world's energy history (the numbers themselves: Energy Institute via [Our World in Data](https://ourworldindata.org/grapher/primary-energy-source-bar)) | [What powers the world?](https://www.youtube.com/watch?v=CDmE1LX1798) |

## Notes and sources
- **reddit**: counts from [Arctic Shift](https://github.com/ArthurHeitmann/arctic_shift) (the Reddit archive that followed
  Pushshift); posts/comments are what the archive holds, removed and deleted items included. Subscribers: Reddit's
  about pages (2026) and archived [Wayback Machine](https://web.archive.org/) snapshots of reddit.com/reddits.
- **cities**: every source and how they're merged is in [`cities/sources.md`](cities/sources.md). Early figures are rough
  estimates; modern ones depend on where a source draws the city's edge.
- **games**: compiled by hand from publisher reports and Wikipedia's best-seller lists; points between published
  totals are our estimates (`points` = `year=million copies`). `groups` = platform, with switch dates
  (`arcade;1980.2=console`).
- **movies**: Wikipedia "<year> in film" lists, film infoboxes and Wikidata; grosses in US dollars, not adjusted for inflation.
- **marathon**, **moore**: Wikipedia (world record progression; "Transistor count").

## Licence
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (much of it builds on Wikipedia, which uses the same
licence). Please credit "datagrapha" with a link to this repository or the video. The sources keep their own terms.

Found an error or have a source we missed? Open an issue, or leave a comment under the video.
