# AI UI/UX Design Prompt Framework (5 Dimensions)

A structured prompt framework for building polished UIs with AI (`UI/UX Pro Max` style—usable in Google AI Studio Apps, Claude, or v0).

Structure every UI design prompt along **5 dimensions**:

1. **Pattern & Layout (Skeleton)** — Name the layout pattern for the product type:
   - **SaaS:** Hero + Features + Social Proof + CTA
   - **Micro-SaaS:** Minimal layout + live interactive demo
   - **Luxury E-Commerce:** Immersive gallery
   - **Fintech:** Conversion + trust signals (split hero, live stats)
   - **Analytics:** Bento grid
   - **Portfolio / Agency:** Storytelling + case studies

2. **Style & Aesthetic (Skin)** — Specify the exact visual language:
   - Glassmorphism (`backdrop-filter` blur, `rgba` layers)
   - Aurora UI (mesh gradients, soft glow)
   - Soft UI / Neumorphism 2.0
   - Linear / Vercel Dark (`#0A0A0A` bg, `#1A1A1A` cards, `#333` 1px borders)
   - Bento Grid (CSS Grid, `16–24px` gaps)
   - Liquid Glass, Brutalism, Y2K, Claymorphism, Minimalist Luxury, Cyberpunk, or Organic

3. **Color & Theme (Palette)** — Pick a palette by mood + enforce contrast rules:
   - **Trust:** Navy `#0F172A` / Blue `#0369A1`
   - **Vibrant Tech:** Indigo `#6366F1` / Emerald `#10B981`
   - **Luxury:** Stone `#1C1917` / Gold `#CA8A04`
   - **Healthcare:** Cyan `#0891B2` / Green `#059669`
   - **Playful:** Pink `#EC4899` / Purple `#8B5CF6`
   - **Dark Mode:** `#0A0A0A` bg, `#1A1A1A` surface, `#333` border
   - **Rules:** `60-30-10` ratio, WCAG AA `4.5:1` contrast, semantic tokens, ≤ 3 primary colors, avoid pure `#000` on `#FFF`.

4. **Typography (Voice)** — Pair heading + body + mono fonts by brand tone:
   - **Tech:** `Inter` + `Roboto` + `JetBrains Mono`
   - **Luxury:** `Playfair Display` + `Montserrat`
   - **Friendly:** `Poppins` + `Open Sans`
   - **Brutalist:** `Space Grotesk` + `IBM Plex`
   - **Editorial:** `Merriweather` + `Source Sans`

5. **Animations & Interactions (Soul)** — Define micro-interactions & timing:
   - **Buttons:** `scale(1.02)`, lift, ripple, glow, or border beam (`150–300 ms`, `cubic-bezier(0.4, 0, 0.2, 1)`).
   - **Focus Rings:** Visible `2–4px`, `3:1` contrast.
   - **Cards:** Lift + shadow, subtle 3D tilt, glow border, image zoom `1.05x`.
   - **Scroll Reveal:** `fade-up 20px`, `100 ms` stagger, trigger at `20%` in viewport, `600 ms ease-out`, optional parallax layers.
