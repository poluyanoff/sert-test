# Design Guidelines (Project Snapshot)

Source: `index.html` (single-page HTML/CSS/JS).  
Scope: visual styles, components, animations, and interactions as implemented.

## Typography
- **Font family**: `"Manrope", "Onest", "Segoe UI", system-ui, sans-serif`
- **Base text color**: `#13151d` (`--text`)
- **Muted text color**: `#62697a` (`--muted`)
- **Header / hero title**:
  - Selector: `.hero h1`
  - Size: `clamp(34px, 4vw, 54px)`
  - Line-height: `1.05`
  - Letter-spacing: `-0.6px`
  - Margin: `0 0 16px`
- **Section title**:
  - Selector: `.section-title`
  - Size: `clamp(28px, 3vw, 40px)`
  - Letter-spacing: `-0.4px`
  - Margin: `0 0 16px`
  - Align: center
- **Section lead**:
  - Selector: `.section-lead`
  - Size: `17px`
  - Color: `#62697a`
  - Margin: `0 auto 28px`
  - Max-width: `760px`
- **Problem title**:
  - Selector: `.problem-title`
  - Size: `clamp(34px, 4vw, 50px)`
  - Line-height: `1.05`
  - Letter-spacing: `-0.6px`
- **Problem eyebrow**:
  - Selector: `.problem-eyebrow`
  - Size: `12px`
  - Weight: `700`
  - Letter-spacing: `2px`
  - Color: `#2b8cff`
- **Solution card heading**:
  - Selector: `.solution-card strong`
  - Size: `26px`
  - Weight: `700`
  - Letter-spacing: `-0.2px`
  - Margin: `0 0 8px`
- **Problem card heading**:
  - Selector: `.problem-block h3`
  - Size: `26px`
  - Margin: `0 0 8px`
- **Benefit heading**:
  - Selector: `.benefit strong`
  - Size: `22px`
  - Weight: `700`
- **Benefit body**:
  - Selector: `.benefit p`
  - Margin-top: `8px`
  - Color: `#62697a`
- **CTA heading**:
  - Selector: `.cta h2`
  - Size: `clamp(30px, 3.2vw, 44px)`
  - Margin: `0 0 16px`
- **Small text**:
  - `.hero-benefits`: `14px`, weight `600`, color `#7c8494`
  - `.footer-note`: `14px`, color `#9aa1b2`

## Colors
### Core Tokens (CSS Variables)
- `--bg`: `#ffffff`
- `--text`: `#13151d`
- `--muted`: `#62697a`
- `--line`: `#e5e7ec`
- `--card`: `#ffffff`
- `--shadow`: `0 18px 40px rgba(16, 24, 40, 0.08)`
- `--radius-lg`: `32px`
- `--radius-md`: `22px`
- `--accent`: `#2b8cff`
- `--accent-2`: `#7b6cff`
- `--accent-3`: `#ff9d3a`
- `--accent-4`: `#5dc55a`

### Global/Surface Colors
- **Body background**: `#ffffff` (default), transitions to `#f4f5f7` on scroll (`body.scrolled`).
- **Header blur background**: `rgba(246, 247, 249, 0.9)`
- **Footer background**: `#0f1117`, text `#f2f4f8`

### Component Palettes
- **Primary button**: bg `#2b8cff`, text `#ffffff`, shadow `0 12px 24px rgba(43, 140, 255, 0.25)`
- **Ghost button**: bg `#ffffff`, border `#e5e7ec`, text `#2b8cff`
- **Hero image shadow**: `0 30px 60px rgba(16, 24, 40, 0.18)`
- **Certificate card**: bg `#f7f8ff`, border `#e8ebf6`
- **Problem cards**: bg `#f4f5f7` (no shadow)
- **Problem impact block**: bg `#fff4e5`, text `#5c4a2a`
- **Bento neutral**: bg `#f4f5f7`
- **Bento accent**:
  - Blue: `#2b8cff` with text `#e6f0ff`
  - Violet: `#7b6cff` with text `#ece9ff`
  - Orange: `#ff9d3a` with text `#fff1df`
