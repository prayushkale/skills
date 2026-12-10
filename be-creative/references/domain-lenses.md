# Domain Lenses: Translating Creativity into Standout Craft

Apply the core creative engine (`SKILL.md`) to concrete mediums without falling into category templates or canned visual tropes.

---

## 1. Web Design & Interactive Experiences *(Primary — Awwwards / CSS Design Awards Bar)*

Award-winning sites are never "normal layouts with fancier CSS." They reframe what a webpage *is* for that exact subject, execute one unmistakable experiential spine, and remain effortless to read, navigate, and use on both desktop and mobile.

### A. Quarantine Both Tiers of Web Slop Before Writing Code
- **Tier-1 Default AI Web Slop (Banned):**
  - Centered SaaS hero + dark purple/cyan radial glow + glassmorphic badges.
  - Generic sans-serif headline + 2 side-by-side pill buttons + floating blurred dashboard mockup.
  - 3-column icon-feature grid + symmetrical bento box + grayscale logo wall + testimonial carousel + bloated 4-column link footer.
- **Tier-2 & Emerging AI Web Monocultures (Also Banned as Default Reflexes):**
  - *Prestige Editorial Slop:* Warm cream/vellum (`#F5F2EB` / `#F3F1EA`) + dot-eyebrow pill + hairline Swiss drafting grid + vermilion/brass/Dieter Rams nods + fake city clocks/telemetry on a re-skinned 2-column hero.
  - *Dark Console & Chalk-Cobalt Formula Slop:* Near-black ground (`#0B0D12`) with thin-bordered Canvas panel + top-right boxed toggle (`SOUND: OFF`) + 4-tab bottom bar; OR repeating the exact same *Cool Mineral Chalk + Cobalt/Chartreuse + Asymmetric Numbered Ledger + Dark Slider Lab* 4-act webpage skeleton across unrelated projects.
  - *Standalone Headline Tell (Universal Ban):* Never italicize or color-highlight a single word inside a display headline (`We turn X into *Y.*`).
- **Cross-Project Anti-Hivemind Rule:** Never reuse the same whole-page skeleton, chromatic family, or interaction archetype across unrelated briefs. Match polarity, palette, and architecture organically to the subject's world—choosing freely across **raw sunlit earth/stone/ochre, high-saturation poster color planes, monochrome print broadsheets, deep marine/forest/mineral darkrooms, architectural concrete, or tactile gallery white** so two different sites feel directed by two completely different studios.

### B. Whole-Page Structural Archetypes *(Pick One Native to the Subject — Never Repeat One Formula)*

| Standard AI Web Pattern (Kill It) | Distinct Whole-Page Escape Archetypes |
|---|---|
| **Hero + 3-Card Grid + Logo Wall** | (a) **Full-Bleed Typographic Broadsheet:** monumental edge-to-edge editorial spreads, asymmetric column shifts, and bold chromatic polarity flips with zero boxed Canvas consoles; (b) **Horizontal Exhibition Filmstrip:** curated spatial rooms traversed laterally with crisp index controls and tactile depth; (c) **Direct-Manipulation Specimen Stage:** the page *is* a single focused physical/visual apparatus without tacked-on SaaS filler sections; (d) **Split-Aperture Monograph:** two contrasting live planes (e.g., archival specimen left, sculptural detail or live material response right) interacting cleanly on scroll or drag. |
| **Top 5-Link Navbar + Right Pill Button** | (a) **Floating Corner Compass / Edge Chapter Rail**; (b) **Full-Bleed Directory Overlay** triggered by a single quiet mark; (c) **Minimal Two-Anchor Bar** (identity left, one decisive action right—zero extra boxes on mobile). |
| **Decorative Background Canvas / Fake Metrics** | **Bespoke Cognitive Representation:** every procedural SVG, Canvas visual, or interactive parameter must directly reveal the subject's real physical or structural mechanism (e.g., kiln thermal glaze curves, tidal water-level geometry, mechanical watch escapement rhythm) and respond meaningfully to touch/pointer input. |

### C. Spatial, Typographic, Chromatic & Motion Craft
1. **Design in Reverse from Viewport Geometry:** Treat `1440×900` desktop and `390×844` mobile as bespoke venues—never vertical Word documents.
2. **Block Broad Mass & Value Planes First:** Establish commanding macro-composition, asymmetric negative space, and dominant light/dark value planes *before* styling borders or micro-details.
3. **Epicenter-First Composition (Desktop AND Mobile):** Make the single defining visual or interactive centerpiece command the first screen on *both* viewports—on `390×844` mobile, never push the centerpiece and its primary control below 500px of prose.
4. **Compression Progress in Interaction:** Aim for startling interactions whose internal logic becomes intuitively discoverable within 2 seconds (never zero-surprise predictability, never confusing random chaos).
5. **Typography as Physical Architecture:**
   - Drive dramatic scale tension (monumental display type via `clamp()` paired with razor-clean labels; kill timid medium gray marketing subheads and single-word colored headline tricks).
   - Match typographic personality to the subject's world (high-contrast editorial serif, tight neo-grotesque, grotesque display, brutalist condensed, humanistic serif)—never recycle one default pairing across projects.
