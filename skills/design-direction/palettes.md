# Palettes

Starting points for the colour of a direction in step 3, not the direction
itself. The hex values were read by eye from a palette cheatsheet image, so they
are close, not exact. Adjust them freely.

## How to use them

- **Choose the palette after step 2.** Pick it for the tone and the field's
  words, never because of its name. If none fits, leave the list and say so.
- **The three directions do not need three palettes.** They differ in kind
  (table, board, timeline). Two directions can share a palette.
- **A palette is a hue family, not a token set.** Map it onto the tokens in
  `design.template.md`. Neutrals (`--bg`, `--surface`, `--line`) usually come
  from its lightest colour or from plain greys. `--accent` is one of its
  mid-tones. Status pairs come from the field: red for an error even in a
  green palette.
- **Contrast is computed, not assumed.** The last two columns give the darkest
  colour on the lightest one (WCAG ratio). They also say whether body text
  passes 4.5:1 inside the palette ("yes"), passes only on white ("on white"),
  or needs an ink colour from outside the palette ("no"). Most of the
  mid-tones are fills and accents, not text.
- **Dark mode is a separate set of choices.** Use the darkest colour or a
  near-black tinted toward it as `--bg`, and check every pair again.
- Several of these are close to the generic looks named at the top of
  `SKILL.md`: cream with terracotta, near-black with one bright colour, purple
  going to blue. If you choose one of those, give the reason, as for any other
  choice.

