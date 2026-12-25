# Pocket Party: shared build brief

Pocket Party is a set of original party games for a shared screen (laptop, TV or tablet). The genres come from party consoles like PadConsole, but every game, name, character and look here is our own. Don't copy PadConsole's game names, art or levels.

## Hard rules
- One self-contained file per game: `games/<slug>/index.html`. All CSS and JS go inline. Art is SVG or canvas drawn in code: no image files, no CDNs, no npm. The only external request allowed is Google Fonts (Fredoka + Nunito), and the game must still work without them.
- It opens straight from the file, with no build step and no server.
- Desktop: up to 4 players share one keyboard (P1 WASD, P2 arrow keys, P3 IJKL, P4 numpad 8456 or TFGH). Touch: on-screen pads or tap zones for each player. Supporting the Gamepad API too is a bonus.
- Works on phone size (landscape is fine) and on a 1920px TV. Keep 60fps with requestAnimationFrame. No layout jank.
- Sound: synthesize with the Web Audio API (pops, boings, whooshes, a cheerful loop) behind a mute toggle that is saved in localStorage. Audio starts only after the first user gesture.
- Respect `prefers-reduced-motion` by toning down shake and confetti.
- Every game needs: a title screen with a big animated logo and characters, a short "how to play" card, a lobby where each player picks a character, play, and a results screen with podium, confetti and "play again". Add a pause button and a "← Pocket Party" link to `../index.html`.
- Save high scores and settings in localStorage.

## Look and feel (most important)
- Pixar-soft characters made from everyday things, such as clouds, eyeglasses, tablets and capsules, teacups, socks, toothbrushes, lemons, rubber ducks and erasers. Draw them with radial and linear gradients so they look 3D, with a soft rim light, a glossy highlight and a soft contact shadow.
- Big expressive eyes: white sclera with a gradient, a pupil that tracks the action or the nearest opponent, a catchlight sparkle, random blinks, and eyelids that show emotion (happy squint, worried, dizzy spirals on a hit). Give them cheeks with a blush, and mouths that change (grin, O, wobbly frown).
- Animate with squash and stretch: a constant idle breath and bob, anticipation before a jump or throw, follow-through, and jelly wobble on impact. Show each character's name as a speech-bubble quip ("Not my lenses!", "I'm a cloud, not a crowd!").
- Palette: bright, saturated candy pastels on a soft background (mint #9FF0D0, sky #8FD3FF, peach #FFB38A, bubblegum #FF8FC7, lemon #FFE27A, lilac #C6A8FF), with an ink colour of #1E2440. Use thick, chunky rounded UI with 6px drop shadows. Display font Fredoka, body font Nunito.
- Juice: particles, screen shake, hit-stop of 60ms, floating score popups, tweened UI and parallax backgrounds.

## Code quality
- Put the code in clear sections (config, audio, characters, input, game state, render, UI) with short comments.
- No console errors. Before you finish, test with Playwright (Chromium is pre-installed; `require('playwright')`, `chromium.launch()`). Load the file, click through title, lobby and play, simulate key presses for a few seconds, check there are no page errors, and take screenshots into your scratch directory to look at. Fix whatever looks off.
- Don't git commit or push. The coordinator does that.
- At the top of the file, put a `<!-- design notes -->` comment of 5 to 10 lines: the core loop, why it's fun, and the improvements you made over the genre's usual version.
