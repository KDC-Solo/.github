# .github

Organization-wide assets for [KDC Solo](https://github.com/KDC-Solo).

- `profile/README.md` — the org profile shown at [github.com/KDC-Solo](https://github.com/KDC-Solo)
- `assets/logo.svg` — icon (single-pip die on slate)
- `assets/banner.svg` — wordmark banner used in the profile
- `assets/avatar.png` — 1024×1024 render of the logo for the org avatar

## Brand

| Token | Value |
|-------|-------|
| Slate (background) | `#1e293b` → `#0f172a` |
| Amber (accent) | `#fbbf24` → `#d97706` |
| Text | `#f8fafc` / muted `#94a3b8` |

The mark: a solo die showing a single pip (you), with a ghost die behind it
(the automated opponent).

Regenerate the avatar after editing the logo:

```sh
rsvg-convert -w 1024 -h 1024 assets/logo.svg -o assets/avatar.png
```
