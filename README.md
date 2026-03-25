# enkr1-colour-palette

Ba Zi (八字) design tokens shared across ENKR's personal projects.

## Philosophy: 金渊映日 (Gold Abyss Reflecting Sun)

This colour system is rooted in Chinese five-element metaphysics (Ba Zi / 八字).

- **Day Master:** 壬水 (Ren Water) — weak
- **Favourable elements:** 金 (Metal), 水 (Water)
- **2026 Flow Year:** 丙午 (Fire) — wealth star, use carefully

> 水为体，火为用，金为桥
> Water as foundation, Fire as application, Metal as bridge

**Core principle:** Premium = Restraint. Navy + Silver + Gold. One accent colour. No competing accents.

## Token Structure

Five SCSS partials, one entry point:

| File | What it defines |
|------|----------------|
| `_bazi-core.scss` | Metal/Water/Fire palette (hex values) |
| `_bazi-glass.scss` | Glass morphism (alpha values, blur) |
| `_bazi-shadows.scss` | Gold glow system (alpha values) |
| `_bazi-typography.scss` | Font weights + line heights |
| `_bazi.scss` | **Entry point** — imports all partials |

All variables use `!default`, so consumers override by declaring values **before** the import.

## Quick Start

### 1. Add as git submodule

```bash
# From your project's SCSS directory
git submodule add https://github.com/enkr1/enkr1-colour-palette.git scss/bazi
```

### 2. Override and import

In your main SCSS file (or theme file), **before** importing:

```scss
// Override for your site's "mood"
$bazi-metal: #E8A848;           // Your gold
$bazi-water: #0A1A2F;           // Your navy
$bazi-metal-dark: #D4963C;
$bazi-metal-light: #F4C06A;
$bazi-water-dark: #081525;
$bazi-water-light: #102540;

// Glass overrides (optional)
$bazi-glass-bg-alpha: 0.03;
$bazi-glass-blur: 20px;

// Import shared tokens — !default values are skipped
@import 'bazi/scss/bazi';
```

### 3. Use in your CSS custom properties

Map the SCSS variables to your site's CSS custom property names:

```scss
:root {
  --accent: #{$bazi-metal};
  --accent-dark: #{$bazi-metal-dark};
  --accent-light: #{$bazi-metal-light};
  --bg: #{$bazi-water};
  --fire: #{$bazi-fire};

  // Glass morphism
  --glass-bg: rgba(255, 255, 255, #{$bazi-glass-bg-alpha});
  --glass-blur: #{$bazi-glass-blur};

  // Shadows
  --glow: 0 0 30px rgba(#{red($bazi-glow-color)}, #{green($bazi-glow-color)}, #{blue($bazi-glow-color)}, #{$bazi-glow-alpha});
}
```

**Note:** CSS custom property names are yours to choose. This repo provides the SCSS vocabulary, not the CSS API. Use `--gold`, `--color-accent`, `--primary` — whatever fits your project.

## Available Tokens

### Core Palette (`_bazi-core.scss`)

| Token | Default | Element | Role |
|-------|---------|---------|------|
| `$bazi-metal` | `#C9A882` | 金 Metal | Primary accent, CTAs, hovers |
| `$bazi-metal-dark` | `#B89968` | | Darker variant (hover states) |
| `$bazi-metal-light` | `#E8C8A0` | | Lighter variant (dark mode) |
| `$bazi-metal-subtle-alpha` | `0.20` | | Subtle background overlays |
| `$bazi-water` | `#1E4B8C` | 水 Water | Backgrounds, depth, foundation |
| `$bazi-water-dark` | `#19437B` | | Deeper variant |
| `$bazi-water-light` | `#5B8FD9` | | Lighter variant |
| `$bazi-water-subtle-alpha` | `0.08` | | Subtle backgrounds |
| `$bazi-fire` | `#F59E0B` | 火 Fire | Dynamic elements, click states |
| `$bazi-fire-glow-alpha` | `0.25` | | Fire glow intensity |

### Glass Morphism (`_bazi-glass.scss`)

| Token | Default | Usage |
|-------|---------|-------|
| `$bazi-glass-bg-alpha` | `0.03` | Background transparency |
| `$bazi-glass-bg-hover-alpha` | `0.06` | Hover state transparency |
| `$bazi-glass-border-alpha` | `0.08` | Border transparency |
| `$bazi-glass-border-hover-alpha` | `0.3` | Border hover (gold-tinted) |
| `$bazi-glass-blur` | `20px` | Backdrop blur |
| `$bazi-glass-blur-light` | `10px` | Lighter blur variant |

### Shadows (`_bazi-shadows.scss`)

| Token | Default | Usage |
|-------|---------|-------|
| `$bazi-glow-color` | `$bazi-metal` | Base glow colour (follows Metal) |
| `$bazi-glow-alpha` | `0.15` | Standard glow intensity |
| `$bazi-glow-hover-alpha` | `0.25` | Hover glow intensity |
| `$bazi-glow-subtle-alpha` | `0.1` | Subtle glow |
| `$bazi-glow-intense-alpha` | `0.3` | Intense glow (focused states) |
| `$bazi-fire-glow-color` | `$bazi-fire` | Fire glow colour |

### Typography (`_bazi-typography.scss`)

| Token | Default | Usage |
|-------|---------|-------|
| `$bazi-weight-light` | `300` | Light text |
| `$bazi-weight-normal` | `400` | Body text |
| `$bazi-weight-medium` | `500` | Emphasis |
| `$bazi-weight-semibold` | `600` | Subheadings |
| `$bazi-weight-bold` | `700` | Headings |
| `$bazi-lh-tight` | `1.2` | Headings, compact text |
| `$bazi-lh-snug` | `1.4` | Subheadings |
| `$bazi-lh-normal` | `1.6` | Body text |
| `$bazi-lh-relaxed` | `1.8` | Spacious reading |

## Current Consumers

| Site | Mood | Gold | Submodule Path |
|------|------|------|---------------|
| [blog.enkr1.com](https://blog.enkr1.com) | 内蕴金 — muted, earthy | `#C9A882` | `themes/stack/assets/scss/bazi/` |
| [enkr1.github.io/platforms](https://enkr1.github.io/platforms/) | 旭日金 — warm, bright | `#E8A848` | `scss/bazi/` |

## Design Rules

1. **ONE accent** — Metal (`$bazi-metal`) is the only accent colour
2. **All hovers** use gold — never blue or cyan as hover accent
3. **Glass borders** — subtle silver base, gold-tinted on hover
4. **Glows** — always gold-tinted (derived from `$bazi-glow-color`)
5. **No competing accents** — if you need a secondary colour, use Water subtly

## What This Repo Does NOT Include

- **Font families** — each site has its own (Inter, Poppins, Cormorant Garamond, etc.)
- **Font size scales** — different base units per site (1.6rem vs 1rem)
- **Layout tokens** — card padding, section spacing, breakpoints are site-specific
- **Light/dark mode logic** — some sites are dark-only, others have both
- **Component tokens** — cards, articles, blockquotes belong in each project
- **CSS custom property names** — use whatever naming fits your project

## Updating Tokens

1. Edit the SCSS files in this repo
2. Commit and push
3. In each consumer project:
   ```bash
   cd path/to/bazi-submodule
   git pull origin main
   cd ../..
   git add path/to/bazi-submodule
   git commit -m "chore: update bazi colour tokens"
   ```

## Licence

Personal use. Part of ENKR's design system.