- **Category icon palettes**:
  - Blue: bg `#e9f2ff`, icon `#2b8cff`
  - Violet: bg `#efeaff`, icon `#7b6cff`
  - Teal: bg `#e8fbf7`, icon `#18a79a`
  - Green: bg `#e8f7ee`, icon `#3aa55c`
  - Amber: bg `#fff4e5`, icon `#ff9d3a`
  - Rose: bg `#ffeef4`, icon `#e86aa3`
- **Benefit icon**: bg `#ecf7ee`, icon `#2f9e4f`

## Spacing & Layout
- **Page top padding**: `.page { padding-top: 84px; }`
- **Wrap**: max-width `1180px`, padding `0 24px 120px`
- **Section spacing**: `.section { margin-top: 70px; }`
- **Grids**:
  - `.grid-2` = 2 columns, gap `18px`
  - `.grid-3` = 3 columns, gap `18px`
  - `.grid-4` = 4 columns, gap `18px`
- **Hero spacing**:
  - `gap: 28px`, `padding: 12px 0 20px`, text centered
- **Bento grid**: 6 columns, gap `18px`; responsive to 1 column on mobile
- **CTA grid**: 2 columns, gap `18px`
- **Benefits grid**: 2 columns, gap `26px`
- **Steps grid**: 3 columns, gap `18px`
- **Cards radius**:
  - Primary cards: `22px`–`28px`
  - Large blocks: `36px`–`44px`

## Components
### Header / Navigation
- **Fixed header** with blur: `.header` fixed top, `backdrop-filter: blur(14px)`
- Nav text: `14px`, color `#5c6475`

### Buttons
- Base: `.btn` inline-flex, radius `999px`, font `15px`, transition `transform 0.2s ease, box-shadow 0.2s ease`
- Primary: `.btn-primary` blue, white text, shadow
- Ghost: `.btn-ghost` white with border

### Cards
- **Category card**: white background, border `#e6e8f1`, shadow `0 10px 24px rgba(12,16,30,0.06)`
- **Problem block**: light gray `#f4f5f7`, no shadow, min-height `170px`, center-aligned text
- **Solution card**: white with subtle border and shadow, centered content
- **Bento item**: rounded, neutral bg `#f4f5f7` or accent colors, hover scale
- **Benefit card**: white with shadow, left icon
- **Step card**: white or pastel variant
- **CTA card**: gray (`#f5f6f8`) or primary blue

### Certificate
- Card with gradient amount pill, meta sub-cards, branded look

### Footer
- Dark background, simple text placeholders

## Animations
- **Fade-up on scroll**: `.fade-up` uses opacity + translateY with transition `0.6s ease`.
- **Bento hover**: `transform: translateY(-4px) scale(1.01); box-shadow: 0 16px 28px rgba(16,24,40,0.12)`.
- **Body background**: transitions via class `body.scrolled`.

## Interactions
- **Scroll**:
  - `IntersectionObserver` adds `is-visible` to `.fade-up` when entering viewport (threshold `0.15`).
  - Adds `body.scrolled` once scrollY exceeds `hero.offsetHeight - 80`.
- **Buttons**: no JS, purely CSS hover/active via transitions.
- **Lucide Icons**: loaded from CDN (`https://unpkg.com/lucide@latest`), initialized with `lucide.createIcons()`.

## Responsive Behavior
- Breakpoint: `max-width: 980px`
  - Grids collapse to 1 column
  - Header items stack
  - Certificate meta becomes single column
  - Bento grid collapses to 1 column

## Assets
- Hero image: `assets/elysian.png`
- Favicon: inline SVG data URL (gradient + “GC”).

---
Generated from current project state. Update this file after any design changes.
