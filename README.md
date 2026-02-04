# Cursor Landing Page Clone

A pixel-perfect recreation of the [Cursor](https://cursor.com) landing page for **Web Dev Cohort 2026** assignment.

## Live Demo

[View Live Site](#) *(Add your hosted URL here)*

## Screenshots

![Hero Section](screenshots/hero.png)
![Features Section](screenshots/features.png)
![Testimonials](screenshots/testimonials.png)

*(Add your screenshots to a `screenshots/` folder)*

---

## Sections Recreated

| # | Section | Description |
|---|---------|-------------|
| 1 | **Top Navigation Bar** | Logo, nav links (Features, Enterprise, Pricing, Resources), Sign in & Download buttons |
| 2 | **Hero Section** | Main headline, CTA button, large IDE product screenshot with code diff demo |
| 3 | **Trusted By / Logos** | 8 company logos (Stripe, OpenAI, Linear, Datadog, NVIDIA, Figma, Ramp, Adobe) |
| 4 | **Feature Sections (3 blocks)** | Agent, Tab Autocomplete, Ecosystem - two-column layouts with alternating positions |
| 5 | **Feature Cards Section** | "Stay on the frontier" - 3 cards (Models, Codebase understanding, Enterprise) |
| 6 | **Testimonials** | 6 quote cards with avatars, names, and roles |
| 7 | **Use Cases / Stories** | "Recent highlights" - 3 blog post cards with categories and dates |
| 8 | **Changelog / Updates** | 4 changelog entries with version labels and dates |
| 9 | **Team / About** | Large team photo with heading and "Join us" CTA |
| 10 | **Final CTA** | "Try Cursor now" with centered Download button |
| 11 | **Footer** | 5-column navigation (Product, Resources, Company, Legal, Connect) + copyright |

---

## Fonts Used

| Font | Usage | Source |
|------|-------|--------|
| **Inter** | Primary UI font (weights: 300, 400, 500) | Google Fonts |
| **JetBrains Mono** | Code/monospace text | Google Fonts |

```css
--font-sans: 'Inter', system-ui, Helvetica Neue, Helvetica, Arial, sans-serif;
--font-berkeley-mono: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
```

---

## Colors Used

### Theme Colors
| Color | Hex | Usage |
|-------|-----|-------|
| Background | `#14120b` | Page background |
| Foreground | `#edecec` | Primary text |
| Card Background | `#1b1913` | Card surfaces |
| Card Background 02 | `#201e18` | Secondary card surfaces |
| Card Background 03 | `#26241e` | Tertiary surfaces |
| Accent | `#f54e00` | Orange accent color |

### Text Colors
| Color | Value | Usage |
|-------|-------|-------|
| Primary | `var(--color-theme-fg)` | Main text |
| Secondary | `60% opacity` | Descriptions |
| Tertiary | `40% opacity` | Meta text |

### Border Colors
| Color | Value | Usage |
|-------|-------|-------|
| Border 01 | `2.5% opacity` | Subtle borders |
| Border 02 | `10% opacity` | Card borders |
| Border 03 | `60% opacity` | Strong borders |

---

## CSS Variables Reference

```css
:root {
    /* Colors */
    --color-theme-bg: #14120b;
    --color-theme-fg: #edecec;
    --color-theme-card-hex: #1b1913;
    --color-theme-accent: #f54e00;
    
    /* Typography */
    --text-xs: .75rem;
    --text-sm: .875rem;
    --text-base: 1rem;
    --text-lg: 2.25rem;
    --text-xl: 3.25rem;
    --text-2xl: 4.5rem;
    
    /* Spacing */
    --spacing: .25rem;
    --radius-xs: 4px;
    --radius-md: 8px;
    
    /* Layout */
    --site-header-height: 52px;
    --max-width-container: 1380px;
}
```

---

## Project Structure

```
cursor-landing-page/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── images/
│   └── Cursor_Icon_6.jpeg  # Favicon
├── screenshots/        # Add your screenshots here
└── README.md           # This file
```

---

## Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Flexbox, Grid
- **Google Fonts** - Inter & JetBrains Mono

---

## Constraints Met

- [x] HTML and CSS only
- [x] No JavaScript
- [x] No TailwindCSS
- [x] No animations
- [x] Desktop-only (no responsive design required)
- [x] Images from original website
- [x] Matching fonts, colors, and layout

---

## How to Run Locally

```bash
# Clone the repository
git clone https://github.com/YEDASAVG/cursor-landing-page.git

# Navigate to project
cd cursor-landing-page

# Open in browser
open index.html

# Or use a local server
python3 -m http.server 8080
# Then visit http://localhost:8080
```

---

## Brand Assets Source

- [Brandfetch - Cursor](https://brandfetch.com/cursor.com)
- [Cursor.com](https://cursor.com)

---

## Author

**Your Name**  
Web Dev Cohort 2026

---

## License

This project is for educational purposes only. All brand assets belong to Cursor/Anysphere Inc.
