# Design System Document: FAR (Find A Role)

## 1. Overview & Creative North Star: "The Career Curator"

This design system is engineered to transform the chaotic process of job hunting into a refined, editorial experience. We are moving away from the "utility-first" clutter of traditional job boards toward a **Creative North Star of "The Career Curator."** 

This system treats every job listing not as a data entry, but as a premium invitation. We achieve this through:
*   **Intentional Asymmetry:** Breaking the standard grid with staggered card layouts and varied typography scales.
*   **Tonal Depth:** Replacing harsh lines with physical layering and light-refraction principles (Glassmorphism).
*   **Breathing Room:** Using aggressive whitespace to allow high-value information to "speak" without competition.

---

## 2. Colors

Our palette is anchored in a sophisticated light blue foundation, punctuated by functional vibrant accents that guide the eye with surgical precision.

### The Palette (Material Design 3 Logic)
*   **Primary (`#006094`):** Use for high-authority actions. Apply subtle gradients from `primary` to `primary_container` on large buttons to add "soul."
*   **Secondary/CTA (`#815100`):** Specifically for "Requirements" and "Apply" triggers. This amber tone should feel like an alert that invites, rather than warns.
*   **Tertiary/Status (`#006947`):** Use for positive status badges (e.g., "Matched," "New," "Active").
*   **Surface Foundation (`#f1f7ff`):** The canvas. All light blue background shifts should feel cool and airy.

### The "No-Line" Rule
**Explicit Instruction:** Do not use 1px solid borders to section content. Boundaries must be defined solely through:
1.  **Background Shifts:** Place a `surface_container_lowest` card on a `surface` background.
2.  **Tonal Transitions:** Use `surface_container_low` for secondary sections (like job descriptions) to nest them within a primary view.

### Signature Textures
*   **Glassmorphism:** For floating navigation bars or mobile filters, use semi-transparent `surface` colors with a 12px-20px backdrop-blur. 
*   **The Gradient Lift:** Apply a linear gradient (45deg) using `primary_container` to `primary` for Hero CTAs. This creates a bespoke, non-template feel.

---

## 3. Typography

The typography strategy pairs the authoritative, geometric **Plus Jakarta Sans** for headings with the high-legibility, humanistic **Manrope** for data-heavy job details.

*   **Display (Plus Jakarta Sans):** Large, bold, and unapologetic. Used for landing page value propositions.
*   **Headline (Plus Jakarta Sans):** Medium-weight, high-contrast. Used for Job Titles to ensure they are the first thing a user "consumes."
*   **Body (Manrope):** Tight tracking, slightly increased line-height (1.6) to ensure long job descriptions remain readable on mobile.
*   **Label (Manrope):** All-caps for metadata (e.g., "TECH SKILLS") to create an editorial, tagged look.

---

## 4. Elevation & Depth

We eschew "flat" design in favor of **Tonal Layering**. The UI should feel like stacked sheets of fine, semi-translucent paper.

*   **The Layering Principle:** 
    *   **Level 0 (Background):** `surface` (`#f1f7ff`).
    *   **Level 1 (Sections):** `surface_container_low`.
    *   **Level 2 (Active Cards):** `surface_container_lowest` (Pure White).
*   **Ambient Shadows:** If a card must "float," use a shadow tinted with the `on_surface` color: `box-shadow: 0 10px 30px rgba(40, 47, 54, 0.05);`. Never use pure black/grey shadows.
*   **The Ghost Border:** If a separator is required for accessibility, use `outline_variant` at 15% opacity. High-contrast borders are strictly forbidden.

---

## 5. Components

### Cards & Lists
*   **Strict Rule:** No dividers. Use `spacing-lg` (1.5rem) or a subtle shift from `surface` to `surface_container_highest` to separate items.
*   **Job Cards:** Feature a `xl` (1.5rem) corner radius. Use `surface_container_lowest` for the background to make it pop against the light blue app canvas.

### Buttons
*   **Primary:** High-gloss gradient (`primary_container` to `primary`), `full` (pill) rounding.
*   **Secondary/Status:** Subtle teal/green highlights (`tertiary_container`) for non-actionable status indicators.
*   **CTA Accents:** Use "Requirements" chips in `secondary_container` (amber) to draw attention to candidate fit.

### Input Fields
*   **Search Bar:** Instead of a border, use a `surface_container_highest` background with a `sm` ambient shadow. On focus, transition to a `primary` ghost border (20% opacity).

### Skill Chips
*   **Style:** Low-contrast `surface_variant` background with `on_surface_variant` text. 
*   **Interaction:** On selection, transition to `primary` background with `on_primary` text.

---

## 6. Do’s and Don’ts

### Do
*   **Do** use vertical white space as a structural element.
*   **Do** utilize the `far |` logo badge as a persistent anchor in the top-left of the mobile header.
*   **Do** apply `backdrop-blur` to the bottom navigation bar to let job content bleed through subtly.
*   **Do** use the typography scale to create "asymmetric interest"—bold headers next to tiny, refined labels.

### Don’t
*   **Don’t** use 1px #CCCCCC borders. Ever.
*   **Don’t** use standard "drop shadows." Only use ambient, tinted blurs.
*   **Don’t** crowd the job card. If a card has more than 5 data points, use a "Read More" tonal shift.
*   **Don’t** use pure black (`#000000`) for text. Use `on_surface` (`#282f36`) for a softer, premium editorial feel.