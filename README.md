# Simon Says

The classic memory game, built with HTML, CSS and vanilla JavaScript. The game flashes a sequence, you repeat it, and each round adds one more step.

**Live demo:** _(enable GitHub Pages on this repo and put the link here)_

---

## Screenshot

<!-- Take a screenshot, save it as docs/screenshot.png, then uncomment: -->
<!-- ![Simon Says](docs/screenshot.png) -->

## How it works

- A random colour is appended to the sequence each round
- The sequence is flashed back with a timed highlight on each button
- Your clicks are checked against the sequence one step at a time, so a wrong press ends the game immediately rather than at the end of the round
- The level counter doubles as the score

About 90 lines of JavaScript.

## Run it

```bash
git clone https://github.com/mukeshkumar-1024/Simon-Say-Game.git
cd Simon-Say-Game
open index.html        # or just double-click the file
```

## Publish it

1. Repo → **Settings** → **Pages**
2. **Source**: Deploy from a branch · Branch **main** · folder **/ (root)** · **Save**
3. Live at `https://mukeshkumar-1024.github.io/Simon-Say-Game/`

## Things I would still like to add

- Sound for each colour
- A high score kept in `localStorage`
- Keyboard controls

## License

MIT — see [LICENSE](LICENSE).

## Author

Mukesh Kumar — [GitHub](https://github.com/mukeshkumar-1024) · [LinkedIn](https://linkedin.com/in/mukesh-choudhary-64a9a4378)
