# Frontend Interface Design Spec

Adapted from [Frontend Rules That Get AI to Build Clean Interfaces](https://zacharyzhang.com/blog/ai-frontend-design-rules)
by Zachary Zhang. This is the spec the NetLens UI is built against. Read it before changing any UI code.

## 1. Layout and information

- No boxes inside boxes. No nested cards and no extra dividers.
- No taglines, subtitles, secondary labels or explanatory text.
- Separate levels of content with alignment and spacing, not with text that explains the interface.

## 2. Visuals, color and whitespace

- Overall reference: the minimal style of Apple's website.
- Color ratio: 90% of the area in neutral black, white and gray; 10% in one accent color that marks the core action or key data.
- No gradients, saturated colors, neon colors or cards with complex shadows.
- Weight and lightness contrast: headings bolder and darker, body text lighter and paler.
- More whitespace: set component padding and margins to 1.5 times a typical page. Leave space empty rather than filling it.

## 3. Type, grid and icons

- Font: Geist everywhere (Geist Mono for numbers and data).
- Size and weight: headings 18px and bold (600 or 700); body text 16px or 14px at regular (400) or medium (500) weight.
- Text color: primary `#181818`, secondary `#6A6A6A` (dark theme: `#F5F5F7` / `#A1A1A6`).
- Spacing grid: every spacing value is a whole multiple of 4px, with no exceptions.
- Corner radius: between 8px and 40px by component size and level (8px buttons and inputs, 12px tiles, 24px dialogs).
- Icons: Reicon (`web/icons`, MIT). 18px glyph, 1.5px stroke, inside a transparent 24×24 frame.

## 4. Interaction and desktop menus

- Show controls by intent: hide secondary action buttons by default; show them when the user hovers, focuses, scrolls near, or starts working in that area.
- Desktop multi-level menus: implement an open delay, a close delay and a safe triangle together. NetLens currently has no multi-level menu (one export menu, one native language select), so the safe-triangle rule does not apply yet; keep it in mind if one is added.

## 5. Render acceptance

- The browser's real rendered result is the standard, not the values computed from code. After writing code, check alignment, line wrapping, whitespace and overlap in the real page.

## NetLens parameters

| Token | Value |
|---|---|
| Accent | `#0066CC` (light) / `#0A84FF` (dark) — used only for the primary action, upload values and the upload chart line |
| Background | `#FFFFFF` / `#000000` |
| Surface | `#F5F5F7` / `#1D1D1F` |
| Text | `#181818` / `#F5F5F7` |
| Secondary text | `#6A6A6A` / `#A1A1A6` |
| Heading | 18px, 600 |
| Body | 16px, 400 |
| Secondary | 14px, 400/500 |
| Grid | 4px |
| Radius | 8 / 12 / 24px |
| Icon frame | 24×24, 18px glyph |

## Acceptance checklist

- [ ] No bordered containers, no dividers, no nested boxes.
- [ ] At most one accent color; everything else neutral.
- [ ] Every spacing value divisible by 4.
- [ ] Headings 18px/600; body 16 or 14px.
- [ ] Icons 24px frame with 18px glyph.
- [ ] No explanatory copy in the interface.
- [ ] Secondary actions appear on hover/focus, not by default.
- [ ] Checked in a real browser at 1440, 1024 and 390px, light and dark.
