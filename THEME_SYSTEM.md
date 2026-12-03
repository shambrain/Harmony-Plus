# Harmony+ — Theme System

Harmony+ 2.0 ships **two finished themes** behind a single Millennium `Conditions`
dropdown, with the new airy **Reference Blue** as the default.

| Theme | File | What it is |
| --- | --- | --- |
| **Reference Blue** (default) | `themes/reference-blue.css` | Premium, airy, translucent blue field built on the exact `#105FEB`. Milk-white type, hairline white rules, generous negative space. |
| **Dark** | `themes/dark.css` | The original finished deep-midnight / milk-white / `#105FEB` look. |

---

## How the condition layer works

Both themes are injected through a single Millennium `Conditions` group in
`skin.json`:

```json
"Theme": {
  "default": "Reference Blue",
  "tab": "Theme",
  "values": {
    "Reference Blue": {
      "TargetCss": { "affects": [".*"], "src": "themes/reference-blue.css" }
    },
    "Dark": {
      "TargetCss": { "affects": [".*"], "src": "themes/dark.css" }
    }
  }
}
```

`"affects": [".*"]` means the selected stylesheet is injected into **every**
window the theme touches — the main library window, the Friends list and chat
CEF windows, the Store/Community browser views, and Big Picture / Quick Access.
Only **one** theme value is active at a time, so the blue layer and the dark
layer never load together.

The four base files (`libraryroot.custom.css`, `friends.custom.css`,
`webkit.css`, `bigpicture.custom.css`) are loaded by `Patches` and are
**byte-identical** in both themes — they implement the dark material system and
stay untouched. Reference Blue is an *additive* layer that re-tints every dark
surface on top of them; Dark is their natural output plus a few missing states.

Load order is deliberately not relied upon. Millennium Conditions can be
injected before the patched base files, so the theme layer must win the cascade
purely on specificity (see below).

---

## The `:root:root` specificity decision

The base and option files declare their custom properties on `:root`:

- `libraryroot.custom.css` uses `:where(:root)` (specificity `0,0,0,0`).
- `friends.custom.css`, `webkit.css`, `bigpicture.custom.css` use `:root`
  (specificity `0,0,1,0`).
- `webkit.css` also declares `--hx-webkit-*` on `html body` (specificity
  `0,0,1,2`).

If Reference Blue declared its tokens on a plain `:root`, a base file loaded
*after* it could silently overwrite them and the theme would fall back to dark
surfaces. The blue layer therefore declares every token override on
**`:root:root`** (specificity `0,0,2,0`), which outranks `:where(:root)`,
`:root`, and `html body` (two pseudo-classes beat one class plus two elements)
regardless of injection order.

Component-level surface overrides (the hardcoded dark `rgba()`/stock plates)
are written with an `html body…` / `html body.DesktopUI …` prefix — one extra
element of specificity over the base files' `body.DesktopUI …` rules — so they
win even when both sides carry `!important`.

---

## Token ownership

| Owner | Tokens | Meaning |
| --- | --- | --- |
| **Theme** (overridden by Reference Blue, kept for Dark) | `--hx-blue*`, `--hx-void`, `--hx-bg*`, `--hx-ink`, `--hx-surface*`, `--hx-field*`, `--hx-glass*`, `--hx-line*`, `--hx-sheen`, `--hx-text*`, `--hx-link`, `--hx-online/away/offline/danger/warning/success`, `--hx-webkit-*`, `--hx-bp-*`, `--color-*` | Surfaces, ink, accent and status colours. Reference Blue remaps these to the blue field + milk-white ramp. |
| **Option** (never redeclared by either theme) | `--hx-radius*`, `--hx-space`, `--hx-fast/mid/slow`, `--hx-lift`, `--hx-glow-opacity`, `--hx-font*`, `--hx-display-*`, `--hx-ease` | Density, motion, glow, radius and typography. Must stay orthogonal so the five option groups keep working on top of both themes. |
| **Theme-only (new)** | `--hx-canvas*`, `--hx-panel*`, `--hx-field-glass`, `--hx-glass-panel`, `--hx-shadow*`, `--hx-ring`, `--hx-theme` | Reference Blue's own vocabulary. The identity marker `--hx-theme` is `reference-blue` / `dark`. |

---

## Reference Blue design model

Layering order: **canvas → inset → panel → raised → floating**.

- **Canvas** — one continuous blue field: `#105FEB` as the identity anchor,
  deepening to `#0B4FD1`/`#093EA3` toward the edges, a soft milk-white bloom at
  the top and a very subtle deeper vignette. It reads as a single atmosphere,
  not a gradient collage.
- **Panels (body text)** — deep-blue glass (`rgba(6,32,86,.44)` family) so
  milk-white body text stays well above 4.5:1. A 1px white hairline and an
  inner top sheen keep them crisp.
- **Decorative glass** — milk-white (`rgba(255,255,255,.10–.16)`) for cards,
  capsules and the frame, where text is large/bold or absent.
- **Sunken fields** — deepest blue glass so inputs read as inset and stay
  legible.
- **Identity move** — primary actions are a milk-white surface with a `#105FEB`
  label; the selected nav pill uses the same move.

---

## Contrast table (WCAG 2.1, measured)

Ratios are worst-case (deepest canvas/panel stop). All **body-text** targets
pass **4.5:1**; **large/bold-display** targets pass **3:1**; **disabled/dim**
text is WCAG-exempt (1.4.3 excludes inactive components) and is reported for
completeness.

| Pair | Ratio | Threshold |
| --- | --- | --- |
| Body `#FFFFFF` on canvas `#105FEB` | 5.44 : 1 | 4.5 ✓ |
| Body `#FFFFFF` on canvas deep `#0B4FD1` | 6.53 : 1 | 4.5 ✓ |
| Body `#FFFFFF` on glass panel | ≈ 8.4 : 1 | 4.5 ✓ |
| Soft `#EAF1FF` on deep canvas | ≈ 5.9 : 1 | 4.5 ✓ |
| Muted `#CBD9F9` on deep canvas | 4.79 : 1 | 4.5 ✓ |
| Muted `#CBD9F9` on glass panel | ≈ 6.5 : 1 | 4.5 ✓ |
| Dim/disabled `#A9C0EC` on deep canvas | ≈ 3.7 : 1 | exempt (disabled) |
| Primary label `#105FEB` on white button | 5.44 : 1 | 4.5 ✓ |
| Secondary label `#FFFFFF` on white glass | ≈ 5.1 : 1 | 4.5 ✓ |
| Link `#D3E1FF` on deep panel | ≈ 5.2 : 1 | 4.5 ✓ |
| Play label (bold uppercase, large) on green | ≈ 3.3+ : 1 | 3.0 (large) ✓ |
| Online `#6FE3B0` / Away `#F7CD6B` on deep canvas | ≈ 3.0+ : 1 | graphical status |
| Danger `#FF9B9B` on deep panel | ≈ 4.6 : 1 | 4.5 ✓ |

---

## Keeping Steam's behaviour intact

- No control is hidden, no navigation removed, no click intercepted.
- No `content:` replacement of real labels (the rail wordmark is a decorative
  `::before` on the container, exactly as in the original theme).
- The play button keeps its green affordance, harmonised (a deeper, cooler
  green) so it sits inside the blue world rather than clashing with it.
- Focus rings are milk-white with a `#105FEB` offset, keyboard-visible.
- `prefers-reduced-motion` is honoured in every file.
