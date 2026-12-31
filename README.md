# Where the anime ends in the manga

Finished a season and want to keep reading? This dataset says which chapter or volume comes next.

It covers **86 anime seasons and films from 51 series**, as CSV and JSON. Each row links to the page its end point comes from and carries MyAnimeList IDs, so you can join it to other anime data.

| Series | Season | Next chapter | Next volume |
|---|---|---|---|
| Solo Leveling | Season 2: Arise from the Shadow | 111 | 8 |
| Chainsaw Man | Chainsaw Man – The Movie: Reze Arc | 53 | 7 |
| Black Clover | Season 2 (episodes 171–183) | 333 | 33 |
| Frieren: Beyond Journey's End | Season 1 | 61 | 7 |
| Spy × Family | Season 3 | 88 | 13 |

## Files

- `data/anime-manga-endings.csv`
- `data/anime-manga-endings.json` (same rows; `mal_ids` is a list and empty values are `null`)

## Columns

| Column | Meaning |
|---|---|
| `series`, `season` | Series and season, film or story arc |
| `source_type` | `manga`, `manhwa` or `light novel`: what the chapter and volume numbers refer to |
| `mal_ids` | MyAnimeList anime IDs, separated by `;` in the CSV. One Piece arcs share one ID |
| `aired` | When it aired |
| `adapts`, `adapted_volumes` | The part of the source it covers |
| `status` | `continue`, `source_finished` (the anime reached the end of the main story) or `no_direct_continuation` (side stories, or a film or older series you don't continue from) |
| `next_chapter`, `next_volume` | Where to start reading. Empty when unknown or not applicable |
| `numbering` | Set when the numbers aren't plain chapters or volumes of the main series, such as Spy × Family missions |
| `has_note` | `yes` when there is a doubt or exception, such as sources disagreeing. The guide explains it |
| `source_url` | The page the end point comes from |
| `guide_url` | The full guide on Kitanime |
| `last_updated` | When that guide was last updated |
| `all_seasons_included` | `no` when some seasons of the series are missing here. Don't assume the last row is the latest season |

## Good to know

- Anime often skip, reorder or change scenes, so an end point can be a judgement call. 30 of the 86 rows have a note.
- When a season stops partway through a chapter, `next_chapter` is usually that same chapter, so nothing is missed.
- 28 series have seasons missing. We left out rows whose source site restricts AI training or whose rules we couldn't read. The [full list of guides](https://kitanime.com/anime-to-manga) is on Kitanime.
- Found a mistake? Open an issue with a link to a source.

## Licence and credit

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit example:

> Data: [Kitanime, where the anime ends in the manga](https://kitanime.com/anime-to-manga)

Kitanime makes this dataset. Its guides contain affiliate links; the dataset files don't.
