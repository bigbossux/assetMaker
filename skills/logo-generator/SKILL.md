---
name: logo-generator
description: Generate professional SVG logos and high-end showcase images for a product/brand. Use when the user wants to (1) create a logo or icon, (2) generate logo design concepts from product information, (3) produce professional logo showcase presentations across multiple background styles, (4) export logos as SVG/PNG, or (5) iterate on logo designs. Supports geometric patterns, dot-matrix designs, line systems, and mixed compositions. Showcase images are generated via Atlas Cloud (with a Replicate fallback) — this is the paid step; see `generate-asset`'s cost discipline before running it.
---

# Logo Generator

Generate professional SVG logos and high-end showcase presentations for products and brands.

> If something goes wrong here that a future run of this plugin should know about, see `log-lesson` before moving on.

If the user hasn't already worked out the brand's visual direction (personality, palette, typography, mood), run `brand-identity` first — its output (identity strategy statement, color palette, typography, imagery style) directly feeds Phase 1 below instead of you guessing at design preferences from scratch.

## Workflow

### Phase 1: Information Gathering (free)

Collect essential information from the user, or pull it from a prior `brand-identity` brief if one exists:

1. **Product/Brand Name** (required)
2. **Industry/Category** (e.g., AI, fintech, design tools)
3. **Core Concept** (e.g., connection, flow, security, simplicity)
4. **Design Preferences**:
   - Style: minimal/complex, geometric/organic
   - Color preference: monochrome/specific colors
   - Mood: cold/warm, professional/friendly

Ask concise questions to gather this information. Don't overwhelm the user with too many questions at once.

### Phase 2: Pattern Matching & SVG Generation (free)

1. **Generate at least 6 design variants** based on `references/design_patterns.md`
   - Match patterns to product characteristics
   - Use different pattern types and combinations for diversity
   - Include both single-pattern and mixed-pattern compositions
   - Vary complexity levels (simple geometric to layered compositions)
   - Each variant should feel distinctly different, not just parameter tweaks
   - Explain the design rationale for each variant

2. **Generate SVG code** for each variant
   - Use `viewBox="0 0 100 100"` for easy scaling
   - Keep code clean and well-structured
   - Use `currentColor` for flexible color control
   - Add subtle animations for web display (optional)

3. **Create an interactive showcase webpage**
   - Display all 6+ logo variants in a grid layout
   - Use the template from `assets/showcase_template.html`
   - Include hover effects and smooth transitions
   - Add design rationale for each variant

This whole phase — and the iteration in Phase 3 — costs nothing. Don't touch Atlas Cloud until the user has actually picked a direction in Phase 4.

### Phase 3: Iteration & Refinement (free)

- Select favorite variants (narrow down from 6+ to 2-3)
- Adjust specific parameters (size, spacing, rotation)
- Combine elements from different variants
- Change colors or add gradients
- Generate additional variants exploring specific directions

Make targeted adjustments based on feedback. Don't regenerate everything unless requested.

### Phase 4: High-End Showcase Generation (paid — Atlas Cloud, Replicate fallback)

Once the user selects a preferred logo direction:

1. **Export SVG to PNG** — `scripts/svg_to_png.py <file.svg>` (default 1024x1024, transparent background). Free, local, no API needed.

2. **Select showcase styles** — review `references/background_styles.md` (12 styles), recommend 4 based on product type and mood, and explain why each fits. Don't generate all 12 unless the user asks; each one is a separate paid call.

3. **Generate showcase images via Atlas Cloud.** This is the paid step — follow `generate-asset`'s cost discipline in full (balance check, model survey, price confirmation block, explicit go-ahead) rather than skipping straight to generation. Specifics for this use case:
   - `atlas_list_models(type="Image")` / `atlas_search_docs` for an image model that accepts a reference image plus a text prompt (image-to-image / reference-conditioned generation) — the exported PNG from step 1 is the reference.
   - Build the prompt from the chosen style's description in `references/background_styles.md`: logo extraction/flattening instructions (pure flat vector, white on dark backgrounds / black on light backgrounds — see the style's "dark" vs "light" grouping in that file), the background construction description, and the micro-typography layout (brand name, version/date, tagline in small corner text). `assets/background_library.html` shows the visual target for each style if you want to preview the intent before writing the prompt.
   - Submit via `atlas_generate_image` with the reference PNG (via `atlas_upload_media` or inline base64) and the built prompt; poll `atlas_get_prediction` until done; download to the project's brand asset folder (see `generate-asset`'s "Reusable asset library" — a logo is exactly the kind of reusable, named brand asset that section describes).
   - Repeat per selected style, with a fresh price confirmation each time — don't batch-approve all 4 up front.

