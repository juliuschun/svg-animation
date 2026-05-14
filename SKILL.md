---
name: svg-animation
description: |
  Animated SVG infographic generator. Creates cinematic, dark-themed SVG illustrations
  with sequenced fade-in storytelling and passive loop animations.
  Use when: "SVG 만들어", "animated SVG", "SVG animation", "인포그래픽", "infographic",
  "svg-animation", "/svg-animation", "animated diagram", "SVG 일러스트", "concept visualization"
  NOT for: simple static diagrams → use Mermaid. NOT for charts → use chart codeblock.
argument-hint: "[concept or topic to illustrate]"
---

# svg-animation — Animated SVG Infographic Generator

> **Concept → Storyboard → SVG → File**
> Pure SVG animations. No JavaScript, no CSS keyframes. Works everywhere including GitHub README.

## IMPORTANT: Read References First

**Before generating any SVG, read the reference files in `references/` directory** (relative to this skill's base directory). These are production-quality examples that define the target aesthetic and animation patterns.

| Reference | Metaphor | Key Techniques |
|-----------|----------|---------------|
| `references/meta-skill.svg` | Lock/unlock → branching tree | Stroke draw-in, glow burst, sequential fade-in |
| `references/problem-skill-sprawl.svg` | Scattered chaos + warnings | Tilted file icons, red warning badges, pulsing |
| `references/problem-team-sharing.svg` | Siloed columns + blocked lines | Person icons, pill badges, dashed blocked lines, red X |
| `references/agentic-stack.svg` | Bottom-up layer stack | Numbered badges, energy beam, connector draw-in |

**Read at least 2 reference SVGs before generating.** Match their level of detail, animation timing, and element density.

---

## Design System

### Canvas
- **ViewBox**: `0 0 800 600` (landscape, 4:3)
- **Background**: **TRANSPARENT** — no background `<rect>`. Content is designed for dark environments (GitHub dark mode, dark terminals, dark slides). The transparent canvas blends with the host's background.
- **Font**: `Inter, system-ui, sans-serif` (headings/body), `JetBrains Mono` for code/filenames
- **Font import** in `<defs><style>`:
  ```xml
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&amp;display=swap');
    text { font-family: 'Inter', system-ui, sans-serif; }
    .mono { font-family: 'JetBrains Mono', monospace; }
  </style>
  ```

### Color Palette

| Role | Color | Hex | Light variant | Usage |
|------|-------|-----|---------------|-------|
| Primary | Indigo | `#6366F1` | `#A5B4FC` | Main elements, decorative lines |
| Secondary | Purple | `#8B5CF6` | `#C4B5FD` | Accents, agents, glow |
| Success | Emerald | `#10B981` | `#6EE7B7` | Positive, skills |
| Warning | Amber | `#F59E0B` | `#FCD34D` | Attention, prompts |
| Danger | Red | `#EF4444` | `#FCA5A5` | Problems, errors, warnings |
| Cyan | Cyan | `#06B6D4` | `#67E8F9` | Info, alt accent |
| Text | Light | `#E0E0E0` | — | Primary text (dark-theme optimized) |
| Text Muted | Gray | `#9CA3AF` | — | Subtitles, labels |
| Card BG | Dark Slate | `#0F172A` | — | Card/node fills (opaque on transparent bg) |
| Card BG Alt | Dark Purple | `#1E1B2E` | — | Chat bubbles, alt panels |
| Surface | Slate | `#1E293B` | — | Directory labels, badges |
| Border | Gray | `#4B5563` / `#374151` | — | Connector lines, subtle borders |

### Glow Filters

Every SVG should include glow filters in `<defs>`. Create one per color used:

```xml
<filter id="glow-{name}" x="-40%" y="-40%" width="180%" height="180%">
  <feGaussianBlur stdDeviation="4" result="blur"/>
  <feFlood flood-color="{hex}" flood-opacity="0.25"/>
  <feComposite in2="blur" operator="in"/>
  <feMerge><feMergeNode/><feMergeNode in="SourceGraphic"/></feMerge>
</filter>
```

- `stdDeviation`: 3-5 (subtle glow), higher = more diffuse
- `flood-opacity`: 0.2-0.4 (subtle), 0.5+ for strong emphasis
- Apply with `filter="url(#glow-{name})"` on elements or groups

### Animation Phases

#### Phase 1: Entrance (0s-7s)
Elements fade in sequentially, telling a story. Each group starts invisible.

```xml
<g opacity="0">
  <animate attributeName="opacity" from="0" to="1"
    begin="1.5s" dur="0.4s-0.8s" fill="freeze"
    calcMode="spline" keySplines="0 0 0.2 1" keyTimes="0;1"/>
  <!-- element content -->
</g>
```

- **Spacing**: 0.3s-0.5s between element groups
- **Optional**: stroke draw-in with `stroke-dasharray`/`stroke-dashoffset`
- **Optional**: eased motion with `calcMode="spline"`

#### Phase 2: Action (3s-8s)
Key moments: connections appearing, warnings popping, state changes.

```xml
<!-- Glow burst (expanding ring that fades) -->
<circle cx="300" cy="300" r="0" fill="none" stroke="#F59E0B" stroke-width="1" opacity="0">
  <animate attributeName="r" values="0;30;40" dur="0.8s" begin="3s" fill="freeze"/>
  <animate attributeName="opacity" values="0;0.6;0" dur="0.8s" begin="3s" fill="freeze"/>
</circle>
```

#### Phase 3: Passive Loop (10s+)
Subtle movement keeps the SVG alive after the story plays out.

```xml
<!-- Gentle float -->
<animateTransform attributeName="transform" type="translate"
  values="0,0;0,-2;0,0" dur="3.5s" begin="10s" repeatCount="indefinite"/>

<!-- Glow pulse on borders -->
<animate attributeName="stroke-opacity" values="1;0.5;1"
  dur="3s" begin="10s" repeatCount="indefinite"/>

<!-- Warning pulse (red elements) -->
<animate attributeName="opacity" values="1;0.6;1"
  dur="2.5s" begin="10s" repeatCount="indefinite"/>
```

- Vary `dur` slightly (3.4s, 3.8s, 4.2s) between elements to avoid sync
- Vary `begin` slightly (10s, 10.3s, 10.6s) for organic feel

---

## Element Patterns

### Person Icon (head + shoulders, line art)
```xml
<circle cx="CX" cy="CY-25" r="14" fill="none" stroke="{color}" stroke-width="1.5"/>
<circle cx="CX" cy="CY-31" r="5" fill="none" stroke="{color}" stroke-width="1.2"/>
<path d="M{CX-11},{CY-16} Q{CX-11},{CY-23} {CX},{CY-23} Q{CX+11},{CY-23} {CX+11},{CY-16}"
  fill="none" stroke="{color}" stroke-width="1.2"/>
<text x="CX" y="CY+6" font-size="14" font-weight="700" fill="#E0E0E0" text-anchor="middle">Label</text>
```

### Rounded Card/Node
```xml
<rect x="X" y="Y" width="W" height="H" rx="8"
  fill="#0F172A" stroke="{color}" stroke-width="2"/>
<rect x="X" y="Y" width="W" height="H" rx="8"
  fill="{color}" opacity="0.1"/>  <!-- subtle color tint -->
<text x="CX" y="CY" text-anchor="middle"
  font-size="13" font-weight="700" fill="{light-variant}">Label</text>
```

### Pill Badge (rounded full)
```xml
<rect x="X" y="Y" width="W" height="28" rx="14"
  fill="#0F172A" stroke="{color}" stroke-width="1.2" filter="url(#glow-{name})"/>
<text x="CX" y="CY" font-size="12" font-weight="600"
  fill="{color}" text-anchor="middle">label</text>
```

### File Icon
```xml
<g transform="translate(X, Y) rotate(angle)">
  <rect x="0" y="0" width="55" height="38" rx="3"
    fill="#0F172A" stroke="{color}" stroke-width="1.2"/>
  <path d="M38,0 L38,10 L48,10" fill="none"
    stroke="{color}" stroke-width="0.8" opacity="0.5"/>  <!-- dog ear -->
  <text x="27" y="24" text-anchor="middle" class="mono"
    font-size="8" fill="{light-variant}">filename</text>
</g>
```

### Warning Badge
```xml
<g filter="url(#glow-red)">
  <rect x="X" y="Y" width="W" height="16" rx="3"
    fill="#7F1D1D" stroke="#EF4444" stroke-width="0.8"/>
  <text x="CX" y="CY" text-anchor="middle"
    font-size="8" font-weight="700" fill="#FCA5A5">warning!</text>
</g>
```

### Chat Bubble
```xml
<rect x="X" y="Y" width="W" height="38" rx="10"
  fill="#1E1B2E" stroke="#8B5CF6" stroke-width="1" stroke-opacity="0.6"/>
<!-- Tail (triangle pointing to speaker) -->
<polygon points="X+15,Y X+25,Y X+13,Y-12"
  fill="#1E1B2E" stroke="#8B5CF6" stroke-width="1" stroke-opacity="0.6"/>
<!-- Cover tail-body seam -->
<line x1="X+14" y1="Y" x2="X+26" y2="Y" stroke="#1E1B2E" stroke-width="2"/>
<text x="CX" y="CY" font-size="13" font-weight="600"
  fill="#E0E0E0" text-anchor="middle">"Message text"</text>
```

### Connection Line
```xml
<line x1="X1" y1="Y1" x2="X2" y2="Y2"
  stroke="#4B5563" stroke-width="1" opacity="0.5"/>
```

### Blocked Connection (dashed + red X)
```xml
<line x1="X1" y1="Y1" x2="X2" y2="Y2"
  stroke="#EF4444" stroke-width="1.5" stroke-dasharray="6 4" stroke-opacity="0.5"/>
<!-- X mark -->
<g filter="url(#glow-red)">
  <circle cx="MX" cy="MY" r="12" fill="#1E1015" stroke="#EF4444" stroke-width="1.5"/>
  <line x1="MX-6" y1="MY-6" x2="MX+6" y2="MY+6" stroke="#EF4444" stroke-width="2"/>
  <line x1="MX+6" y1="MY-6" x2="MX-6" y2="MY+6" stroke="#EF4444" stroke-width="2"/>
</g>
```

### Directory Label
```xml
<rect x="X" y="Y" width="W" height="18" rx="3"
  fill="#1E293B" stroke="#374151" stroke-width="0.8"/>
<text x="CX" y="CY" text-anchor="middle" class="mono"
  font-size="8" fill="#9CA3AF">~/.claude/skills/</text>
```

---

## Generation Process

### Step 1: Read References
- **Read at least 2 files from `references/`** to calibrate quality
- Note the element density, animation timing, color usage

### Step 2: Understand the Concept
- What is the core message?
- What visual metaphor? (scatter/chaos, lock/unlock, flow, before/after, hierarchy, cycle)
- What are the 3-5 key elements?

### Step 3: Storyboard the Animation
1. **Anchor element** (0-1s) — protagonist or starting point
2. **Supporting elements** (1-5s) — build the scene sequentially
3. **Action moment** (3-7s) — transformation, connection, or conflict
4. **Title + subtitle** appear last (8-10s) — the "reveal"
5. **Passive phase** (10s+) — subtle looping movement

### Step 4: Generate SVG
- Open with `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 600" width="800" height="600">`
- `<defs>` with `<style>` (font import) and glow `<filter>`s
- NO background rectangle — keep transparent
- Build element `<g>` groups with sequential `begin` delays
- Add passive animations at `begin="10s"` with `repeatCount="indefinite"`
- Title/subtitle text elements near end of entrance sequence

### Step 5: Save
- Save to requested path, or default to `./output/{concept-slug}.svg`
- Self-contained (no external deps except Google Fonts)

---

## Visual Metaphor Catalog

| Concept | Metaphor | Key Elements |
|---------|----------|-------------|
| Central registry | Lock → unlock → branches | Card, lock icon, category nodes |
| Problem/chaos | Scattered items + warnings | Figure, scattered files, red badges |
| Team silos | Separated columns + blocked lines | Person icons, skill pills, red X marks |
| Pipeline/flow | Left-to-right chain | Nodes connected by animated lines |
| Before/After | Split layout | Left (messy) → right (clean) |
| Hierarchy | Tree structure | Root branching to children |
| Cycle | Circular flow | Nodes in ring with arrows |
| Growth | Bottom-up layers | Stack building sequentially |

---

## Quality Checklist

- [ ] **Read 2+ reference SVGs** before starting
- [ ] ViewBox is `0 0 800 600`
- [ ] Background is **transparent** (no background rect)
- [ ] Font import in `<defs><style>`
- [ ] Text uses Inter / JetBrains Mono
- [ ] Colors from palette only
- [ ] Sequential fade-in with increasing `begin` values
- [ ] At least one glow filter defined and used
- [ ] Passive loop animations start around 10s
- [ ] `dur` values vary slightly between passive animations (avoid mechanical sync)
- [ ] Title appears near end of entrance sequence
- [ ] No JavaScript, no CSS keyframes — pure SVG `<animate>` / `<animateTransform>`
- [ ] `fill="freeze"` on all entrance animations
- [ ] Every `<g>` with entrance animation starts `opacity="0"`
- [ ] `calcMode="spline"` for smoother key transitions (optional but recommended)
- [ ] Output quality matches reference SVGs in element density and polish
