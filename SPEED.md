# What was done to make these games load faster

Produced by Jack Orville Rose Jr

Every page in this repo was loaded and timed. The slow ones were profiled, and the slowest start-up steps were rewritten. The numbered lists below say what was changed in each one. Levels, rules, sounds and pictures are meant to be the same as before.

**How it was timed.** The original page and the patched page were opened one after the other in Chrome with an empty profile, over a stand-in for GitHub Pages held to 100 Mbit a second and 30 ms, on a slow two-core computer with no graphics card. "Ready" is when the first screen is up and answers. Each figure is one visit, and two visits to the same page can differ by a tenth, so a small change either way means nothing. That computer cannot show what is gained from more processor cores or from a graphics driver that builds shaders side by side.

**Later visits.** What a game has downloaded is kept on the computer, so it starts without asking the site for each file again, and it also starts without a connection. A new publish clears it.

**If you build a game again** from its source folder, run `node speed/repatch.mjs ../JORJ1989F04/games/the-game` from the JORJ1989F10 repo afterwards. It puts the three.js patches back.

| Game | Ready before | Ready now | Changes |
|---|---:|---:|---:|
| A Walk in the Woods | 4.2 s | 3.7 s | 13 |
| Bronze Hill Clans | 5.1 s | 3.8 s | 14 |
| Desert Drift Remastered | 6.7 s | 5.5 s | 10 |
| EmulatorJS | 0.3 s | 0.2 s | 4 |
| Fretboard | 0.4 s | 0.4 s | 2 |
| Gorge Nurse | 5.1 s | 2.4 s | 11 |
| Gran’s Study Time | 0.4 s | 0.3 s | 3 |
| Lantern Row | 4.6 s | 4.3 s | 14 |
| Lock and Barrel | 8.2 s | 6.8 s | 11 |
| Monsoon Orchid | not measured | not measured | 11 |
| Music Toolkit | 0.9 s | 0.7 s | 2 |
| OffCourseRally | 0.9 s | 0.8 s | 9 |
| Olly Olly Oxen Free | 5.3 s | 4.0 s | 14 |
| Pew!-Pew! | 0.5 s | 0.5 s | 2 |
| Pew!-Pew! Remastered | 3.2 s | 2.6 s | 11 |
| Plush Valley | 0.3 s | 0.3 s | 3 |
| Recipe Book | 0.4 s | 0.3 s | 3 |
| Site Ready | 0.3 s | 0.2 s | 4 |
| Street Illegal Rally | 1.4 s | 1.3 s | 13 |
| The Quiet Crown | 4.8 s | 4.7 s | 11 |
| Threadbare | 0.3 s | 0.3 s | 4 |
| TurfWarRally | 1.9 s | 2.0 s | 10 |
| Wild | 2.0 s | 2.0 s | 13 |
| Wild & Wonderful! | 2.7 s | 2.8 s | 13 |

## A Walk in the Woods
`games/walk-in-the-woods/`

1. Sorting furniture into rooms no longer rebuilds the list of rooms for every single piece (hundreds of buildings are laid out at the start).
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Laptops with two graphics chips are asked for the faster one.
5. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
6. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
7. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
8. 1 code file is asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
9. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
10. 3 typeface files are fetched with the page, so words do not appear late.
11. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
12. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
13. Pointing at Play in the library starts its downloads before you click.

## Bronze Hill Clans
`games/bronze-hill-clans/`

1. Words show at once in a stand-in typeface and change over when the game’s own arrives, instead of staying invisible.
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 19 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
7. 4 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
8. 36 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
9. 4 typeface files are fetched with the page, so words do not appear late.
10. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
11. Its libraries were shipped with every comment and space. They are now squeezed, which saves 18 KB of download.
12. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
13. 1 PNG picture is packed tighter with not one pixel changed, which saves 15 KB.
14. Pointing at Play in the library starts its downloads before you click.

