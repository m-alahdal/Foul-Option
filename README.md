# Foul Option · فول أوبشن

An Egyptian street-food cooking game in a single HTML file — run your own foul & falafel cart, fry taameya to perfection, build sandwiches and plates to order, and keep the neighborhood customers happy.

**Design & development:** Mohamed Al-Ahdal (محمد الأهدل)

## Description

Foul Option is a fast-paced Arabic (RTL) browser game inspired by Egyptian street food culture. Customers line up at your cart with specific orders — bread or plate, which fillings, and which extras to leave out. Add the right ingredients, watch your frying oil, serve before patience runs out, and earn tips to upgrade your cart.

The whole game ships as one self-contained `index.html`: all art is drawn in code on Canvas, the interface is plain HTML/CSS, and all sounds are real embedded recordings — no frameworks, no build step, no network requests.

## Features

- 12 Egyptian ingredients: local bread, foul, taameya, potatoes, eggplant, tahini, salad, hot oil, lemon, cumin, chili and pickles
- Order matching: sandwiches or plates, extras, and "without" requests that must be removed
- Timing-based frying: raw, golden-perfect, or burnt — with live oil sizzle
- 5 customer personas with voiced reactions (order, thanks, anger, sighs) and patience meters
- 5 days with rising difficulty, time limits and daily revenue targets
- Tips based on how fast you serve
- 3 cart upgrades: bigger pan, more seats, better radio (clearer sound + bigger tips)
- Real recorded sound effects and one embedded Arabic track (an 82-second loop) with a radio-style filter
- Shutter-opening intro with its own recorded sound
- Works offline, on desktop and mobile, with mouse, touch or keyboard
- Arabic UI in Egyptian dialect

## How to Play

1. Open `index.html` in any modern browser (or host it on any static host).
2. Read the customer's speech bubble to see the exact order.
3. Add ingredients from the prep counter or the ingredient buttons below.
4. Fry taameya: press **Fry** (or **F**) to drop a batch, then take it out while the gauge is in the golden zone.
5. Serve with the **Serve** button, **Enter**, by clicking the customer, or by clicking the order bubble.
6. Between days, spend your earnings on upgrades in the shop.

**Keyboard shortcuts:** `1–9, 0, -, =` add ingredients · `F` fry / take · `Enter` serve · `Backspace/Delete` trash the tray · `Esc` pause.

## Tech

- Canvas 2D rendering with procedural SVG/vector art
- Web Audio API (decoded MP3 buffers, lazy loading, gain/filter processing)
- Embedded audio stored as base64 in `<script type="text/plain">` tags
- Zero dependencies, zero external requests, one file

## License

The game code, artwork and design (© 2026 Mohamed Al-Ahdal) are released under the **MIT License** — see [LICENSE](LICENSE).

Third-party audio is **not** covered by this license: the embedded song and recorded sound effects remain the property of their respective owners. If you plan to redistribute or use the game commercially, replace them with audio you have the rights to use.

## Credits

- Game design & development: **Mohamed Al-Ahdal**
- Music: Reza El Bahrawy — *Koktel Haz We Rawqan*
- Sound effects: recorded and trimmed from public sources

---

Made with ❤️ for Egyptian street food.
