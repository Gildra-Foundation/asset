# WowArcana artwork

Frames, panels, buttons, ornaments and scenes made for [wowarcana.com](https://wowarcana.com). React components that wear them: [Gildra-Foundation/components](https://github.com/Gildra-Foundation/components).

![Frames](preview.webp)

| Folder | Files | What it holds |
| --- | --- | --- |
| [`frames/raids`](frames/raids) | 7 | Picture frames of the Midnight raids |
| [`frames/raids-square`](frames/raids-square) | 5 | The first set of raid frames |
| [`frames/dungeons`](frames/dungeons) | 8 | Map frames of the Mythic+ dungeons |
| [`frames/forever`](frames/forever) | 28 | Map frames of the Forever dungeons |
| [`frames/forever-maps`](frames/forever-maps) | 28 | Sculpted frames for the Forever maps |
| [`frames/icons`](frames/icons) | 6 | Small square frames for icons |
| [`panels/sections`](panels/sections) | 6 | Nine-slice panels of the site's sections |
| [`panels/dungeons`](panels/dungeons) | 8 | Nine-slice panels of the dungeons |
| [`panels/raids`](panels/raids) | 7 | Nine-slice panels of the raids |
| [`buttons/sections`](buttons/sections) | 6 | Nine-slice buttons of the site's sections |
| [`buttons/dungeons`](buttons/dungeons) | 8 | Nine-slice buttons of the dungeons |
| [`buttons/raids`](buttons/raids) | 7 | Nine-slice buttons of the raids |
| [`ornaments/dungeons`](ornaments/dungeons) | 8 | Corner ornaments of the dungeons |
| [`ornaments/raids`](ornaments/raids) | 9 | Corner ornaments of the raids |
| [`ornaments/forever`](ornaments/forever) | 1 | Pine branch of the Forever pages |
| [`timers`](timers) | 8 | Hourglasses of the Mythic+ timers |
| [`medallions/dungeons`](medallions/dungeons) | 8 | Pull markers of the Mythic+ maps |
| [`frames/abilities`](frames/abilities) | 8 | Square frames of the ability icons |
| [`medallions/forever`](medallions/forever) | 28 | Pull markers of the Forever maps |
| [`crests/forever`](crests/forever) | 28 | Enamel crests of the Forever dungeons |
| [`characters/login`](characters/login) | 5 | Frost set of the sign-in page |
| [`characters/roster`](characters/roster) | 4 | Frost set of the character list |
| [`characters/icons`](characters/icons) | 4 | Frost icons |
| [`characters/unlocks`](characters/unlocks) | 3 | Scenes of the equipment, talents and combat tabs |
| [`planner`](planner) | 4 | Voidspire set of the raid planner |
| [`planner/icons`](planner/icons) | 7 | Icons of the raid planner |
| [`home`](home) | 2 | Panel and button of the home page |
| [`scenes/hubs`](scenes/hubs) | 6 | Backgrounds of the Mythic+, raid and auction pages |
| [`scenes/raids`](scenes/raids) | 2 | Backgrounds of the raid pages |
| [`scenes/forever`](scenes/forever) | 32 | Scenes of the Forever dungeons and raids |
| [`book`](book) | 11 | Materials of the character book, full size |
| [`brand`](brand) | 6 | Logo, seal and helmet of WowArcana |

`manifest.json` lists the size and SHA-256 of every file.

## Use

- One thin frame on the main block of a page. Rows, tables, filters and buttons stay plain.
- A picture frame keeps its proportions: `object-fit: contain`, with the picture under its opening.
- Panels and buttons are nine-slice: `border-image` with the same slice on every size, corners never stretched.

## Origin

The files are generated illustrations made for the site, except the logo in `brand`, which belongs to WowArcana. Artwork of World of Warcraft (icons, maps, portraits, interface textures, loading screens), pictures of guide sites and fonts are not here. World of Warcraft and its names belong to Blizzard Entertainment; this project is not affiliated with it.

The folder is rebuilt from the site's repository. Changes made here by hand are overwritten.
