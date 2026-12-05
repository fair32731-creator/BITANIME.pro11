# Design Credits & Adaptation Notes

This project is an existing plain-HTML/CSS/JavaScript WebIntoApp page. The four user-provided archives were reviewed as design references; their unrelated frameworks/assets were not bundled into the app.

## Astryx
- Applied the design-system approach: semantic colour tokens, consistent surface/type hierarchy and responsive component styling.
- No React/StyleX dependency or Astryx source code was copied into this plain HTML application.
- Source: https://github.com/meta/astryx (MIT project license).

## Hallmark
- Applied mobile-first hierarchy, contrast checks, focus-visible states, reduced-motion handling, 4px-oriented spacing and the mechanical `sloplint` floor checks.
- The isolated hero lint result is recorded in `V147_3_ANDROID_HERO_BN.md`.
- Source: the user-provided Hallmark v2 design skill by Together AI.

## Hairline
- Reviewed the user-provided Hairline figure/interaction toolkit.
- Its pointer-responsive isometric line figures were deliberately not embedded: they would be decorative, unrelated motion inside a poster-led anime hero and would not improve Android touch use. No Hairline code or artwork is shipped.

## Unslop
- Adapted the content-first direction: let anime artwork carry the colour, keep surrounding controls quiet, avoid decorative glows and keep one dominant watch action.
- Unslop was created by Damir Sokolovsky (@heydamir) and is licensed CC BY 4.0. Credit and source are retained here:
  - https://x.com/heydamir
  - https://heydamir.design/unslop
