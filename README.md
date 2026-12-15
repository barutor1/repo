# sheets-icons

Icon and image assets for the "Sheets" and "Reactions" Google Sheets.
Every file is a PNG served through raw URLs, for example
`https://raw.githubusercontent.com/barutor1/sheets-icons/main/icons/mdi/palette.png`
inside `=IMAGE(...)`.

Only files that the spreadsheets reference are kept.

## Layout

| Folder | Contents | Files |
|---|---|---|
| `icons/mdi` | Material Design Icons used for types, categories and headers | 1101 |
| `icons/material` | Google Material icons | 109 |
| `icons/iconify` | Other Iconify icon sets | 36 |
| `icons/logos` | Brand, company, app, game series and franchise logos | 575 |
| `icons/favicons` | Website favicons (brands without a logo) | 928 |
| `icons/apps` | App icons | 76 |
| `icons/games` | Game and fangame covers, thumbnails and art | 1139 |
| `icons/games/bl` | Backloggd game covers (Series latest/top) | 446 |
| `icons/mods` | Minecraft, Garry's Mod and TF2 mod icons | 1733 |
| `icons/minecraft` | Minecraft dependency icons (Modrinth) | 241 |
| `icons/products` | Product photos (Wishlist, Tech, Inventory) | 1006 |
| `icons/projects` | School art and design projects (Work) | 8 |
| `icons/places` | Places (Notes) | 20 |
| `icons/media` | Song and media artwork (Media, Lyrics) | 22 |
| `icons/deltarune` | Deltarune assets | 4 |
| `icons/avatars` | Profile pictures (Steam, YouTube, GitHub, SoundCloud, mod authors) | 1788 |
| `icons/flags` | Country flags | 46 |
| `icons/colors` | Color swatches | 14 |
| `icons/misc` | Everything else | 37 |

All icons are square PNGs (at least 256 px, transparent padding, original proportions kept) so they render sharp and the same size with `=IMAGE(url,4,18,18)`.

## Naming

Lowercase, words separated by hyphens, named after what the image shows
(`five-nights-at-freddys.png`, `glass-cocktail.png`). Favicons are named by
their domain (`7-zip.org.png`).
