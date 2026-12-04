# wirehouse (personal fork)

This is Evan's fork of [sardi-dev/wirehouse](https://github.com/sardi-dev/wirehouse). Wirehouse turns a project into a walkable 3D map in one offline HTML file. The fork adds two features for home-lab maps.

- Wide zones wrap onto more rows, so the floor stays close to square.
- A block with a `device:<type>` tag in its `tech` list is drawn as that object. Types: `router`, `switch`, `ap`, `server`, `nas`, `laptop`, `phone`, `iot`, `cloud`, `isp`, `vm`.

The upstream project has its own rules in `AGENTS.md` and `CONTRIBUTING.md`. Follow them for code changes.

## Remotes and branches

- `origin` is the fork: https://github.com/SpunkyBlade/wirehouse
- `upstream` is the original: https://github.com/sardi-dev/wirehouse
- Fork changes live on `feat/*` branches and reach `main` through a pull request on the fork.
- Do not open pull requests against `upstream` unless Evan asks.

## Install

The `wirehouse` command and the Claude Code skill come from this folder. You run this after you change the code:

```bash
uv tool install --reinstall --editable .
```

```bash
wirehouse install --agent claude
```

## Tests

```bash
uv run --no-project --with pytest --with pyyaml --with-editable . python -m pytest -q --ignore=tests/test_viewer.py
```

```bash
node --check wirehouse/render/app.js
```

The viewer tests (`tests/test_viewer.py`) need Playwright, which is not installed here.

## Where the code is

- `wirehouse/render/app.js`: the viewer. `layoutRoot()` places the blocks, `DEVICE` and `drawDevice()` draw the hardware models.
- `wirehouse/skill/SKILL.md`: the `/wirehouse` skill. `wirehouse install` copies it to `~/.claude/skills/wirehouse/`.
- `wirehouse/enrich.py`: merges `enrichment.json` into the map.

## First real map

`~/Projects/Home Networking/wirehouse-out/` holds the Home Networking map. Its `enrichment.json` has the hardware blocks and their `device:` tags.

## Beads

`.beads/` is local only. It is listed in `.git/info/exclude`, not in `.gitignore`, so the upstream ignore file stays unchanged.
