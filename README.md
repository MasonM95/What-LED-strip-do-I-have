# What LED strip do I have?

A single-page tool that tells you which LED strip you have. You answer short questions about the strip in front of you. You get the strip type, the voltage, and a realistic plan to power and control it.

No build step and no server. Open `index.html` in a browser.

## Use it

1. Open `index.html`.
2. Count the pads or wires at the end of the strip.
3. Answer the questions. Choose "Not sure" when you do not know.
4. Type your own numbers in the calculator. Nothing is asked as a fixed choice.
5. Open the guides, the checklist and the shopping list when you are ready to buy.

The tool also works from a phone. The layout is one column.

## What it identifies

| Pads | Type | Usual voltage |
| --- | --- | --- |
| 2 | Single colour | 5 V, 12 V or 24 V |
| 3 | Dual white (CCT) or 3-wire pixel | 12 V / 24 V (CCT), 5 V (pixel) |
| 4 | RGB, or pixel with clock or backup data | 12 V (RGB), 5 V / 12 V (pixel) |
| 5 | RGBW | 12 V or 24 V |
| 6 | RGB + CCT | 12 V or 24 V |

Pixel chips it names: WS2812B, SK6812, WS2811, WS2813, WS2815, APA102 and SK9822.

For a 3-pad 5 V pixel strip, one question asks how the white works, with four answers: one white chip, two white chips (warm and cool), no white chip, or not sure.

- One white chip or two turn the guess to SK6812, the RGBW chip.
- No white chip turns it to WS2812B, with a note that mixed white looks a little tinted and is dimmer.
- Two white chips add a note: the software needs two white channels, such as WLED set to RGBWW.
- "Not sure" changes nothing, and the answer is treated as colour only.

## What the result contains

- Strip type, pads, voltage and control at a glance.
- What you have, what you can do, what you will need.
- **Plan your build:** the calculator, the presets, the voltage drop, the wiring diagram, and copy buttons for the plan and the link.
- **Parts you may need:** the calculator turns its own numbers into a parts list (supply, fuse, wire, connectors, controller, safety parts), with search links.
- **Three build tiers:** bare minimum, recommended, and other ways.
- **Guides:** WLED setup (including two runs on one board), a FastLED sketch, and a comparison table.
- **Checklist:** tick boxes for the build, ready to print.
- **Shopping list:** the parts, why each one matters, and search links.
- **What do you already own?:** tick the parts you have. The shopping list marks them, and two copy buttons make a full list (owned parts crossed out) or a plain to-buy list.
- Voltage, with a re-check panel when the answer is unknown.
- Connector notes for USB-A, USB-C, barrel jack, JST-SM, clips and bare pads.
- Warnings, including conflicting answers.
- "How we worked it out", "To be more sure" and the markings worth looking for.
- Inverted-signal check for common-anode and common-cathode strips.
- Copy summary, print styles, light and dark theme.

## Calculator

There are no measurement questions. The calculator has text boxes only:

| Input | Default | Use |
| --- | --- | --- |
| Length in metres | 5 | The lit part of the strip |
| LEDs per metre | 60 | From the listing, or count 10 cm |
| Feed cable in metres | 1 | The wire from the supply to the strip |
| Wire size | Pick for me | 22 to 10 AWG, or let the page choose |
| TV size in inches | 55 | Only shown when you pick the TV preset |

Formulas:

- `watts = LEDs x watts per LED x brightness factor`
- `amps = watts / supply voltage`
- `supply = the first common size at or above 1.2 x amps`
- `fuse = the first size at or above 1.25 x amps`
- `power feeds = one per 5 A at 5 V, one per 8 A at 12 V and 24 V`

Watts per LED at full white:

| Type | W per LED |
| --- | --- |
| Single colour (5050) | 0.2 |
| RGB (5050) | 0.24 |
| RGBW | 0.3 |
| RGB + CCT | 0.35 |
| Dual white | 0.2 |
| WS2812B | 0.3 |
| SK6812 RGBW | 0.4 |
| WS2811 | 0.24 |
| WS2813 | 0.3 |
| WS2815 | 0.3 |
| APA102 | 0.3 |

