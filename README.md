# Retro Pocket Arcade

Classic pocket-phone style games in your browser. Green LCD look, chunky pixels, simple fun. Free, offline and private: no sign-up, no tracking, no server.

**[Play now](https://jishnu-arc.github.io/retro-pocket-arcade/)**

## Games in v1.0.0

| Game | How to play |
|---|---|
| **Snake** | Eat food to grow. Don't hit the wall or yourself. It speeds up as you grow. |
| **Rapid Roll** | Roll your ball down the rising platforms. Avoid spikes on the ceiling and on spiky platforms. You have 3 lives. |
| **Space Impact** | Fly, shoot enemies and defeat the boss. Hold OK to keep firing. You have 3 lives. |

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | Arrow keys or WASD | On-screen arrows |
| OK / fire / retry | Space or Enter | OK button |
| Back to menu | Esc, Backspace or C | C button |
| Fullscreen | F key | Fullscreen button |

## Roadmap

More games will arrive in later releases:
- v1.1.0: Bounce
- v1.2.0: Pairs (memory match)
- v1.3.0: Falling blocks

Ideas and pull requests are welcome.

## Features

- Works offline and installs as an app (PWA)
- Fullscreen mode and an option to hide the on-screen buttons
- Keyboard and touch controls
- High scores saved in your browser
- Retro beeps with a sound toggle
- No dependencies and no build step

## Run locally

```bash
git clone https://github.com/jishnu-arc/retro-pocket-arcade.git
cd retro-pocket-arcade
python3 -m http.server 8000
```

## Add a new game

1. Write a function like `snake()` that returns `{press(k), update(dt), draw()}`.
2. Add it to the `games` array: `["Name","scorekey",()=>yourGame()]`.
3. Add its key to the `hs` object so high scores are saved.

## Deploy on GitHub Pages

Settings → Pages → Deploy from a branch → `main` and `/ (root)`.

## Note

This is an independent project inspired by classic mobile games. It is not affiliated with or endorsed by any phone maker.

## License

[MIT](LICENSE)
