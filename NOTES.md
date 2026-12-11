# suzy & austin map

Places from @suzyandaustin's TikTok captions, on a map with a category filter.

- Videos read: 315 (315 newest TikToks (of 472)).
- Places: 182. Categories: Food 98, Sights 47, Shopping 29, Stays 8.
- Cities: Paris 85, Taipei 51, Japan 9, Taichung 7, Tainan 6, France 6, New Taipei 5, New York 3, Chiayi 3, Chiayi County 2.
- Pins: street level 102, exact 52, no pin 28.

## How it was made
1. Video list collected from the TikTok profile page (signed out).
2. Each video page downloaded; caption read from its embedded JSON.
3. Places taken from captions: addresses plus the shop name next to them; for captions that only list shop names, the name alone.
4. Pins from OpenStreetMap (Nominatim). "Exact" = house number matched; "street level" = right street; "found by name" = no address in the caption, pin came from searching the shop's name, so check it.
5. Category (Food, Shopping, Sights & activities, Stays) guessed from the name and caption words.

The same place in several videos is one entry, noted as "Also in N other videos".
