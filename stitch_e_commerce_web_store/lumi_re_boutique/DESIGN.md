# Design System Document: The Editorial Retailer

## 1. Overview & Creative North Star: "The Digital Curator"

This design system moves beyond the transactional nature of e-commerce to embrace the feel of a high-end lifestyle magazine. Our Creative North Star is **"The Digital Curator."** We are not building a warehouse; we are building a gallery. 

To achieve this, the system breaks the "template" look through **intentional asymmetry** and **tonal layering**. We prioritize whitespace (breathing room) as a luxury commodity. By utilizing extreme typography scales—pairing massive, elegant display faces with tight, functional labels—we create a rhythmic hierarchy that guides the eye through a curated narrative rather than a rigid product grid.

---

## 2. Colors: Tonal Depth & The "No-Line" Rule

The palette is a sophisticated blend of warm grays (`#f8f9fa`) and muted charcoals (`#605f5f`). We avoid the "harshness" of pure black or the "flatness" of standard UI kits.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders to define sections. Layout boundaries must be established solely through background shifts. 
*   **Example:** A product description block in `surface-container-low` sitting atop a `surface` background.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers, like stacked sheets of fine heavy-weight paper.
*   **Base:** `surface` (#f8f9fa)
*   **Secondary Content:** `surface-container-low` (#f1f4f5)
*   **Feature Cards:** `surface-container-lowest` (#ffffff) for maximum "pop."
*   **Interactive Overlays:** `surface-container-highest` (#dee3e6)

### The "Glass & Gradient" Rule
To inject "soul" into the interface, use **Glassmorphism** for navigation bars and floating action menus. 
*   **Token Use:** Use `surface` at 70% opacity with a `24px` backdrop-blur. 
*   **Gradients:** For primary CTAs, utilize a subtle linear gradient from `primary` (#605f5f) to `primary-dim` (#545353) at a 135-degree angle. This prevents buttons from looking like flat "stickers" and gives them a tactile, pressed-ink quality.

---

## 3. Typography: The Editorial Scale

We pair the geometric sophistication of **Manrope** for headers with the high-utility legibility of **Inter** for commerce-heavy data.

*   **Display (Manrope):** Use `display-lg` (3.5rem) for hero titles. The tracking should be slightly tightened (-2%) to create a "locked-up" editorial feel.
*   **Headlines (Manrope):** `headline-md` (1.75rem) should be used for product category titles, emphasizing the "Curator" voice.
*   **Body (Inter):** `body-md` (0.875rem) is the workhorse. It provides a clean, neutral contrast to the expressive headlines.
*   **Labels (Inter):** `label-sm` (0.6875rem) in uppercase with 5% letter spacing should be used for "New Arrival" or "Limited Edition" tags to mimic luxury garment tagging.

---

## 4. Elevation & Depth: Atmospheric Layering

Traditional drop shadows are too "digital." We use **Ambient Shadows** and **Tonal Layering** to create a high-end feel.

### The Layering Principle
Depth is achieved by stacking. Place a `surface-container-lowest` card on a `surface-container-low` section. This creates a soft, natural lift that feels architectural rather than programmed.

### Ambient Shadows
When a floating element (like a "Quick Buy" modal) is required:
*   **Blur:** 40px – 60px.
*   **Opacity:** 4% – 8%.
*   **Color:** Use a tinted version of `on-surface` (#2d3335) rather than pure black to keep the shadows "airy."

### The "Ghost Border" Fallback
If accessibility demands a container edge, use a **Ghost Border**:
*   **Token:** `outline-variant` (#adb3b5).
*   **Opacity:** Strictly 10% to 20%. It should be felt, not seen.

---

## 5. Components: Practical Implementation

### Buttons
*   **Primary:** Background: `primary` (#605f5f) gradient; Text: `on-primary`; Radius: `md` (0.375rem).
*   **Tertiary (Editorial):** No background. Text: `primary`. Underline: 1px `primary` offset by 4px. This creates a "text link" feel common in high-fashion lookbooks.

### Cards & Lists
*   **Constraint:** Forbid the use of divider lines.
*   **Execution:** Use the Spacing Scale (24px - 32px) to separate items. Product cards should use `surface-container-lowest` with a `xl` (0.75rem) corner radius to feel soft and approachable.

### Input Fields
*   **Visual Style:** Subtle `surface-container-high` background. No border. On focus, transition to `surface-container-lowest` with a 1px `outline` (#767c7e).
*   **Helper Text:** Use `label-md` in `on-surface-variant` to maintain a quiet, helpful tone.

### Signature Component: The "Curated Float"
*   **Context:** Used for product image galleries.
*   **Style:** Images are placed in cards with asymmetrical padding (e.g., more padding at the bottom than the top) to create a "Polaroid" or gallery-mount effect.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use asymmetrical layouts for Hero sections (e.g., Text left-aligned, Image slightly offset to the right and overlapping the next section).
*   **Do** prioritize `surface-container-low` as the primary page background to make white `surface-container-lowest` cards appear premium.
*   **Do** use `manrope` for any text intended to carry brand "authority."

### Don't:
*   **Don't** use 100% opaque borders. They clutter the "Digital Curator" aesthetic.
*   **Don't** use standard "Material" shadows. Keep them diffused and tinted.
*   **Don't** cram content. If a section feels full, add 16px of vertical whitespace. In this system, space is luxury.
*   **Don't** use `error` (#a83836) in large blocks. Use it only for critical micro-copy to maintain the soft pastel-adjacent atmosphere.

---

## 7. Roundedness Scale
*   **DEFAULT:** `0.25rem` (Subtle, professional)
*   **MD:** `0.375rem` (Buttons, Inputs)
*   **XL:** `0.75rem` (Product Cards, Hero Containers)
*   **Full:** `9999px` (Pills, Selection Chips)

This system is designed to be felt as much as it is seen—providing a calm, high-end environment that encourages exploration and reinforces brand prestige.