Brightness cases: full white 100%, bright colours 60%, dim scene 30%.

## Voltage drop

The page estimates the drop in the feed cable. It is a real copper calculation, not a rule of thumb:

- Copper resistivity: `0.0175 ohm mm2 per metre` at room temperature.
- Copper area by AWG: 22 = 0.326, 20 = 0.518, 18 = 0.823, 16 = 1.31, 14 = 2.08, 12 = 3.31, 10 = 5.26 mm2.
- `resistance = 0.0175 x (2 x cable length) / area`
- `drop = amps x resistance`
- `percent = drop / supply voltage x 100`

The result shows the volts lost, the percent, and a verdict: 3% or less is fine, up to 6% is usable, more is too much. If the drop is above 3%, the page names the wire that would fix it, or says that even 10 AWG is not enough at that current.

"Pick for me" chooses the thinnest wire that carries `1.25 x amps` and keeps the drop at or below 3%.

The drop covers the feed cable only. The copper track inside the strip adds more over a long strip. The page says so.

## Parts suggestion

Below the voltage drop, the page lists the parts the current numbers point to. The list is built from the same numbers, so it changes as you type:

- Supply size in amps and watts, or two smaller supplies when the load is too big for one.
- Fuse rating, wire size, cable length and the number of power feeds.
- Level shifter, 470 ohm resistor and 1000 uF capacitor for pixel strips.
- A controller that matches the pads and the voltage.
- Connectors for the pad count.
- Thicker wire when the drop is over 3%.
- A higher-voltage strip when a 5 V run passes 10 A.

The list stops at eight items, with the most important first. Each item has an Amazon and a The Pi Hut search link. Printed pages hide the links.

## Presets

- **TV backlight:** uses the TV size. The strip length is the perimeter of a 16:9 screen, `2.7238 x diagonal`, in metres. A 55 inch TV gives about 1.5 m. The preset also sets 30 LEDs per metre, bright-colour brightness, and a 1.5 m cable.
- **Desk:** 1.5 m at 60 LEDs per metre.
- **Shelf:** 1 m at 60 LEDs per metre.

The TV size box only appears when you pick the TV preset. Changing the size then updates the length. The box also states the length before you apply it.

## Wiring diagram

The diagram is generated from your numbers. It shows:

- The controller and the power supply.
- The positive wire with the fuse and its amp rating.
- The data wire with the 470 ohm resistor (pixel strips only).
- The ground wire, shared by everything.
- The power injection points, with dashes for the extra feeds.

It redraws when the length, density, wire or brightness changes.

The questions also use small diagrams: one shows pads and plug pins, and one shows the cut marks with the LEDs between them.

## Share and save

- **Copy link:** puts your answers and your calculator numbers in the page address after the `#`, then copies it. The link opens the same result and the same numbers on another device.
- **Copy plan:** copies a plain text plan: type, confidence, pads, voltage, length, power, supply, fuse, wire, feeds and voltage drop.
- **Copy summary:** copies a one-line summary.
- **Title:** click the page title at any time to start again. The saved state in the address is cleared too.
- **Checklist:** tick boxes for the build. **Print** opens every section first, so the whole plan and the boxes print.

The link only carries data, not code. The page checks every value and strips `<`, `>`, `&`, `"` and `'` before it uses a value from a link.

## Owned parts

The shopping list has a dropdown above it, "What do you already own?". It has one tick box per part, and the list follows the strip type: standard strips have no level shifter box.

- A ticked part is struck through in the list, has no shop links, and gets the note "You have this".
- The shopping list heading shows how many parts are left to buy.
- The ticks are saved in the share link, so a reload or another device keeps them.
- The page keeps only known part keys from a link. Other keys are dropped.

Two copy buttons sit under the list. Each has a tooltip that explains it:

