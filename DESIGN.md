<!-- design-tokens:generated:start -->

### Token and class sources

- `config/styles.css`
- `snippets/theme-styles.liquid`

### Custom properties

- `--color-surface` — settings-backed
- `--color-surface-raised`
- `--color-surface-secondary` — settings-backed
- `--color-surface-deep`
- `--color-on-surface` — settings-backed
- `--color-on-deep`
- `--color-on-deep-muted`
- `--color-border-deep`
- `--color-on-surface-secondary`
- `--color-border`
- `--color-line-strong`
- `--color-lilypad`
- `--color-lilypad-hover`
- `--color-on-lilypad`
- `--color-tannin`
- `--color-tannin-hover`
- `--color-tide-tint`
- `--color-on-tide-tint`
- `--color-mallow`
- `--color-on-mallow`
- `--color-accent` — settings-backed
- `--color-interactive` — settings-backed
- `--color-interactive-text` — settings-backed
- `--color-button-primary` — settings-backed
- `--color-button-primary-text` — settings-backed
- `--color-button-secondary`
- `--color-button-secondary-text`
- `--color-button-outline-border`
- `--color-button-outline-text`
- `--color-sale`
- `--color-compare`
- `--color-success`
- `--color-success-tint`
- `--color-warning`
- `--color-warning-tint`
- `--color-warning-text`
- `--color-critical`
- `--color-critical-tint`
- `--color-info`
- `--color-overlay`
- `--color-overlay-strong`
- `--color-overlay-subtle`
- `--radius-sm`
- `--radius`
- `--radius-md`
- `--radius-lg`
- `--radius-xl`
- `--radius-button` — settings-backed
- `--radius-card` — settings-backed
- `--radius-input` — settings-backed
- `--font-body` — settings-backed
- `--font-heading` — settings-backed
- `--font-mono`
- `--tracking-eyebrow`
- `--text-display-xl`
- `--text-display-xl--line-height`
- `--text-display-xl--letter-spacing`
- `--text-display-xl--font-weight`
- `--text-display-lg`
- `--text-display-lg--line-height`
- `--text-display-lg--letter-spacing`
- `--text-display-lg--font-weight`
- `--text-display-md`
- `--text-display-md--line-height`
- `--text-display-md--letter-spacing`
- `--text-display-md--font-weight`
- `--text-heading-lg`
- `--text-heading-lg--line-height`
- `--text-heading-lg--letter-spacing`
- `--text-heading-lg--font-weight`
- `--text-heading-md`
- `--text-heading-md--line-height`
- `--text-heading-md--letter-spacing`
- `--text-heading-md--font-weight`
- `--text-heading-sm`
- `--text-heading-sm--line-height`
- `--text-heading-sm--letter-spacing`
- `--text-heading-sm--font-weight`
- `--text-lead`
- `--text-lead--line-height`
- `--text-base--line-height`
- `--text-sm--line-height`
- `--ease-ui`
- `--ease-drawer`
- `--default-transition-timing-function`
- `--spacing-page`
- `--spacing-margin`
- `--spacing-touch-target`
- `--spacing-dialog-max-height`
- `--spacing-hero`
- `--spacing-drawer-width`
- `--spacing-notification-width`
- `--shadow`
- `--shadow-lg`
- `--shadow-xl`
- `--aspect-landscape`
- `--safe-area-inset-top`
- `--safe-area-inset-right`
- `--safe-area-inset-bottom`
- `--safe-area-inset-left`
- `--safe-area-inset-inline`
- `--safe-area-inset-inline-start`
- `--safe-area-inset-inline-end`

### Component classes (`@layer components`)

- `placeholder-texture`
- `swatch-sm`
- `swatch-md`
- `swatch-lg`
- `button-primary`
- `button-secondary`
- `button-outline`
- `button-ghost`
- `button-surface`
- `button-inverse`
- `button-lilypad`
- `button-on-deep-outline`
- `quantity-selector-outlined`
- `quantity-selector-filled`
- `richtext`
- `overlay-panel`
- `remove-icon-top`
- `remove-icon-bottom`
- `stagger-fade-in`
- `nav-has-dropdown`
- `nav-dropdown`
- `nav-disclosure`
- `nav-disclosure-icon`
- `nav-dropdown-inner`
- `nav-dropdown-group`
- `nav-dropdown-item`
- `nav-dropdown-row`
- `nav-dropdown-disclosure`
- `nav-dropdown-submenu`
- `nav-submenu-inner`

<!-- design-tokens:generated:end -->

# DESIGN.md for Shopify “Base Theme”

This document is the design contract for this shop. AI agents read this file before design work and keep it current as the brand evolves. Agents are the audience. Optimize edits for machine reading, not human prose.

