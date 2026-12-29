# Creature Quest

A small top-down, creature-collecting RPG with original creatures, written in plain
JavaScript and drawn on a canvas. No framework, no build step, nothing to install.

Play it at <https://j-guyy.github.io/creature-quest/>.

| Page | What it is |
|---|---|
| `index.html` | The game |
| `battle-sim.html` | Battle simulator: build a team and fight an NPC |
| `editor.html` | Creature editor |
| `route-editor.html` | Map, encounter, trainer and warp editor |

## Run it

The game fetches its modules and data, so it needs a web server, not `file://`:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

## Test it

```bash
npm run test:unit   # rules and data, about a second
npm test            # plus the browser tests, if Playwright is installed
```

See [tests/README.md](tests/README.md) for how the tests work and
[CONCEPT.md](CONCEPT.md) for the design and phase history.

## Deploying

GitHub Pages publishes `main` as it is; a push is a deploy.