- **Copy full list:** writes rich text and plain text to the clipboard. Owned parts are crossed out in the rich text and marked `[have]` in the plain text. A paste into a document keeps the strikethrough.
- **Copy to-buy list:** writes plain text with the parts you still need. If every part is ticked, it says "Nothing left to buy".

If the browser cannot write rich text, the full list copy falls back to plain text.

The tick box dropdown does not print. The printed shopping list shows owned parts crossed out, with the count in the heading.

## Print

Every section has a small tick box at its far right. Hover the box for a tooltip that says what the section adds. An unticked section stays on screen but does not print. The unfolded parts (WLED, FastLED, the tool table, the checklist and the shopping list) have their box in the summary line.

The sections are: strip result, what you have, what you can do, what you will need, voltage, connector, heads up, answers do not agree, inverted signals, how we worked it out, to be more sure, markings worth looking for, good news, plan your build, voltage drop, parts you may need, wiring diagram, three ways to build it, set up WLED, use FastLED, the tool table, checklist, shopping list.

Most sections start ticked. The build tiers and the three guide sections start unticked, to keep the sheet short.

Three quick choices sit above the buttons: **Everything**, **Short plan** and **Checklist only**. Short plan is the default set. Checklist only leaves just the checklist ticked.

The page uses the browser print window, so **Save as PDF**, the browser menu and Ctrl+P all work. The `beforeprint` event opens every folded section, and `afterprint` folds back only the ones it opened. A box adds or removes the `print-off` class on its section, and print styles hide that class.

Your ticks are saved in this browser, so they survive a reload. They also go into the link from **Copy link**, so a shared link opens with the same ticks. A link wins over the saved ticks, so a tick you change on a link page also rewrites the address bar. That keeps your ticks after a reload, and the URL you copy stays correct.

