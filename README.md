# Hush

A small music puzzle game for the browser. The house will not be quiet, and you cannot turn anything off. Drag each noise across the window until it lands on the stars. Then the noises are a lullaby.

**Play: https://thanhtung18298.github.io/hush/** (turn the sound on)

- Eight nights, about 10 to 15 minutes.
- Mouse, touch or keyboard. Number keys choose a noise and arrow keys move it. On the last night, arrow keys choose a star and Enter hums it.
- One HTML file. No tracking, and no requests to any server after it loads. Your progress is saved only in your browser.
- Every sound is synthesised by the page while you play.

## How it was made

Made with Claude, an AI by Anthropic. Claude came up with the game and wrote the code, puzzles, words, drawings and tune. Thanh Tùng Bùi directed the project and play-tested it.

A small program split each melody into groups of notes, then checked that exactly one arrangement of the noises covers every star.

The typeface is Young Serif, under the SIL Open Font License (see `FONT-LICENSE.txt`).
