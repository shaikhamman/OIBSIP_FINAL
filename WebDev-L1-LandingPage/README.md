# Landing Page — Brewly Coffee

**Track:** Web Development & Designing · **Level 1 · Task 1**

A polished, responsive static landing page for **Brewly**, a made-up specialty-coffee subscription brand. Built with **HTML5 and CSS3 only — no JavaScript**.

![Desktop](screenshots/desktop-hero.png)

## ▶️ How to run
Open `index.html` in any browser. Nothing to install.

## ✅ Feature checklist
| Requirement | How it's done |
|---|---|
| Sticky navbar, 3+ links | `position: sticky` header with 5 links + CTA. On mobile it becomes a **CSS-only hamburger menu** (checkbox trick, no JS) |
| Hero with headline, subheadline, CTA | Headline, subheadline, two CTAs, stats row and an animated CSS-drawn coffee cup |
| 2+ content sections | Features, How It Works, Pricing, Testimonials and a CTA banner |
| Footer with contact/social links | 4-column footer with contact, company and social links |
| Consistent colour palette | Colours stored as CSS custom properties in `:root` (espresso, caramel, cream, latte) |
| Responsive (Flexbox/Grid) | CSS Grid and Flexbox with breakpoints at 960px, 760px and 480px |
| No overlapping elements | Global `box-sizing: border-box`, deliberate padding and margins, `scroll-padding-top` for the sticky nav |
| 2+ font sizes | Playfair Display for headings (fluid `clamp()` sizes), Inter for body text |

## 📁 Files
```
index.html     – page markup (semantic HTML5)
style.css      – all styling, animations and responsive rules
screenshots/   – desktop-full.png, desktop-hero.png, mobile.png
```

## 🎥 Demo video checklist (Oasis Infobyte)
1. First 2 seconds: static title card with **your full name**, **Web Development & Designing**, and **Landing Page — Brewly Coffee**.
2. Then show the project working end-to-end.
3. Post it on LinkedIn, tag **Oasis Infobyte**, and add `#oasisinfobyte #webdevelopment #internship`.

---
*Built for the Oasis Infobyte Summer Internship Program (OIBSIP) — Web Development & Designing track.*
