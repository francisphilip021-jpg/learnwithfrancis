# AI Build Prompt — S. Philip Francis Portfolio Website

Copy everything below into your AI website/code builder (Claude Code, v0, Cursor, etc.) as a single prompt.

---

## PROMPT

Build a premium, dark-themed, single-page personal portfolio website in HTML/CSS/JS (or React + Tailwind, if the tool defaults there) for a graphic designer. The site should feel like a high-end creative agency's showcase, not a generic template.

### Identity
- **Name:** S. Philip Francis
- **Title:** Graphic Designer & Visual Creative
- **Logo mark:** `PF.` (expandable to "PHILIP FRANCIS" on hover/desktop nav)

### Creative Direction
"Luxury design studio × modern graphic designer portfolio × futuristic editorial website."
Bold. Minimal. Cinematic. Premium. Let the portfolio work carry the visual weight — text is secondary to imagery. Use a dark, sophisticated aesthetic inspired by high-end Dribbble/agency showcases (asymmetric grids, oversized type, generous negative space) — original layout, not a copy of any single reference.

### Color Palette
| Role | Value |
|---|---|
| Base black | `#080808` |
| Charcoal | `#111111` |
| Text white | `#F5F5F5` |
| Accent (electric blue) | `#1683FF` |
| Muted gray | `#8A8A8A` |

### Typography
Bold modern sans-serif — **Space Grotesk**, **Sora**, **Inter**, or **Manrope**. Oversized headings, tight letter-spacing, strong hierarchy (huge display type for hero/section titles, restrained body copy).

### Global Interaction Language
Smooth scrolling · scroll-triggered text/image reveals · magnetic buttons · cursor-following glow · animated nav underline · subtle parallax · smooth page/section transitions. Polished, not excessive.

---

### 1. Navigation (sticky, minimal)
- Logo: `PF.`
- Links: HOME · ABOUT · WORK · SERVICES · RESUME · CONTACT
- CTA button: **LET'S WORK TOGETHER**
- Mobile: hamburger menu, full-screen overlay nav

### 2. Hero (full-screen)
- H1: **S. PHILIP FRANCIS**
- Subhead: **GRAPHIC DESIGNER & VISUAL CREATIVE**
- Supporting line: *"Designing bold visuals, meaningful identities and creative experiences that make brands stand out."*
- CTAs: **VIEW MY WORK** / **LET'S COLLABORATE**
- Social icons: Behance, Instagram, LinkedIn, Dribbble
- Background: subtle grain texture, soft glow, slow-moving gradient, minimal floating geometric shapes — restrained, never busy

### 3. About (editorial style)
- Heading: **"DESIGN IS MORE THAN HOW IT LOOKS."**
- Body: *"I'm Philip Francis, a graphic designer passionate about turning ideas into visually powerful experiences. From advertising posters and branding to social media creatives and digital artwork, I enjoy experimenting with typography, composition, color and visual storytelling."*
- Stats row: `03+ Design Tools` · `10+ Creative Projects` · `01+ Professional Internship` · `100% Creative Passion`

### 4. Skills (interactive)
Sophisticated animated cards or progress indicators for: Photoshop, Illustrator, Figma, CorelDRAW, Canva, Branding, Poster Design, Typography, Photo Manipulation.

### 5. Selected Work (main focus — asymmetric grid)
Heading: **"SELECTED WORK"**

Each card shows image, title, category, year, short description. Hover: image zoom, title shift, blue-accent reveal, arrow animation, smooth cursor interaction. Clicking opens a case-study modal/page with hero image, overview, design objective, creative direction, typography, color palette, final design, and gallery.

Projects (12):
1. Rolex — Luxury Watch Campaign — Poster Design
2. GT3RS — Automotive Advertising — Poster Design
3. Audi RS6 — Automotive Campaign — Advertising Design
4. RC 200 Motorcycle — Showroom Campaign — Advertising Design
5. Luxury Hall Design
6. Herbal Shampoo — Advertisement
7. Biryani — Advertisement
8. Shoe — Advertisement
9. Aari Works — Creative
10. Time To Travel — Campaign
11. House Sale — Poster
12. Social Media Creative Designs (set)

*(Use styled placeholder frames with title/category labels for now — real images to be swapped in later.)*

### 6. Services
Heading: **"WHAT I DO"**
1. **GRAPHIC DESIGN** — Creative visual solutions for brands, campaigns and digital platforms.
2. **POSTER DESIGN** — Bold promotional posters designed to grab attention.
3. **BRANDING** — Visual identity systems that create memorable brands.
4. **SOCIAL MEDIA DESIGN** — Modern social media creatives designed for engagement.
5. **ADVERTISING DESIGN** — High-impact advertising visuals for products and campaigns.
6. **PHOTO MANIPULATION** — Creative compositions and cinematic visual artwork.

### 7. Resume (timeline)
- **Education:** B.E. Mechanical Engineering — Loyola Institute of Technology, Thovalai
- **Experience:** Internship — NIM Technologies (mention exposure to network systems/coursework where relevant)
- **Skills:** Photoshop, Illustrator, Figma, CorelDRAW, Canva
- Button: **DOWNLOAD RESUME**

### 8. Contact (strong closing CTA)
- Heading: **"HAVE A PROJECT IN MIND?"**
- Subtext: *"Let's turn your idea into something visually unforgettable."*
- Buttons: **START A PROJECT** / **EMAIL ME**
- Links: Email, LinkedIn, Behance, Instagram

### 9. Footer
- `PF.` · © 2026 S. Philip Francis. All Rights Reserved. · "Designed & Crafted by Philip Francis"

---

### Technical Requirements
- Fully responsive: cinematic desktop layout → adapted tablet grid → clean single-column mobile with hamburger nav
- Semantic HTML, SEO-friendly structure, accessible color contrast, full keyboard navigation
- Lazy-loaded, optimized, responsive images
- Fast-loading, smooth 60fps animations (avoid animating layout-heavy properties)

