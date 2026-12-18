# KubeScope Themes

[![CI](https://github.com/dcotecnologia/kubescope-themes/actions/workflows/ci.yml/badge.svg)](https://github.com/dcotecnologia/kubescope-themes/actions/workflows/ci.yml)
[![Coverage](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fdcotecnologia%2Fkubescope-themes%2Fbadges%2Fcoverage.json)](https://github.com/dcotecnologia/kubescope-themes/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/dcotecnologia/kubescope-themes)](https://github.com/dcotecnologia/kubescope-themes/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python 3.15](https://img.shields.io/badge/python-3.15-3776AB.svg?logo=python&logoColor=white)](pyproject.toml)
[![Code style: ruff](https://img.shields.io/badge/code%20style-ruff-D7FF64.svg?logo=ruff&logoColor=black)](https://docs.astral.sh/ruff/)
[![KubeScope extension](https://img.shields.io/badge/KubeScope-extension-326CE5.svg?logo=kubernetes&logoColor=white)](https://github.com/dcotecnologia/kubescope)

Color themes for [KubeScope](https://github.com/dcotecnologia/kubescope), the Kubernetes desktop console: the
themes that come besides **Light** and **Dark**, which are built into the app.

It is an **extension** written against the [KubeScope SDK](https://github.com/dcotecnologia/kubescope-sdk)
and nothing else of the app. KubeScope installs it on the first run, and you can uninstall and reinstall it in
**Settings → Extensions**. The themes show in **Settings → Theme** with the others.

## The themes

Fourteen themes, nine dark and five light, each with the colors of its page, its text and its accent:

| Theme | Base | Page | Text | Accent |
| ----- | ---- | ---- | ---- | ------ |
| Abyss | dark | ![#000c18](https://img.shields.io/badge/-000c18-000c18.svg?style=flat-square) `#000c18` | ![#c3d0ee](https://img.shields.io/badge/-c3d0ee-c3d0ee.svg?style=flat-square) `#c3d0ee` | ![#5f9bff](https://img.shields.io/badge/-5f9bff-5f9bff.svg?style=flat-square) `#5f9bff` |
| Dark Modern | dark | ![#1f1f1f](https://img.shields.io/badge/-1f1f1f-1f1f1f.svg?style=flat-square) `#1f1f1f` | ![#cccccc](https://img.shields.io/badge/-cccccc-cccccc.svg?style=flat-square) `#cccccc` | ![#4daafc](https://img.shields.io/badge/-4daafc-4daafc.svg?style=flat-square) `#4daafc` |
| High contrast | dark | ![#000000](https://img.shields.io/badge/-000000-000000.svg?style=flat-square) `#000000` | ![#ffffff](https://img.shields.io/badge/-ffffff-ffffff.svg?style=flat-square) `#ffffff` | ![#ffd54a](https://img.shields.io/badge/-ffd54a-ffd54a.svg?style=flat-square) `#ffd54a` |
| Light Modern | light | ![#ffffff](https://img.shields.io/badge/-ffffff-ffffff.svg?style=flat-square) `#ffffff` | ![#3b3b3b](https://img.shields.io/badge/-3b3b3b-3b3b3b.svg?style=flat-square) `#3b3b3b` | ![#005fb8](https://img.shields.io/badge/-005fb8-005fb8.svg?style=flat-square) `#005fb8` |
| macOS Dark | dark | ![#1e1e1e](https://img.shields.io/badge/-1e1e1e-1e1e1e.svg?style=flat-square) `#1e1e1e` | ![#f5f5f7](https://img.shields.io/badge/-f5f5f7-f5f5f7.svg?style=flat-square) `#f5f5f7` | ![#0a84ff](https://img.shields.io/badge/-0a84ff-0a84ff.svg?style=flat-square) `#0a84ff` |
| macOS Light | light | ![#f5f5f7](https://img.shields.io/badge/-f5f5f7-f5f5f7.svg?style=flat-square) `#f5f5f7` | ![#1d1d1f](https://img.shields.io/badge/-1d1d1f-1d1d1f.svg?style=flat-square) `#1d1d1f` | ![#007aff](https://img.shields.io/badge/-007aff-007aff.svg?style=flat-square) `#007aff` |
| Material | dark | ![#263238](https://img.shields.io/badge/-263238-263238.svg?style=flat-square) `#263238` | ![#eeffff](https://img.shields.io/badge/-eeffff-eeffff.svg?style=flat-square) `#eeffff` | ![#80cbc4](https://img.shields.io/badge/-80cbc4-80cbc4.svg?style=flat-square) `#80cbc4` |
| Midnight | dark | ![#0b0f14](https://img.shields.io/badge/-0b0f14-0b0f14.svg?style=flat-square) `#0b0f14` | ![#e6e9ee](https://img.shields.io/badge/-e6e9ee-e6e9ee.svg?style=flat-square) `#e6e9ee` | ![#7aa2f7](https://img.shields.io/badge/-7aa2f7-7aa2f7.svg?style=flat-square) `#7aa2f7` |
| Monokai | dark | ![#272822](https://img.shields.io/badge/-272822-272822.svg?style=flat-square) `#272822` | ![#f8f8f2](https://img.shields.io/badge/-f8f8f2-f8f8f2.svg?style=flat-square) `#f8f8f2` | ![#a6e22e](https://img.shields.io/badge/-a6e22e-a6e22e.svg?style=flat-square) `#a6e22e` |
| Quiet Light | light | ![#f5f5f5](https://img.shields.io/badge/-f5f5f5-f5f5f5.svg?style=flat-square) `#f5f5f5` | ![#333333](https://img.shields.io/badge/-333333-333333.svg?style=flat-square) `#333333` | ![#6a4a9c](https://img.shields.io/badge/-6a4a9c-6a4a9c.svg?style=flat-square) `#6a4a9c` |
| Sepia | light | ![#f4ecd8](https://img.shields.io/badge/-f4ecd8-f4ecd8.svg?style=flat-square) `#f4ecd8` | ![#3b3226](https://img.shields.io/badge/-3b3226-3b3226.svg?style=flat-square) `#3b3226` | ![#8a4b12](https://img.shields.io/badge/-8a4b12-8a4b12.svg?style=flat-square) `#8a4b12` |
| Solarized Dark | dark | ![#002b36](https://img.shields.io/badge/-002b36-002b36.svg?style=flat-square) `#002b36` | ![#a8b5b5](https://img.shields.io/badge/-a8b5b5-a8b5b5.svg?style=flat-square) `#a8b5b5` | ![#4aa3e0](https://img.shields.io/badge/-4aa3e0-4aa3e0.svg?style=flat-square) `#4aa3e0` |
| Solarized Light | light | ![#fdf6e3](https://img.shields.io/badge/-fdf6e3-fdf6e3.svg?style=flat-square) `#fdf6e3` | ![#44585f](https://img.shields.io/badge/-44585f-44585f.svg?style=flat-square) `#44585f` | ![#17679d](https://img.shields.io/badge/-17679d-17679d.svg?style=flat-square) `#17679d` |
| Tomorrow Night Blue | dark | ![#002451](https://img.shields.io/badge/-002451-002451.svg?style=flat-square) `#002451` | ![#ffffff](https://img.shields.io/badge/-ffffff-ffffff.svg?style=flat-square) `#ffffff` | ![#72a9ff](https://img.shields.io/badge/-72a9ff-72a9ff.svg?style=flat-square) `#72a9ff` |

Every theme keeps the text readable: a test checks a contrast of at least 4.5:1 between the text and the page.

## Use

Open **Settings → Theme**, pick one and save. The themes of the extension cannot be deleted from there (they go
away with the extension); to change one, choose it and press **New theme...** to start from a copy that is yours.
If you chose one of these themes and uninstall the extension, KubeScope goes back to the default theme.

## Add a theme

1. In KubeScope, **Settings → New theme...**, pick the colors and save; the theme is written to your themes
   folder (**Open the themes folder**).
2. Copy that file to `src/kubescope/theme_pack/themes/` with a short, lowercase name (`my-theme.json`): the file
   name is the id of the theme.
3. Run `make test FILE=tests/test_themes.py`: it checks that the theme is valid and readable.
4. Open a pull request, ideally with a screenshot.

A theme is JSON with a `name`, a `base` (`light` or `dark`) and the `colors` it changes by role; everything else
comes from its base. An optional `opacity` object gives a role an opacity from `0` (clear) to `1` (solid). See
[the format](https://github.com/dcotecnologia/kubescope#themes) in the README of KubeScope.

## Permissions

| Permission | Why |
| ---------- | --- |
| `ui.theme` | Offer color themes to the app. The extension reads no cluster and runs no program |

## Develop

```text
workspace/
├── kubescope/          # the app
├── kubescope-sdk/      # the SDK
└── kubescope-themes/   # this project
```

```bash
make setup                            # dependencies and the pre-commit hook
make test FILE=tests/test_themes.py   # one test file; `make test` runs them all
make lint typecheck
```

To see your changes in the app as you make them, tick **Development mode** in **Settings → Extensions** and
install this folder: the app runs it in place and reloads it when a file changes.

### Layout

| Path | What it is |
| ---- | ---------- |
| `kubescope-extension.toml` | The manifest the app reads before installing |
| `src/kubescope/theme_pack/__init__.py` | `activate(ctx)`: offers each theme of the folder |
| `src/kubescope/theme_pack/themes/` | The themes, one `*.json` each |
| `tests/` | The tests |

## License

MIT. See [LICENSE](LICENSE).
