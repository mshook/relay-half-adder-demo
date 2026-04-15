# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file interactive HTML/SVG demo of a relay-based half adder circuit. It has no build system, dependencies, or tests — open `relay_half_adder.html` directly in any browser.

## Architecture

The entire application lives in `relay_half_adder.html` and consists of three layers:

1. **CSS** — CSS custom properties drive theming with automatic light/dark mode via `@media (prefers-color-scheme: dark)`. The `--on` color (`#EF9F27` amber) is the single "energized" state color used throughout.

2. **SVG** — The circuit diagram is a hand-coded inline SVG (`viewBox="0 0 680 535"`). Every animated or state-dependent element has an `id`. The diagram is split into two regions:
   - **Top half (y 5–240):** K1 relay housing (x 10–305) and K2 relay housing (x 375–670). Each shows the coil, spring, armature arm (`#k1-arm-g`, `#k2-arm-g`), and NC/NO terminals.
   - **Bottom half (y 253–535):** Two circuit rungs sharing a `+V` rail at y=265 and a `0V` rail at y=520. Left rung (centered x=155): CARRY = A·B (K1-NO and K2-NO in series). Right rung (centered x=510): SUM = A⊕B (two parallel paths in opposition).

3. **JavaScript** — A single `render()` function reads `st = {a, b}` and imperatively updates every SVG element's `stroke`, `fill`, `opacity`, and `transform` attributes. Helper functions `w(id, col, width)` and `op(id, v)` reduce repetition. The armature rotation is driven by a CSS transition (`transform .22s cubic-bezier`) applied via `style.transform`.

## Circuit Logic

- **CARRY (AND):** K1-NO → K2-NO in series. Both relays must be energized.
- **SUM (XOR):** Two parallel paths wired in opposition:
  - Left: K1-NO → K2-NC (conducts when A=1, B=0)
  - Right: K2-NO → K1-NC (conducts when B=1, A=0)
- The diagram shows 2 SPDT relay symbols, but the circuit references each relay's contacts in multiple branches simultaneously. A real physical implementation would require either 6 SPST relays (3 per input) or multi-pole (≥3PDT) relays.

## Key SVG Element IDs

| ID pattern | Purpose |
|---|---|
| `k1-arm-g`, `k2-arm-g` | Armature `<g>` elements rotated via CSS transform |
| `k1-coil`, `k2-coil` | Coil `<rect>` elements; fill/stroke change when energized |
| `k1-iw`, `k2-iw` | Input wire segments; stroke changes when relay energized |
| `ck1br`, `ck2br`, `ck1oa`, `ck2oa` | CARRY contact bridge/open-arm lines; toggled via `opacity` |
| `slk1br/oa`, `slk2nb/ns/na`, `srk2br/oa`, `srk1nb/ns/na` | SUM left/right path contact elements |
| `carry-lamp`, `sum-lamp` | Output indicator circles |
| `tr00`…`tr11` | Truth table rows; active row gets class `active` |