Page counts from a real Chrome print (headless Chrome 158, `page.pdf` with the page's own CSS page size): A4 gives 6 pages for Everything, 3 for Short plan and 1 for Checklist only. US Letter gives 7, 4 and 1.

Breaks are checked on those PDFs. A heading never ends a page, the stat boxes under "Plan your build" never split, and each folded panel (WLED, FastLED, the tool table, the checklist, the shopping list) stays whole. That last rule leaves white space at the foot of some US Letter pages, because a panel moves to the next page instead of splitting.

Print settings:

- 12 mm top and bottom margins, 10 mm at the sides, and 9.5 pt text with tight line spacing.
- Tick boxes print as empty squares, so you can tick them by hand.
- The subtitle under the title, the progress bar, the tick panel under "What do you already own?" and the boxes beside the headings do not print.
- The tick boxes under "What do you already own?" do not print. The shopping list keeps the crossed-out items and the "to buy" count.
- Buttons, the theme switch, the calculator inputs, the quick choices, the search links and the share-link note do not print.
- Cards, facts, tiers, list items, the code block and the diagram try to stay on one page.
- The code block prints as black text on white, and its long lines wrap.

A dark theme does not carry into print: the page switches to black on white by itself.

## Two runs on one board

One ESP32 has many output pins, so one board can drive two strips. In WLED, add a second output with its own GPIO, LED count and start index. Each run needs its own data wire. The runs share the ground and the supply. Add both currents together when you size the supply. The WLED guide explains it.

## Build tiers

- **Bare minimum:** strip, power supply, and a board or the original controller. It works, but the far end can dim and the data can glitch.
- **Recommended:** add a level shifter, a data resistor, a capacitor, a fuse, power feeds at both ends, an aluminium channel, and 20% supply headroom.
- **Other ways:** ready-made WLED controllers, ESPHome for Home Assistant, FastLED for your own code, 12 V or 24 V strips for long runs, and COB strips for smooth light with no dots.

## Affiliate links and local Amazon sites

The page picks an Amazon site from the browser language: UK, DE, FR, IT, ES, NL, CA, AU, SE, PL and JP. A visitor outside the US gets a local Amazon search, with a local tag if you set one. Everyone else gets `amazon` from the config.

Edit the `AFF` object near the top of the script:

```js
var AFF={
  tag:'mytag-20',
  amazon:'www.amazon.com',
  markets:{
    GB:{host:'www.amazon.co.uk',tag:'mytag21-21'},
    ...
  }
};
```

- `tag` is your default Associates tag.
- `markets[XX].tag` is the tag for that marketplace. Leave it empty for plain links there.
- When a tag is set, the page adds `rel="sponsored"` and shows a short disclosure line.
- Links are search links, so they do not break when a product changes.
- Change the shops in `amazonURL()` and `pihutURL()`.

Amazon OneLink does more than this: it uses the visitor's IP and converts links automatically. It needs your Associates approval and the OneLink script on the page. This page does not load that script. The language rule above works without it; add OneLink if you want the full version.

Check the rules of your affiliate program before you publish the page.

## Accuracy and limits

The tool reads physical clues. It does not measure the strip.

- A pad count gives the family, not the exact model.
- Voltage from cut-mark spacing is a hint. A printed label or an adapter label is better.
- Power figures use a worst-case value per LED. Real strips often draw less.
- The fuse, feed count and wire sizes are hobby rules of thumb, not a safety certificate.
- The voltage drop uses copper resistance at about 20 degrees C. It ignores connectors and the strip itself.
- The TV length is the full perimeter. Most kits use four separate runs, and you may want a small gap at the corners.
- Chip names are often missing. The tool says when the answer is a guess.
- Mains-voltage strips are out of scope. The result warns the user and stops.

## Edit it

All content is in `index.html`. There is no dependency and no build.

- `CH` holds the pixel chip data. `TY` holds the standard strip types.
- `VT` holds the voltage text. `CN` holds the connector text.
- `Q` holds the questions. Each entry is `{id, when, t, h, o, pads, fig}`. An option is `opt(label, hint, handler, showIf)` or `num(label, hint, handler)`.
- `WPL` and `CHW` hold the watts per LED. `RHO` and `AREA` hold the copper data.
- `CALC` holds the calculator state: cable, wire, brightness and TV size.
- `AFF` holds the affiliate tags and the Amazon markets.
- `FASTLED_CODE` holds the sketch.
- `tiers()` holds the build tiers. `wledSection()` and `fastledSection()` hold the guides.
- `wiringSVG()` draws the diagram. `pinsFig()` and `cutFig()` draw the question pictures.
- `checklist()` holds the 12 steps.
- `shopSection()` holds the shopping list. Add or remove an entry in `parts`.
- `shareURL()` and `restore()` handle the link. `planText()` handles "Copy plan".
- `score()` holds the confidence rules. Change the thresholds `88` and `68` to make it stricter or looser.
- `more()` and `inv()` build the tips and the inverted-signal section.

To add a question, add an entry to `Q` with a unique `id` and a `when()` that is true only when the question applies. Call `ev()` in the handler to add a line to "How we worked it out", and use `setV()` to record a voltage.

## Accessibility

- Buttons are real `button` elements, with visible focus rings and 44 to 48 px minimum height.
- The result area is a live region.
- After each answer, focus moves to the new heading.
- Colour is never the only signal. Tags also have a dot and a label.
- The calculator uses labelled number inputs, a labelled select and a labelled brightness group.
- The wiring diagram has a text description in its `aria-label`.
- Sections use `details` and `summary`, so they work with a keyboard and a screen reader.
- The page follows `prefers-reduced-motion` and `prefers-color-scheme`, and it has a theme button that saves the choice.

## Files

- `index.html` — the whole app.
- `README.md` — this file.
- `CHANGELOG.md` — what changed, newest first.
- `reddit-post.md` — a draft post about the changes, with a section for new readers.

## Fonts

The page loads Bricolage Grotesque and Figtree from Google Fonts. Without a connection it falls back to the system font and keeps working.
