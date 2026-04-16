# Design System Strategy: The Academic Atelier

This design system is a bespoke visual framework crafted for the **BizDogs** Live and Learning Community. It is designed to bridge the gap between high-level professional credibility and the warmth of a student-centered community. We are moving away from the "generic university portal" aesthetic to create a high-end, editorial experience that feels more like a premium business journal or an elite architectural monograph.

---

## 1. Creative North Star: The Academic Atelier
The "Academic Atelier" philosophy treats every digital interface as a curated exhibition. We prioritize **intentional asymmetry**, where large-scale typography and overlapping imagery break the rigid grid, suggesting a space that is both structured and creative. 

This system rejects the "box-within-a-box" mentality of standard UI. Instead, we use breathing room (generous whitespace) and sophisticated tonal shifts to guide the eye. It is authoritative enough to represent the University of Minnesota Duluth, yet agile enough to feel like a modern professional network.

---

## 2. Color & Surface Architecture
We utilize a palette of deep maroons, refined golds, and architectural neutrals. The goal is to use color to define space, not lines.

### The "No-Line" Rule
To maintain a high-end editorial feel, **1px solid borders are prohibited for sectioning.** Boundaries must be defined through background color shifts. Use `surface-container-low` for secondary sections and `surface-container-high` for interactive sidebars. 

### Surface Hierarchy & Nesting
Think of the UI as layers of fine paper. 
- **Base Layer:** `surface` (#f8f9fa)
- **Secondary Grouping:** `surface-container-low` (#f3f4f5)
- **Actionable Containers:** `surface-container-highest` (#e1e3e4)

### The Glass & Gradient Rule
For hero sections and primary CTAs, do not use flat colors. 
- **CTAs:** Apply a subtle linear gradient from `primary` (#51000d) to `primary_container` (#7a0019) at a 135-degree angle. This adds "soul" and depth.
- **Floating Elements:** Use Glassmorphism for navigation bars or floating action buttons. Use a semi-transparent `surface` color with a 12px-20px backdrop-blur to allow the content underneath to bleed through softly.

---

## 3. Typography: Typographic Rhythm
This system uses a dual-font approach to balance authority with accessibility.

- **Headings (Manrope):** A clean, modern sans-serif. Use `display-lg` (3.5rem) with tight letter-spacing (-0.02em) for an authoritative, editorial impact.
- **Body (Public Sans):** A neutral, highly readable typeface. Use `body-lg` (1rem) for long-form reading. 
- **Hierarchy as Identity:** Use high-contrast sizing. A `display-md` headline should sit comfortably next to `label-md` metadata to create a "Big and Small" rhythm that feels intentional and designed, not just "inputted."

---

## 4. Elevation & Depth: Tonal Layering
We achieve depth through light and tone, never through heavy shadows or dark lines.

- **The Layering Principle:** Place a `surface-container-lowest` (#ffffff) card on top of a `surface-container` (#edeeef) background. This creates a soft, natural lift without a single pixel of CSS shadow.
- **Ambient Shadows:** When a floating state is required (e.g., a modal), use an ultra-diffused shadow: `box-shadow: 0 20px 40px rgba(25, 28, 29, 0.05);`. The shadow color is a tinted version of `on-surface`, making it feel like ambient light in a room.
- **The Ghost Border:** If a container needs an edge for accessibility (e.g., an input field), use `outline-variant` (#e0bfbe) at 20% opacity. It should be felt, not seen.

---

## 5. Components

### Buttons
- **Primary:** Gradient fill (`primary` to `primary_container`). White text. Border-radius: `md` (0.375rem).
- **Secondary:** Transparent with a `primary` label and a `Ghost Border` (outline-variant at 20%).
- **Interaction:** On hover, the primary button should shift slightly in tonal depth (use `on_primary_container`).

### Cards & Lists
- **Prohibition:** Do not use divider lines between list items. Use 16px or 24px of vertical white space from our spacing scale to define separation.
- **Layout:** Cards should use `surface-container-low` with no border. For an editorial look, allow images within cards to bleed to the edges or overlap the card boundary slightly.

### Input Fields
- **Style:** Use a "Surface Fill" approach. Background: `surface-container-highest`.
- **States:** No heavy borders on focus. Instead, use a 2px bottom-bar of `primary` or a subtle glow using the `surface_tint` color.

### Special Component: The Mentor Spotlight
Specifically for this community context, create a "Spotlight" card using `secondary_container` (#fecb32) with `on_secondary_container` text. This breaks the maroon/white dominance and highlights community members with a prestigious, "gold-standard" feel.

---

## 6. Do’s and Don'ts

### Do:
- **Use generous whitespace:** If a section feels "tight," double the padding. Editorial design breathes.
- **Embrace asymmetry:** Align a heading to the left and a CTA to the far right, leaving the center open for a background texture or image.
- **Use Tonal Shifts:** Rely on the difference between `surface` and `surface-container` for all layout logic.

### Don’t:
- **Don't use 100% black:** Always use `on_surface` (#191c1d) for text to keep the "ink on paper" feel.
- **Don't use dividers:** If you feel the need to "separate" two things, use 32px of empty space instead.
- **Don't use standard shadows:** Never use the default browser `0 2px 4px rgba(0,0,0,0.5)`. It destroys the premium feel. Use our Ambient Shadow spec.
- **Don't use "Full" roundedness for everything:** Save `full` (9999px) for chips or small tags only. Use `md` (0.375rem) for cards and buttons to maintain a professional, collegiate structure.