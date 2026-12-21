# BUN® — Specialty Coffee (fictional portfolio piece)

A scroll-driven brand site for **BUN**, an entirely fictional specialty-coffee
brand invented for Mohamed's portfolio: name, founding story (Zamalek, 2016),
products, origins and prices are all made up. No real orders are taken.

## The experience

One continuous scroll journey in three pinned scenes, modelled on the
reference reel (Enkis Web Studio, POUR/PLAY) and pushed further:

1. **GRIND** — cream scene, giant typography, beans rain into the grinder
   hopper while the grinder vibrates and turns with the scroll.
2. **Cross-section bean stream** — as you keep scrolling, the grinder exits
   upward and the pour scene rises from below; ground coffee keeps falling
   out of the grinder, crosses the section boundary, and lands in the dripper,
   where a pile accumulates. One connected motion, driven by scroll.
3. **POUR** — dark reddish-brown scene, kettle tilts, an animated water
   stream pours, steam rises, and the coffee level in the carafe climbs.
4. **Liquid wave** — a coffee wave morphs across the screen into **SIP**:
   a floating ceramic mug with steam and orbiting origin/flavor/score cards.

Then a working demo shop (add to bag, quantities, totals) and the fictional
brand story. Responsive on desktop, tablet and mobile; respects
`prefers-reduced-motion`.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

Plain HTML/CSS/JS, no build step. Images in `assets/` were AI-generated for
this piece. Zero Flow credits were used; all motion is scroll-scrubbed
canvas/DOM animation.