| # | Name | Character | Colours | Darkest on lightest | Body text |
|---|------|-----------|---------|---------------------|-----------|
| 01 | Moonlight | cool, muted, calm | `#A9BCC9` `#EDE6D6` `#7B93A8` `#22395A` | `#22395A` on `#EDE6D6` 9.4:1 | yes |
| 02 | Autumn Breeze | warm, earthy | `#A9481E` `#DE9E73` `#E8C39B` `#5E6B45` | `#A9481E` on `#E8C39B` 3.5:1 | on white |
| 03 | Rose Garden | romantic, deep | `#6A1F35` `#B5566E` `#D88C95` `#5C6B4C` | `#6A1F35` on `#D88C95` 4.4:1 | on white |
| 04 | Ocean Haze | fresh, soft, coastal | `#9CC7B8` `#B9D6C3` `#F2E8CF` `#1F3253` | `#1F3253` on `#F2E8CF` 10.5:1 | yes |
| 05 | Sunset Drive | warm gradient, bold | `#EF7F45` `#F2926E` `#F2B6A8` `#A65E7B` `#3A1D33` | `#3A1D33` on `#F2B6A8` 8.6:1 | yes |
| 06 | Forest Path | natural, muted olive | `#6B7340` `#9DA167` `#C7C08E` `#F1E6D0` | `#6B7340` on `#F1E6D0` 4.1:1 | on white |
| 07 | Lavender Fields | soft, floral | `#9A8DC0` `#9C6CC0` `#D4B3E2` `#9DAE7E` | `#9C6CC0` on `#D4B3E2` 2.1:1 | no |
| 08 | Midnight Sky | cool, deep blue | `#173A63` `#2B7BA8` `#263C7A` `#8A8BC8` | `#173A63` on `#8A8BC8` 3.6:1 | on white |
| 09 | Citrus Squeeze | bright, energetic | `#F2B23A` `#EC7428` `#E8665A` `#A9BE55` | `#E8665A` on `#F2B23A` 1.7:1 | no |
| 10 | Dusty Bloom | muted pink, gentle | `#A6545E` `#C9768B` `#E39CA4` `#F1C9B8` | `#A6545E` on `#F1C9B8` 3.4:1 | on white |
| 11 | Arctic Glow | icy, cool | `#A9C8DC` `#D2E2EA` `#A8A6BF` `#233A5E` | `#233A5E` on `#D2E2EA` 8.6:1 | yes |
| 12 | Caramel Swirl | warm brown, cosy | `#B9692A` `#CD9A6E` `#F0D7B8` `#573620` | `#573620` on `#F0D7B8` 7.7:1 | yes |
| 13 | Jade Serenity | deep green, calm | `#1F3A2A` `#2F5139` `#8FA67E` `#F3E3C2` | `#1F3A2A` on `#F3E3C2` 9.8:1 | yes |
| 14 | Tropical Paradise | saturated, playful | `#0F6F72` `#2BA3A6` `#EB6E4B` `#F3B53D` | `#0F6F72` on `#F3B53D` 3.2:1 | on white |
| 15 | Vintage Rose | deep red to blush | `#7A1A28` `#B8586A` `#CD8794` `#EFC9B5` | `#7A1A28` on `#EFC9B5` 6.8:1 | yes |
| 16 | Navy & Gold | formal, high contrast | `#13243A` `#1A2C45` `#E7A93A` `#F2E6CC` | `#13243A` on `#F2E6CC` 12.7:1 | yes |
| 17 | Peachy Mood | soft, warm, light | `#F2A07A` `#EE7F67` `#F3B18E` `#BFD6B3` | `#EE7F67` on `#BFD6B3` 1.7:1 | no |
| 18 | Galaxy Vibes | cool purple, dreamy | `#29295E` `#6E4296` `#E4A3C4` `#D9D4CF` | `#29295E` on `#D9D4CF` 9.1:1 | yes |
| 19 | Sage Harmony | earthy, neutral | `#7E8A62` `#B97D54` `#D2AE88` `#ECDCC1` | `#7E8A62` on `#ECDCC1` 2.7:1 | no |
| 20 | Ocean Depths | teal, calm, deep | `#0F4D55` `#2A7D86` `#9CCFC3` `#F3EBD8` | `#0F4D55` on `#F3EBD8` 8.0:1 | yes |
| 21 | Blush Crush | pastel, soft | `#F2B9AE` `#F5C9B9` `#A698AE` `#F1DCC4` | `#A698AE` on `#F1DCC4` 2.0:1 | no |
| 22 | Golden Fields | warm amber to rust | `#E8A132` `#E38B2C` `#D4691F` `#8E4A1C` | `#8E4A1C` on `#E8A132` 3.0:1 | on white |
| 23 | Emerald Dream | rich green | `#2C7058` `#8DC4A9` `#5DA39A` `#0E4F48` | `#0E4F48` on `#8DC4A9` 4.8:1 | yes |
| 24 | Papaya Punch | loud, tropical | `#F07A3C` `#EB5F4E` `#F3BC3D` `#BFC655` | `#EB5F4E` on `#F3BC3D` 1.9:1 | no |
| 25 | Plum Elegance | deep plum, refined | `#5E1840` `#8C4B7F` `#B86E94` `#EFC6B6` | `#5E1840` on `#EFC6B6` 8.0:1 | yes |
| 26 | Scandi Chic | neutral, quiet | `#6F6E6E` `#A59A8F` `#CDB59A` `#F2E7D5` | `#6F6E6E` on `#F2E7D5` 4.2:1 | on white |
| 27 | Retro Vibes | teal and orange, 70s | `#2E7F7A` `#EE7A2F` `#F0C589` `#E3A13E` | `#2E7F7A` on `#F0C589` 2.9:1 | on white |
| 28 | Berry Smoothie | deep berry | `#8E1747` `#A81F55` `#D47A8B` `#6B1C35` | `#6B1C35` on `#D47A8B` 3.8:1 | on white |
| 29 | Skyline | cool, corporate | `#7EA6D3` `#4D6FA6` `#73859A` `#BFC2C4` | `#4D6FA6` on `#BFC2C4` 2.8:1 | on white |
| 30 | Warm & Cozy | warm, rustic | `#A94F22` `#CF7A33` `#C08A5A` `#F1D6B4` | `#A94F22` on `#F1D6B4` 3.9:1 | on white |
| 31 | Mint Fresh | fresh green | `#4F7F70` `#92C3B1` `#CBE8DA` `#17463D` | `#17463D` on `#CBE8DA` 8.1:1 | yes |
| 32 | Desert Sunset | dusty terracotta | `#B67F58` `#E29B73` `#B26A5F` `#2E2A3B` | `#2E2A3B` on `#E29B73` 6.1:1 | yes |
| 33 | Night Garden | dark green with lilac | `#183D33` `#24524D` `#8F6FAE` `#F2C9B3` | `#183D33` on `#F2C9B3` 7.9:1 | yes |
| 34 | Lemon Meringue | pastel yellow and mint | `#F5D36B` `#F8E3A1` `#A9CDAE` `#8FBFA2` | `#8FBFA2` on `#F8E3A1` 1.6:1 | no |
| 35 | Boho Soul | rust and teal | `#9A4523` `#B4614D` `#3E7380` `#EDC68E` | `#9A4523` on `#EDC68E` 4.0:1 | on white |
| 36 | Monochrome | greyscale | `#0C0C0C` `#3E3E3E` `#8E8B88` `#EDE8E0` | `#0C0C0C` on `#EDE8E0` 16.0:1 | yes |
| 37 | Spring Blossom | fresh, light | `#9BAE3E` `#BFC762` `#F5DE96` `#E3899A` | `#E3899A` on `#F5DE96` 1.9:1 | no |
| 38 | Indigo Nights | dark, cool | `#172344` `#1F2F5B` `#44568A` `#6B6B97` | `#172344` on `#6B6B97` 3.1:1 | on white |
| 39 | Coral Reef | coral and teal | `#E9544A` `#F2A389` `#84C7B4` `#0C6C70` | `#0C6C70` on `#84C7B4` 3.2:1 | on white |
| 40 | Fall Harvest | dark autumn | `#6A2410` `#B4561E` `#D99528` `#7E6E1E` | `#6A2410` on `#D99528` 4.4:1 | on white |
| 41 | French Coast | blue, cream, yellow | `#2C5A9B` `#7FA9DD` `#F3E8D3` `#E8B03C` | `#2C5A9B` on `#F3E8D3` 5.7:1 | yes |
| 42 | Chocolate Indulge | dark brown to cream | `#2E1C14` `#5C3221` `#A76A40` `#F0D7BC` | `#2E1C14` on `#F0D7BC` 11.7:1 | yes |
| 43 | Wildflower | multicolour, lively | `#C43C6E` `#B87AC4` `#F2BE45` `#8A9A63` | `#C43C6E` on `#F2BE45` 2.9:1 | on white |
| 44 | Spearmint | green, natural | `#5C8A62` `#A8C9A4` `#F3E8C8` `#1C3A24` | `#1C3A24` on `#F3E8C8` 10.2:1 | yes |
| 45 | Twilight Haze | purple to orange | `#5E3A6B` `#9A5A8F` `#CE7686` `#EB7E3A` | `#5E3A6B` on `#EB7E3A` 3.3:1 | on white |
| 46 | Blue Lagoon | blue to cream | `#2C5A98` `#6C9BD2` `#B4D3E6` `#F3E7CF` | `#2C5A98` on `#F3E7CF` 5.7:1 | yes |
| 47 | Earthy Tones | olive and brown | `#4F4A2C` `#8B4A22` `#B2703E` `#F1D6B6` | `#4F4A2C` on `#F1D6B6` 6.4:1 | yes |
| 48 | Candy Land | pastel, playful | `#E98AB6` `#B98AD6` `#83CDB9` `#F3DC7D` | `#B98AD6` on `#F3DC7D` 2.0:1 | no |
| 49 | Jade Garden | green, botanical | `#1C5B4B` `#3B7A61` `#A7C29A` `#D7DCB8` | `#1C5B4B` on `#D7DCB8` 5.6:1 | yes |
| 50 | Sea Breeze | aqua, sand | `#7FC2B5` `#BDE0D1` `#D7C4A3` `#1E6A6E` | `#1E6A6E` on `#BDE0D1` 4.4:1 | on white |
