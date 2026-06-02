# the-product-universe

**AI Driven Commerce Experiences** — a keynote deck for Crystallize's *The Product
Universe* event. Self-contained 16:9 (1920×1080) HTML slide deck, built on the
Crystallize design system.

## View it

It's a static page — no build step.

- Open `index.html` (redirects to the deck), or open
  `AI Driven Commerce Experiences.html` directly.
- Or serve the folder and visit `http://localhost:8000/`:

  ```sh
  python3 -m http.server 8000
  ```

Loading from `file://` works too, but a local server avoids browser quirks
around the React/Babel and Google-Fonts CDN loads.

## Controls

- **Navigate:** `←` / `→`, `PageUp` / `PageDown`, `Space`, `Home` / `End`,
  number keys, or the on-screen controls. Tap the left/right thirds on touch.
- **Speaker notes:** one short cue per slide, in the
  `#speaker-notes` JSON block, surfaced by the host's notes view.
- **Tweaks panel:** live controls for accent color, dark/light mode, and type
  scale (bottom-right, in edit mode).
- **Export to PDF:** the browser's Print → Save as PDF produces one page per
  slide.

## Structure (17 slides)

1. Cover — title + kinetic word-swap subtitle
2. "No excuse for mediocre" — the professor quote
3. AI is on both sides of your store (seller / shopper)
4. The CMO question — infographic stats (placeholders pending real sources)
5. What's actually new — newly possible, not just faster
6. Live demo intro
7–11. Demo storyboard: Trigger → Produce → Structure → Distribute → Kicker
12. "Together — you crafted it"
13. The quiet inversion (old order vs new order)
14. Already happening — anonymized proof anecdotes
15. How not to waste it — five working principles
16. Close — "No excuse for mediocre"
17. Find me — CTA (Ruy Ramos)

## Files

```
index.html                          ← entry point (redirects to the deck)
AI Driven Commerce Experiences.html ← the deck (slides + styles + scripts)
deck-stage.js                       ← <deck-stage> web component: scaling, nav, notes, print
tweaks-panel.jsx                    ← live Tweaks control surface (React, loaded via Babel)
assets/
  crystallize-tokens.css            ← Crystallize color + type tokens
  crystallize-symbol.svg            ← crystal mark (favicon / logo)
  crystallize-wordmark.svg          ← wordmark
  illo-seller-craft.png             ← "seller side" illustration (slide 3)
  illo-shopper-discover.png         ← "shopper side" illustration (slide 3)
```

## Known placeholders

- Slide 4 stats (`73%`, `8×`) are marked `tbd` pending real, citable sources.
- Slide 17 uses an "RR" initials block in place of a speaker photo.
- Sample brand is **ACME** throughout the demo storyboard.

Edit slide copy directly in the HTML — each text element is its own leaf node,
so headings and paragraphs can be retyped in place.
