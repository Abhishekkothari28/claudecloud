# 21 Questions

A yes-or-no guessing game in a single file. Open `index.html` in any browser. No install or server needed.

## Modes

- **You guess my word (1 player).** The computer secretly picks an animal, food, object, vehicle, place or something from nature. Type any yes/no question ("Does it have four legs?", "Is it bigger than a breadbox?") and it answers. Up to 3 hints: the category, then a strong clue, then the first letter and length.
- **I guess your word (1 player).** You think of something, and the computer asks questions and guesses. It picks whichever question splits the remaining possibilities most evenly. If you stump it, you can teach it the answer (saved in your browser).
- **Party mode (2 to 8 players, pass-and-play).** Each round one player types a secret word while the others look away. Then the others take turns asking, out loud or typed, and the thinker taps Yes / No / Sometimes / Don't know and sets how hot the guessers are. A correct guess scores 5 points plus 1 per question left. If nobody gets it, the thinker scores 15.

- **Online party (each player on their own phone).** One player creates a room and shares a 4-letter code; friends join from their own phones. Only the thinker's phone ever knows the secret: it checks guesses and answers hint requests automatically. Every phone gets the same cheers and confetti live. This mode runs only on the published claude.ai link, which provides the shared database. Each player must be signed in and allowed to edit the game's data (on a personal plan, invite them by email as an Editor).

## What makes it fun

- 21 marquee bulbs track your questions: green for yes, red for no, blue for sometimes.
- A closeness bar. In solo mode it measures how many possibilities your answers have ruled out. In party mode the thinker sets it.
- Confetti and cheers on every yes, on finding the category, and when you get warm, hot or close. Plus a reacting mascot and sound effects (toggle in the header).

# Pocket Party

Silly party games for one shared screen (laptop, TV browser or tablet). Open `games/index.html` to pick a game. Each game is one self-contained HTML file: no install, no server, works offline (fonts aside). Up to 4 players share a keyboard (WASD, arrows, IJKL, TFGH/numpad), and touch pads and gamepads also work.

| Game | Genre | Players | Characters |
|---|---|---|---|
| [Puff Rally](games/puff-rally/index.html) | Kart racing: drift turbo, items, 2 tracks | 1–4 (+CPU) | Racing clouds |
| [Pill Pop!](games/pill-pop/index.html) | Dodgeball: catch timing, dodge roll, power-ups | 1–4 (+CPU) | Capsules and tablets |
| [Odd Specs Out](games/odd-specs-out/index.html) | Word impostor: clues, vote, last-chance guess | 3–12, pass-and-play | Eyeglasses |
| [Wobble Delivery](games/wobble-delivery/index.html) | Co-op physics carry, 6 levels | 1–4 | Spoon, mug, toast, whisk carrying a jelly tower |
| [Sock Hunt](games/sock-hunt/index.html) | Seek and find, 10 rounds plus Zen mode | 1–4 | Socks, ducks, lemons, toothbrushes |

Each game's design notes (core loop, why it's fun, improvements over the usual version of its genre) are in a comment at the top of its file. `games/BRIEF.md` is the shared style and quality brief.
