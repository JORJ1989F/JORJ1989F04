# JORJ1989F04

Part of [JORJ-DOS](https://jorj1989f.github.io/JORJ1989F/). The games and apps are spread over JORJ1989F01 to JORJ1989F09 so that each repo stays under 1 GB. The front door, the library and the instruction books are in [JORJ1989F](https://github.com/JORJ1989F/JORJ1989F).

Produced by Jack Orville Rose Jr

How each game was made to load faster: [SPEED.md](SPEED.md)

This repo holds 24 games and apps, about 851 MB in all.

| Title | Folder | Extra files |
| --- | --- | --- |
| A Walk in the Woods | `games/walk-in-the-woods/` |  |
| Bronze Hill Clans | `games/bronze-hill-clans/` |  |
| Desert Drift Remastered | `games/desert-drift-4k/` |  |
| EmulatorJS | `games/emulatorjs/` | `game-data` branch |
| Fretboard | `games/fretboard/` |  |
| Gorge Nurse | `games/gorge-nurse/` |  |
| Gran’s Study Time | `games/gran-study/` |  |
| Lantern Row | `games/lantern-row/` |  |
| Lock and Barrel | `games/lock-and-barrel/` |  |
| Monsoon Orchid | `games/monsoon-orchid/` |  |
| Music Toolkit | `games/music-toolkit/` |  |
| OffCourseRally | `games/off-course-rally/` |  |
| Olly Olly Oxen Free | `games/oxen-free/` |  |
| Pew!-Pew! | `games/pew-pew/` |  |
| Pew!-Pew! Remastered | `games/pew-pew-4k/` |  |
| Plush Valley | `games/plush-valley/` |  |
| QMS | `games/qms/` |  |
| Recipe Book | `games/recipe-book/` |  |
| Site Ready | `games/site-ready/` |  |
| Street Illegal Rally | `games/street-illegal-rally/` |  |
| The Quiet Crown | `games/the-quiet-crown/` |  |
| Threadbare | `games/threadbare/` | `game-data` branch |
| TurfWarRally | `games/turf-war-rally/` |  |
| Wild | `games/wild/` |  |
| Wild & Wonderful! | `games/wild-and-wonderful/` |  |

## Good to know

- Every game here loads `games/shared/gamekit.js` first. It adds the pause menu (the small button on the edge of the screen, F1, or hold Start), the sound and graphics settings, the iPhone and iPad controls, and the PIN pad that opens every level. What the PIN opens is in each game's own code (`window.GK_ALL`) and in `games/shared/unlocks.js`.
- `games/shared/` is code that games here share. The other repos have their own copy of `games/shared/`, so a change there has to be made in each one.
- The `game-data` branch holds the big maps, music, books and models. Games fetch them as they need them. Do not delete it.
- Some games load files from a neighbour in this repo, so move them together: see the front door's README.
- Buttons that say "Back to DOS" open `index.html` here, which passes people on to the front door.