6. **Subject-Derived Chromatic Worlds (Zero Canned Triplets):**
   - Invent a bespoke palette straight from the subject's physical materials, geography, and lighting—never copy-pasting generic palettes from a preset list. Explore bold saturated grounds, deep natural pigments, raw daylight stone, or stark monochrome as the brief demands.
   - Enforce strict readability contrast (`>= 4.5:1` body copy, `>= 3:1` display).
7. **One Physical Law for Motion & Anti-Gimmick Rule:**
   - Derive timing and transitions from the subject's real physics (tidal swell, kiln thermal settle, crisp mechanical escapement, heavy architectural stillness)—never generic `fade-up` on every block.
   - Respect `prefers-reduced-motion` and pause off-screen `requestAnimationFrame` loops; cut any Canvas/SVG/3D flourish that doesn't reveal a structural truth flat layout cannot.

### D. Pre-Ship Visual & Responsive QA Checklist *(Effectiveness Gate)*
Originality drops to zero if the rendered page clips or overlaps. Enforce these concrete CSS mechanics across **the entire document** (hero AND below-the-fold sections):
- [ ] **Zero Horizontal Overflow (`1440×900` AND `390×844`):** Global `*, *::before, *::after { box-sizing: border-box; }`, `min-width: 0` on every flex/grid child, and `max-width: 100%` on every Canvas, SVG, and table. Verify `document.documentElement.scrollWidth <= window.innerWidth` across all sections—never `white-space: nowrap` on long uppercase labels or spec rows.
- [ ] **Mobile Header, Stacking & Above-the-Fold Discipline (`< 768px`):** Fit at most **2 compact controls** in a `390px` header row. Collapse multi-column grids, selector bars, and spec tables to **1 clean column**. Keep the visual centerpiece visible above the fold on mobile without `position: absolute` overlap behind buttons or copy.
- [ ] **Fluid Sizing, Reduced Motion & 2-Second Orientation:** Use `clamp()` on display headings, verify `>= 4.5:1` body contrast, honor `prefers-reduced-motion`, pause off-screen Canvas loops, and synthesize rich self-contained Canvas/SVG/CSS visuals (zero broken external URLs).

---

## 2. Short Video, Launch Films & Kinetic Storytelling

Great short films (15–60s) obey cinema, acoustic contrast, and surprise—never slide-deck logic.

### Quarantine Short-Video Slop
- **Banned Defaults:** Feature-list slideshow (*"Introducing X… Feature 1… Feature 2… CTA"*), corporate synth + whoosh transitions, lazy binary ad clichés (*"evil glowing smartphone → calm minimalist gadget"*), breathless hype VO (*"Revolutionary… seamless… reimagined"*), and `"No X. No Y. Just Z."` tagline formulas.

### High-Leverage Cinematic Moves
1. **Frame-1 Arresting Premise:** Open *in medias res* with an unmistakable physical image, sonic shock, or spatial riddle within 1.5 seconds—zero logo intro, zero slow fade-in, zero setup preamble.
2. **One Formal Conceit Governing Every Shot:** Lock the film to one strict structural rule held taut to the final frame:
   - *Single continuous camera trajectory* transforming scale or revealing context.
   - *Physical cause-and-effect cuts* (every cut actuated by an object's real motion or sound).
   - *Diegetic typography* living physically inside the filmed world rather than floating over it.
   - *Temporal or scale inversion* (24 hours in 4 seconds; microscopic detail pulling back to everyday scale).
3. **Situation vs. Story (Miniature Dramatic Arc):** Never list features sequentially. Build a genuine perceptual turn: **Setup → Escalation / Complication → Surprising Reframe → Resonant Stillness**.
4. **Sound & Dead Silence as Equal Architecture:** Use close-mic concrete Foley, acoustic space shifts, and *deliberate absolute silence* as structural punctuation—not wallpaper music beds.
5. **Reincorporation Payoff & Zero Orphan Beats:** Bring back a minor visual or sonic motif from the first 5 seconds in a transformed, startling way in the final 5 seconds; cut any shot whose removal doesn't weaken the turn.

---

## 3. Products, Apps & General Creative Systems

When inventing new products, features, onboarding flows, or strategic concepts:

1. **Invert the Emotional Root Failure:** Diagnose *why* existing tools fail psychologically (backlog guilt, blank-page dread, cold-start inertia, performative busywork) and invert the category's premise rather than bolting on AI summaries or folders.
2. **One Signature Core Mechanic (Epicenter):** Breakout products are remembered for **one unmistakable interaction** that makes the mental model obvious on first touch—not ten tidy sidebar features.
3. **Zero-Tooltip 60-Second Onboarding Ritual:** Teach the entire product via one immediate, emotionally rewarding real action on the user's own material.
4. **Topology Over Administrative Clutter:** Strip counters, unread badges, folder trees, and settings walls; visualize hidden *relationships and tensions* directly.
5. **Native Sensory Identity:** Derive physical feel, pacing, and aesthetic world strictly from the subject's domain—never recycling generic dark-glass dashboards or warm-paper bookbinder aesthetics unless genuinely earned.