Two layers with different owners:

- **Generated tokens (marked section above):** A names-only index of what this theme adds on top of Tailwind — contributing source files, custom properties (settings-backed ones annotated), and component classes. Values are deliberately omitted; read them in the source files or Theme Settings. The index never repeats Tailwind’s built-in vocabulary; when a Tailwind-default name appears (`--radius-lg`, `--shadow-xl`), the theme re-declares it and owns its value — never assume the stock Tailwind value for an indexed name. The index must be kept in sync when tokens or classes are added, removed, or renamed, either manually by the Canvas Agent or programmatically via `pnpm run design:generate`.
- **Body:** Brand direction, rationale, Do/Don’t rules, component recipes, meaning and sensibilities. Agents write and grow this layer with the merchant.

## Current design position

The merchant's Willow Current Aquatics design system (supplied as a Claude artifact) applied across every storefront template. It supersedes the earlier brand-kit pass.

## Brand direction

- **Brand overview:** Willow Current Aquatics sells fish food (Hikari, Tetra, Sera), water care and aquarium gear to Australian freshwater, cichlid, marine and koi-pond keepers. Calm, knowledgeable, alive.
- **Design thesis:** Sunlight through still water: warm bone paper, blackwater depths, one tannin-stained call to action.
- **Brand rules (non-negotiable):** one Tannin button per view; Lilypad only as a fill or as text on Blackwater; Mallow only for sale or limited; never recolour or crop the logo.
- **Feelings → consequences:** Alive → arched product imagery and tank photography. Calm → generous space, hairline Line borders. Knowledgeable → field-guide structures (species index, keeper's notes). Grounded → bone surfaces, blackwater bands.

## Colors

| Name | Value | Token | Role |
|---|---|---|---|
| Bone | #F4EEE2 | `surface` (setting) | page background |
| Raised | #FBF7EE | `--color-surface-raised` | header, cards, inputs, text on Tannin |
| Sunk | #E9E0CE | `surface_2` (setting) | recessed bands, wells, filter chips |
| Blackwater | #121A14 | `on_surface` (setting), `--color-surface-deep` | text; deep bands, announcement bar, footer |
| Ink muted | #4A5446 | `--color-on-surface-secondary` | secondary text |
| On deep / muted | #F4EEE2 / #B9C2AE | `--color-on-deep(-muted)` | text on Blackwater |
| Line / strong | #D3C8B2 / #7A7560 | `--color-border`, `--color-line-strong` | hairlines / control outlines (3:1) |
| Deep line | #26332A | `--color-border-deep` | hairlines on Blackwater |
| Tannin / hover | #9E3F17 / #7F300F | `interactive` (setting), `--color-tannin(-hover)` | primary button |
| Tide / tint | #0F5257 / #D6E6E0 | `accent` (setting), `--color-tide-tint` | links, focus, eyebrows / selected, secondary button, icon discs |
| Lilypad / hover | #C9DB4A / #DCEB6A | `--color-lilypad(-hover)` | text and CTA fill on Blackwater |
| Mallow | #B7285A | `--color-mallow` | sale and limited only |
| Success, warning, danger | #1F6B45, #7D5200, #B3261E | `--color-success`, `--color-warning`, `--color-critical` (+ `-tint`) | stock states, form messages |

Every text pairing above clears 4.5:1 on Bone, Raised and Sunk. The system's "dusk" dark theme is not implemented.

## Typography

- Headlines: Bricolage Grotesque SemiBold (`type_heading_font: bricolage_grotesque_n6`), sentence case. Sizes `text-display-xl/lg/md` and `text-heading-lg/md/sm` carry their own line height, tracking and weight.
- Reading text: Instrument Sans (`type_primary_font: instrument_sans_n4`), 500/600 for labels and buttons; `text-lead` for intros.
- Prices, measurements, eyebrows, badges, announcement: DM Mono, self-hosted (`assets/DMMono-*.woff2`, `--font-mono`).
- Uppercase only for eyebrows, badges and the announcement bar.

## Logo usage

- Header: disc mark (from `sm` up) beside `wca-wordmark-deep` at 36px high.
- Footer (Blackwater): `wca-mark-disc` + `wca-wordmark-cream`.
- Lockups with baked grounds (`wca-logo-primary` on #F6E8D5, `wca-lockup-on-deep` on #151E12) only on matching grounds.

## Spacing and composition

Page max-width `max-w-page` (1240px), gutters `px-margin`, sections `py-18 md:py-28` (72/112px), header 72px. Buttons pill, cards 20px, inputs 12px. Product grids 2/3/4 columns. Templates ending on a coloured band sit flush with the footer wave; others get bottom padding from `<main>` in `layout/theme.liquid`.

## Components

- **Buttons** (48px, 1.5px border): `primary` Tannin, once per view; `secondary` Tide tint; `outline` strong line; `ghost`; `inverse`, `lilypad` and `on_deep_outline` for Blackwater bands.
- **Product card:** `rounded-arch` 4:5 image, heading-sm title, mono price, stock pill, optional flag. No border, no hover zoom.
- **Stock pill** (`snippets/stock-pill.liquid`): icon plus words, driven by real inventory. Never invent scarcity.
- **Product flag** (`snippets/product-flag.liquid`): Mallow sale badge, only on a real compare-at price.
- **Eyebrow** (`overline`, variant `rule`): mono uppercase with a leading rule, Tide on light, Lilypad on Blackwater.
- **Navigation:** pill links, Tide tint when active.
- **Icons:** brand-kit stroke icons (1.75 stroke, `currentColor`) in `assets/icon-*.svg`.

## Dos and Don'ts

- Do keep Tannin to one button per view; do keep Lilypad off light surfaces.
- Don't recolour or crop logos; don't invent shipping, stock or guarantee claims.
- Don't use coloured left-border accent cards; use a tint fill for callouts.
- Kit caustics, reeds and ripple rings are available but unused so far.

## Motion philosophy

Slow water, quick hands: subtle arrow nudges and a 1px downward press on buttons (`motion-safe:active:translate-y-px`) on `--ease-ui`; stagger on product grids only; all behind `motion-safe`.

## Styling system

> Architecture facts, not brand choices. These hold on every surface that edits this theme.

Tailwind CSS v4 is first-class here — in the theme and in the Canvas editor architecture that compiles it:

- Shared styling is Tailwind utility classes written directly in Liquid markup. `config/styles.css` is the single global authored stylesheet (`@import "tailwindcss" source(none)` plus explicit `@source` scans of `assets/*.js`, `blocks/`, `snippets/`, `templates/`, and `layout/`). CSS that utilities cannot express stays with its owning block in an inline `{% style %}` tag; the tag renders with the block, so those rules ship only on pages that render it, which is why the block must render at most once per page. `{% stylesheet %}` is never used.
- The full default Tailwind vocabulary — utilities, responsive prefixes, state variants, arbitrary properties — is available and is the default styling tool. Reach for standard Tailwind classes first; this file deliberately does not enumerate them.
- Use Tailwind's canonical candidate forms and shorthands. `tailwindcss canonicalize` can explain improvements, but its sorted output is not a formatting target. Preserve existing class order and Liquid interpolation boundaries when applying its recommendations.
- A Tailwind JIT compile runs on change: when theme source (`.liquid`, `assets/*.js`, `config/styles.css`) changes in the Canvas editor, Canvas/Sidekick recompiles the stylesheet, so any statically visible class in scanned sources ships in production CSS without manual registration.
- `@theme` tokens extend that vocabulary with token-derived utilities (`bg-surface`, `text-on-surface`, `rounded-button`, `ease-ui`). Prefer these over arbitrary values whenever a token exists.

## Token API

The design system has two token surfaces with different change mechanisms:

- **Public (settings-backed):** every custom property annotated “settings-backed” in the generated index. Theme Settings (`config/settings_schema.json`) drive these through the runtime bridge (`snippets/theme-styles.liquid`); the bridge renders after the compiled stylesheet, so the bridge value always wins. Change these through Theme Settings so the merchant sees and owns the choice; a competing value written in CSS is overridden at runtime.
- **Private (build-time):** every unannotated custom property in the index (spacing, shadows, easing, overlays, semantic colors, fixed radii). Change their initial values in `config/styles.css`.

Compiler and editing-surface constraints:

- `config/styles.css` is the global authored source of truth. Canvas/Sidekick compiles it after theme-source changes and persists generated `assets/styles.min.css`, which the storefront loads. Edit the source; never edit the generated asset. Block-owned selectors stay co-located in their block's single `{% style %}` tag so unrelated pages never load them.
- Change public tokens through Theme Settings and private tokens in `config/styles.css`. New `@theme` tokens and statically discoverable utility classes become available when Canvas/Sidekick recompiles the source.
- Classic Edit Code does not itself invoke the compiler. A source edit made only through that surface can leave the generated asset stale; use a compiler-backed workflow rather than editing `assets/styles.min.css`.

Promoting a private token to a setting (making it public):

1. Add the setting to `config/settings_schema.json` (respect the theme-settings cap in `AGENTS.md`).
2. Emit the property from the `:root` block in `snippets/theme-styles.liquid`, converting the setting value as needed.
3. Keep the schema default and the CSS initial value identical; in the theme repository, `spec:audit` fails when they diverge.
4. Update the generated token index — the property gains the settings-backed annotation.

## Hard constraints

> These hold regardless of brand direction. `AGENTS.md` carries the full rules.

1. **Use the theme’s real token names only.** The generated tokens section is the entire theme-token vocabulary; standard Tailwind utilities are fair game where no token applies. Never invent parallel token names, and never write raw palette values where a token exists.
2. **Change brand-wide values through the token API** (see above) — Theme Settings for public tokens, CSS token values for private ones, honoring the live-shop constraints — never by scattering arbitrary values through markup.
3. **Utility candidates must be statically visible.** Tailwind compiles with `source(none)`; use complete class names in scanned markup, schema values, literal mappings, or embedded LiquidDoc examples. Standalone Markdown is outside the scan. Select whole classes rather than assembling fragments; documented external presets use explicit layered base CSS instead of duplicate safelists.
4. **Canonicalize candidates, not class-list formatting.** Prefer canonical utilities over redundant, deprecated, or unnecessarily arbitrary equivalents. Keep the source order stable and apply only semantic canonicalizer recommendations, especially around Liquid output and control-flow tags.
5. **Contrast is non-negotiable:** 4.5:1 for body text, 3:1 for large text, and 3:1 for visual cues required to identify controls or states; adjust lightness until it passes while keeping the hue. The initial “Base Theme” may contain exceptions; whether debt or intentional, do not repeat or worsen them.
6. **Motion uses the easing tokens** and is gated behind `motion-safe:`; never bare `ease`.
7. **Commerce contracts stay intact:** Shopify money filters for prices, translation keys for user-facing strings, quantity rules, and checkout submitter names.

## Do / Don’t

> Grows by addition as merchant preferences appear. One line per rule with the token or value inline. Ask the merchant before removing or changing a rule.

### Do

- Use “background surface” + “text on surface” tokens for content regions and a “background surface secondary” token for recessed regions.
- Use a “color accent” token as punctuation (focus, small emphasis), never as a large surface.
- Use stock Tailwind utilities in templates and blocks. Typography sizes belong to the Heading/Text size selectors, backed by the `--text-*` tokens; font families still follow merchant settings. Avoid custom classes and tokens when Tailwind supplies the treatment.
- Typography blocks default to `text-pretty`. Heading size tokens own weight, line height and tracking; do not restate them at call sites.
- Verify collection-card text against the actual image when choosing an “overlay”, and recheck every non-white overlay after changing the interactive palette. A “dark overlay” default is not a contrast guarantee.

### Don’t

- Don’t use arbitrary values (`bg-[#...]`, `rounded-[Npx]`) where a token utility exists.
- Don’t add hover zoom transforms to product, resource, or collection card imagery; the product page gallery’s subtle `motion-safe` hover zoom is the sanctioned exception.
- Don’t introduce fonts outside the two theme font settings.

## Component recipes

> How tokens combine for this shop’s components. Update a recipe when a component is restyled; add one when a new pattern is installed.

### Standalone text link

Use the public `link` block for ordinary standalone navigation. Keep links underlined with on-surface text, a secondary on-surface hover color, the accent focus outline, a 44px minimum block-axis target, and `active:scale-[0.97]` press feedback. Do not substitute it for command/form buttons, card overlays, menu links, or platform-owned links.

### Gift-card artwork

The standalone gift-card page is the sanctioned exception to the brandless substrate's no-ornament rule. Its single code-owned Plain material may use a token-derived gradient face, edge and glint highlights, a restrained card shadow, and a static dimensional tilt pose, with pointer-following motion and a hover lift only for fine pointers when motion is allowed. Keep identity, value, message, and metadata fully readable without motion. Do not reuse this decorative treatment on product or resource cards.

### Password invitation

Use one split-screen launch composition: editorial media and caption beside a restrained brand/message panel, with password entry as the primary action and opening updates as the quieter secondary action. Resolve media from the existing image block so a merchant-selected image wins over Brand cover art and the first-product fallback; when no image resolves, remove the media panel rather than leaving a vacant split. Keep both real Shopify forms in separate native dialogs, preserve a no-JavaScript password path, and never introduce alternate password designs or controls that select between them.

## Maintaining this file

- **Update** the generated token index when custom properties or `@layer components` classes are added, removed, or renamed; value-only changes never touch it. In the theme repository, `pnpm run design:generate` syncs the marked section; without that tooling, mirror the name changes manually.
- **Grow** the authored layer when global styles change or merchant preferences emerge. Record new dislikes as Don’t rules immediately.
- **Guard:** An out-of-date `DESIGN.md` is worse than none. If the generated tokens section and the theme source disagree, the source is right — update before designing.
