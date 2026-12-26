<div align="center">

# Clay Jungle

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge.svg)](https://themes.omarchy.org/themes/clay-jungle)

</div>

A playful, dark Omarchy theme inspired by stop-motion claymation and tropical rainforest wildlife. Built on matte charcoal with vibrant clay syntax colors, a 7-color rainbow active window border, and 12 original 4K wallpapers.

Companion biome edition: [Clay Woods](https://github.com/salmun-nister/omarchy-clay-woods-theme).

## Preview

![Clay Jungle on a live Omarchy desktop](preview.png)

## Install

The installer clones this repository into `~/.config/omarchy/themes/clay-jungle`, replacing any existing copy of that name, and switches to it immediately. Save local changes first.

```bash
omarchy theme install https://github.com/salmun-nister/omarchy-clay-jungle-theme
```

Then switch between the 12 included wallpapers with:

```bash
omarchy theme bg next
```

To return to a previously installed theme, run `omarchy theme set <theme-name>`.

*Tested on Omarchy 4.6.3.*

## The palette

![Clay Jungle core palette card: exact swatches from colors.toml with roles, names, hex values, and keys](screenshots/palette.png)

| Role | Name | Hex | `colors.toml` key |
|---|---|---|---|
| Deepest canvas | Studio Shadow | `#101415` | `darker_background` |
| Sidebars / panes | Shaded River Slate | `#161B1D` | `dark_background` |
| Base canvas / terminal | Toucan Feather Charcoal | `#1E2426` | `background` |
| Raised surface | Lit Slate Boulder | `#293134` | `lighter_background` |
| Selection fill | Deep Lagoon Teal | `#1E6B66` | `selection` |
| Comments / dim text | Misty Stone | `#9BA8AB` | `dark_foreground` |
| Primary text / cursor | Chalk Clay Ivory | `#F5F7F2` | `foreground` |
| Active accent | Toucan Tangerine | `#FF944D` | `accent`, `orange` |
| Errors / alerts | Hibiscus Clay | `#FF7066` | `red` |
| Warnings / constants | Beak Sunburst | `#FFD561` | `yellow` |
| Strings / success | Canopy Leaf | `#8CE36E` | `green` |
| Types / mist | Lagoon Swirl | `#5EE0D4` | `cyan` |
| Functions / info | Toucan Toe Blue | `#75BDFF` | `blue` |
| Keywords / blossoms | Heliconia Berry | `#F58AB8` | `magenta` |
| Active window border | 7-Stop Clay Rainbow (`45deg`) | `#FF6B61` → `#F282B2` | `hyprland_active_border` |

## Wallpapers

![Contact sheet of all 12 Clay Jungle wallpapers, labeled by filename (not a desktop screenshot)](screenshots/wallpapers.jpg)

*Labeled contact sheet of the 12 delivered wallpapers (11 jungle scenes plus 1 holiday bonus); not a desktop screenshot. Every image in `backgrounds/` is a 3840 × 2160 (16:9) 4K sRGB WebP.*

| # | Wallpaper | Scene |
|---|---|---|
| 01 | [Sloth Hangout](backgrounds/01-sloth-hangout.webp) | A grinning three-toed clay sloth hanging from a mossy branch against soft forest bokeh and a distant misty waterfall |
| 02 | [Toucan Lookout](backgrounds/02-toucan-lookout.webp) | A matte-black clay keel-billed toucan with layered tangerine, sunburst, and lime beak and chunky cobalt toes perched on a mossy twig |
| 03 | [Raindrop Frog](backgrounds/03-raindrop-frog.webp) | A plump matte-green clay tree frog with ruby eyes and bright tangerine toes inspecting a single hanging raindrop at the tip of a wet monstera leaf |
| 04 | [Howler Chorus](backgrounds/04-howler-chorus.webp) | A joyful family of four sculpted brown clay howler monkeys on a thick mossy branch beneath a hazy distant volcano |
| 05 | [Jaguar Siesta](backgrounds/05-jaguar-siesta.webp) | A chunky golden-ochre clay jaguar cub with hand-pressed dark spots sprawled lazily along a sunlit canopy branch |
| 06 | [Cloud Quetzal](backgrounds/06-cloud-quetzal.webp) | A fluffy emerald-and-crimson clay quetzal with long twin sculpted tail ribbons perched in misty cloud-forest bokeh |
| 07 | [Coati Curiosity](backgrounds/07-coati-curiosity.webp) | A ringed-tail clay coati standing on a mossy fallen log, stretching its snout up toward a hanging orange-and-yellow heliconia bloom |
| 08 | [Tapir Wonder](backgrounds/08-tapir-wonder.webp) | A chubby striped clay baby tapir standing ankle-deep in a quiet jungle stream, gazing in wonder at a hovering blue morpho butterfly |
| 09 | [Macaw Snuggle](backgrounds/09-macaw-snuggle.webp) | Two chunky clay scarlet macaws huddled cheek-to-cheek on a mossy limb, crimson, yellow, and cobalt feathers glowing against dark canopy shadows |
| 10 | [Iguana Bask](backgrounds/10-iguana-bask.webp) | A tactile scaly clay green iguana basking on a moss-tufted river boulder overlooking calm dark-teal lagoon water |
| 11 | [Firefly Kinkajou](backgrounds/11-firefly-kinkajou.webp) | A golden-brown clay kinkajou peeking out of a mossy tree hollow to watch three glowing clay fireflies drift across a twilight jungle |
| 12 | [Sloth Christmas](backgrounds/12-sloth-christmas.webp) *(Bonus)* | The grinning clay sloth from *Sloth Hangout* sporting a hand-sculpted clay Santa hat |

## Credits

All wallpapers are original work created by Salmun-Nister using Nano Banana (Gemini) and upscaled with Upscayl.

Released under the [MIT License](LICENSE). Copyright (c) 2026 Salmun-Nister.
