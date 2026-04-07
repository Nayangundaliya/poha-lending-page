# Design System Specification: Editorial Organicism

## 1. Overview & Creative North Star
**Creative North Star: The Modern Agrarian**
This design system moves away from the sterile, grid-locked nature of traditional e-commerce and toward a "High-End Editorial" experience. It treats the interface like a premium culinary magazine—where white space is intentional, photography is hero, and the layout breathes.

To break the "template" look, we employ **Organic Asymmetry**. Elements should never feel perfectly boxed; instead, we use overlapping images (e.g., a bowl of Poha breaking the container edge) and high-contrast typography scales. The goal is to make the user feel they are browsing a curated lifestyle, not just a product list.

---

## 2. Colors: The Palette of the Earth
Our palette is rooted in the ingredients of the perfect Poha—turmeric, coriander, and soft grain.

### Tonal Hierarchy
- **Primary (`#785a00` / `primary`):** The deep, cooked turmeric gold. Use for key actions and branding.
- **Secondary (`#3e6a00` / `secondary`):** The fresh coriander green. Used for "Healthy" callouts and nutritional highlights.
- **Background (`#faf9f6` / `background`):** A soft, "not-quite-white" that feels like handmade paper.

### The "No-Line" Rule
**Explicit Instruction:** Prohibit 1px solid borders for sectioning. Boundaries must be defined solely through background color shifts or tonal transitions. 
*   *Example:* A product description section using `surface-container-low` (#f4f3f0) sitting directly on a `surface` (#faf9f6) background.

### Surface Hierarchy & Nesting
Treat the UI as physical layers.
*   **Level 0 (Base):** `surface`
*   **Level 1 (Sections):** `surface-container-low`
*   **Level 2 (Cards):** `surface-container-lowest` (pure white) to create a "lifted" appearance without heavy shadows.

### The "Glass & Gradient" Rule
For floating headers or navigation, use Glassmorphism. Apply `surface` with 80% opacity and a `20px` backdrop-blur. For Hero CTAs, use a subtle radial gradient from `primary` (#785a00) to `primary_container` (#fbc223) to give the button a "glow" that feels appetizing and sun-drenched.

---

## 3. Typography: The Editorial Voice
We pair a sophisticated serif with a highly legible sans-serif to balance heritage with modernity.

- **Headings (Noto Serif):** Playful yet professional. The `display-lg` (3.5rem) should be used for evocative food copy, while `headline-md` (1.75rem) serves as the primary structural guide. The serif adds a "chef’s touch" to the brand.
- **Body & UI (Plus Jakarta Sans):** Modern and airy. We use `body-lg` (1rem) for product descriptions to ensure a premium reading experience. `label-md` is reserved for micro-copy and functional UI elements.

**Editorial Rule:** Always lead with a Serif heading. It establishes the "Premium" tone before the user reads a single word of functional text.

---

## 4. Elevation & Depth
We eschew the "standard web shadow" in favor of environmental lighting.

- **The Layering Principle:** Depth is achieved by stacking. Place a `surface-container-lowest` card on a `surface-container-low` background. This creates a natural, soft separation that mimics the way light hits layered paper.
- **Ambient Shadows:** When a floating element (like a "Add to Cart" sheet) is required, use a `32px` blur with 6% opacity, tinted with `#251a00`. This feels like a natural shadow cast by sunlight, not a digital drop shadow.
- **The "Ghost Border":** If a border is required for accessibility, use the `outline-variant` (#d4c5ab) at **15% opacity**. Never use 100% opaque lines; they disrupt the organic flow.

---

## 5. Components

### Buttons
- **Primary:** High-pill shape (`rounded-full`). Background: `primary`. Text: `on-primary` (Bold).
- **Secondary:** `surface-container-highest` background with `on-surface` text. No border.
- **Micro-Interaction:** On hover, primary buttons should transition to `primary_container` with a subtle elevation increase via an ambient shadow.

### Cards (The "Food Hero" Card)
- **Styling:** `rounded-xl` (1.5rem) corners. 
- **Rule:** Forbid divider lines. Separate the product title from the price using a `1.5rem` vertical gap.
- **Photography:** Images should have a subtle `inner-shadow` or be "cut out" to overlap the card edges, breaking the square frame.

### Chips (Dietary Tags)
- **Selection Chips:** Use `secondary_container` (#b9f079) with `on-secondary-container` (#416e00). These should look like fresh leaves. Use `rounded-md` (.75rem).

### Input Fields
- **Background:** `surface-container-low`.
- **Active State:** Instead of a thick border, use a `2px` bottom-bar in `primary` (#785a00) and a subtle shift in background color to `surface-container-high`.

### Recipe Progress Indicators
- A bespoke component using a custom "grain" icon. Completed steps use `secondary` green; active steps use `primary` turmeric yellow.

---

## 6. Do’s and Don’ts

### Do
*   **Do** use asymmetrical margins. If the left margin is 2rem, try a right margin of 4rem for editorial sections.
*   **Do** use high-quality, "top-down" macro photography of Poha. The texture of the flattened rice is our most important visual asset.
*   **Do** use `rounded-xl` for large imagery to maintain the "Soft & Friendly" vibe.

### Don't
*   **Don't** use pure black (#000000) for text. Use `on-surface` (#1a1c1a) to keep the contrast soft and appetizing.
*   **Don't** use sharp 90-degree corners. Everything in nature is rounded; our UI should be too.
*   **Don't** use "Standard" 12-column grids for everything. Allow elements to float and overlap to create a sense of artisanal craft.
*   **Don't** use heavy dividers. If you feel the need for a line, try a 1px gap of `background` color instead.