## Desert Drift Remastered
`games/desert-drift-4k/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. 22 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
6. 26 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
7. 4 typeface files are fetched with the page, so words do not appear late.
8. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
9. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
10. Pointing at Play in the library starts its downloads before you click.

## EmulatorJS
`games/emulatorjs/`

1. 3 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
2. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
3. 2 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
4. Pointing at Play in the library starts its downloads before you click.

## Fretboard
`games/fretboard/`

1. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
2. Pointing at Play in the library starts its downloads before you click.

## Gorge Nurse
`games/gorge-nurse/`

1. Words show at once in a stand-in typeface and change over when the game’s own arrives, instead of staying invisible.
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 3 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
7. 44 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
8. 3 typeface files are fetched with the page, so words do not appear late.
9. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
10. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
11. Pointing at Play in the library starts its downloads before you click.

## Gran’s Study Time
`games/gran-study/`

1. 3 typeface files are fetched with the page, so words do not appear late.
2. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
3. Pointing at Play in the library starts its downloads before you click.

## Lantern Row
`games/lantern-row/`

1. Cobble, brick and timber pictures: the noise behind them wraps with one rounding step instead of two slow remainders (same picture).
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
7. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
8. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
9. 10 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
10. 3 typeface files are fetched with the page, so words do not appear late.
11. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
12. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
13. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
14. Pointing at Play in the library starts its downloads before you click.

## Lock and Barrel
`games/lock-and-barrel/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. 3 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
6. 33 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
7. 3 typeface files are fetched with the page, so words do not appear late.
8. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
9. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
10. 1 PNG picture is packed tighter with not one pixel changed, which saves 24 KB.
11. Pointing at Play in the library starts its downloads before you click.

## Monsoon Orchid
`games/monsoon-orchid/`

1. Words show at once in a stand-in typeface and change over when the game’s own arrives, instead of staying invisible.
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 8 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
7. 109 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
8. 3 typeface files are fetched with the page, so words do not appear late.
9. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
10. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
11. Pointing at Play in the library starts its downloads before you click.

## Music Toolkit
`games/music-toolkit/`

1. 8 typeface files are fetched with the page, so words do not appear late.
2. Pointing at Play in the library starts its downloads before you click.

## OffCourseRally
`games/off-course-rally/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
6. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
7. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
8. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
9. Pointing at Play in the library starts its downloads before you click.

## Olly Olly Oxen Free
`games/oxen-free/`

1. The seekers’ bodies are worked out only near the skin: empty air and solid inside are skipped four steps at a time (same shape).
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
7. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
8. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
9. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
10. 4 typeface files are fetched with the page, so words do not appear late.
11. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
12. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
13. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
14. Pointing at Play in the library starts its downloads before you click.

## Pew!-Pew!
`games/pew-pew/`

1. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
2. Pointing at Play in the library starts its downloads before you click.

## Pew!-Pew! Remastered
`games/pew-pew-4k/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. 21 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
6. 11 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
7. 2 typeface files are fetched with the page, so words do not appear late.
8. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
9. 2 PNG pictures are packed tighter with not one pixel changed, which saves 153 KB.
10. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
11. Pointing at Play in the library starts its downloads before you click.

## Plush Valley
`games/plush-valley/`

1. 5 typeface files are fetched with the page, so words do not appear late.
2. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
3. Pointing at Play in the library starts its downloads before you click.

## Recipe Book
`games/recipe-book/`

1. 6 typeface files are fetched with the page, so words do not appear late.
2. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
3. Pointing at Play in the library starts its downloads before you click.

## Site Ready
`games/site-ready/`

1. 3 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
2. 2 typeface files are fetched with the page, so words do not appear late.
3. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
4. Pointing at Play in the library starts its downloads before you click.

## Street Illegal Rally
`games/street-illegal-rally/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
6. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
7. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
8. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
9. 2 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
10. 3 typeface files are fetched with the page, so words do not appear late.
11. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
12. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
13. Pointing at Play in the library starts its downloads before you click.

## The Quiet Crown
`games/the-quiet-crown/`

1. Words show at once in a stand-in typeface and change over when the game’s own arrives, instead of staying invisible.
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 5 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
7. 78 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
8. 3 typeface files are fetched with the page, so words do not appear late.
9. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
10. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
11. Pointing at Play in the library starts its downloads before you click.

## Threadbare
`games/threadbare/`

1. 3 typeface files are fetched with the page, so words do not appear late.
2. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
3. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
4. Pointing at Play in the library starts its downloads before you click.

## TurfWarRally
`games/turf-war-rally/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
6. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
7. 1 typeface file is fetched with the page, so words do not appear late.
8. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
9. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
10. Pointing at Play in the library starts its downloads before you click.

## Wild
`games/wild/`

1. Animals are sculpted only near the skin: empty air and solid inside are skipped four steps at a time (same shape).
2. Words show at once in a stand-in typeface and change over when the game’s own arrives, instead of staying invisible.
3. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
4. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
5. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
6. Laptops with two graphics chips are asked for the faster one.
7. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
8. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
9. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
10. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
11. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
12. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
13. Pointing at Play in the library starts its downloads before you click.

## Wild & Wonderful!
`games/wild-and-wonderful/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
6. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
7. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
8. 2 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
9. 3 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
10. 1 typeface file is fetched with the page, so words do not appear late.
11. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
12. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
13. Pointing at Play in the library starts its downloads before you click.
