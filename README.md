# Snake Feast 🐍🍎⌨️

A typing game for kids who are just learning the keyboard. Steer your snake by touching the screen, **type the word above a fruit to eat it**, and **type the word above an angry snake to blast it**. Eat fruit to grow — but don't bite yourself!

Built for the poidh bounty **"Build a snake battle typing game for kids"**.

![Open Graph image](og-image.png)

## Features
- Starts extremely easy: single letters (F, J, D, K…) → every letter → 2-, 3-, 4-, 5-letter words → big words, and keeps going
- Boss snake at the end of every level (type several words to beat it)
- Glowing on-screen keyboard shows the next key; colours match fingers; bumps on F and J. Keys are tappable on tablets
- Touch / mouse / arrow keys steer the snake; the snake only goes where you steer it (it keeps going straight when you let go)
- Beginner friendly: wrong keys never cost hearts, correct letters push enemy snakes back, enemy speed adapts to how you play
- Power-ups (🧲 magnet, 🛡️ shield), golden star fruit, combos, 5 colourful themes, saved best score and progress
- Sound effects via WebAudio (no assets). Zero dependencies — a single `index.html`

## Run
Open `index.html` in a browser, or serve the folder (`python3 -m http.server`). Deploy anywhere static (GitHub Pages, Netlify…).
For social previews, serve `og-image.png` next to `index.html` and set the `og:image` / `twitter:image` meta tags to its absolute URL.

## Controls
Type letters · touch/mouse/arrow keys to steer · Backspace lets go of a word · Esc pauses

MIT licensed.