4. **Fallback to Replicate if Atlas Cloud balance is insufficient.** If `atlas_get_balance` shows too little for the estimated cost, or the generation call itself fails on an insufficient-credit/balance error, see `generate-asset`'s Replicate fallback section — same prompt, same reference PNG, just routed through `mcp__replicate__*` tools instead. Only applies if `REPLICATE_API_TOKEN` is configured (see `setup`); otherwise tell the user and ask whether to enable it or top up Atlas Cloud.

5. **Create a final presentation webpage** combining the SVG variants and the generated showcase images, using `assets/showcase_template.html` as a base, with download links for all assets.

### Phase 5: Delivery

Provide the user with:

- Interactive HTML showcase page
- SVG files (editable vector format)
- PNG exports (various sizes if requested)
- Showcase images (whichever backgrounds were generated)

## Key Design Principles

1. **Provide variety** — at least 6 distinct SVG variants so the user has real choices, before any paid step
2. **Start simple** — basic patterns first, complexity only when needed
3. **Meaningful design** — connect visual elements to the product concept
4. **Scalability** — logos should work at all sizes
5. **Professional quality** — match high-end brand identity standards

## Technical Notes

### SVG Best Practices

- Keep `viewBox` at `0 0 100 100` for consistency
- Use semantic grouping with `<g>` tags
- Leverage `<defs>` for reusable elements
- Use `<clipPath>` for masking effects
- Prefer geometric primitives over complex paths when possible

### Available Background Styles

From `references/background_styles.md` — 12 styles, split dark/light so the logo color (white/black) is chosen correctly:

**Dark styles** (white logo): void, frosted, fluid, spotlight, analog_liquid, led_matrix
**Light styles** (black logo): editorial, iridescent, morning, clinical, ui_container, swiss_flat

Each has specific visual characteristics and suitable use cases — consult the reference document for the full prompt-ready descriptions.

## Common Patterns

### Pattern: Concentric Circle Dots
```svg
<svg viewBox="0 0 100 100">
  <g>
    <!-- Inner ring: 6 dots -->
    <circle cx="50" cy="38" r="3" fill="currentColor"/>
    <!-- Add more dots in circular arrangement -->
  </g>
</svg>
```

### Pattern: Geometric Shape with Line Accent
```svg
<svg viewBox="0 0 100 100">
  <polygon points="50,30 70,60 30,60" fill="none" stroke="currentColor" stroke-width="2"/>
  <circle cx="50" cy="30" r="4" fill="currentColor"/>
</svg>
```

### Pattern: Node Network
```svg
<svg viewBox="0 0 100 100">
  <path d="M 30 70 Q 50 70, 50 50 T 70 30" stroke="currentColor" stroke-width="2" fill="none"/>
  <circle cx="30" cy="70" r="4" fill="currentColor"/>
  <circle cx="50" cy="50" r="5" fill="currentColor"/>
  <circle cx="70" cy="30" r="4" fill="currentColor"/>
</svg>
```

For more patterns and combinations, see `references/design_patterns.md`.

## Troubleshooting

**SVG not displaying correctly**: check `viewBox` and ensure all paths are closed.

**PNG export fails**: verify `cairosvg` is installed (`pip install -r skills/logo-generator/requirements.txt`).

**Showcase generation fails (Atlas Cloud)**: see `generate-asset`'s "Which auth path to use" section — same `mcp__atlascloud__*` tools, same troubleshooting.

**Showcase generation fails (Replicate fallback)**: confirm `REPLICATE_API_TOKEN` is actually set and the `replicate` MCP server connected (fresh chat needed after enabling it in `setup`).
