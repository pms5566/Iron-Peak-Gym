# IronPeak Gym — Brand Guidelines Card 🏷️

Welcome to the official brand guidelines and visual identity system for **IronPeak Gym**. This card defines the core design language, iconography, color configurations, and usage metrics to maintain visual excellence across all print and digital mediums.

---

## 🎨 1. Full 6-Color Palette

Our color palette is engineered to project high energy, steel structure, and modern premium athletic aesthetics.

| Swatch | Color Name | Hex Code | Brand Role | CSS Custom Variable |
| :--- | :--- | :--- | :--- | :--- |
| ⬛ | **Peak Obsidian** | `#08090C` | Primary dark canvas background | `--bg-primary` |
| 🪵 | **Iron Charcoal** | `#101217` | Cards, panels, secondary structures | `--bg-secondary` |
| ⚙️ | **Anvil Steel** | `#161A22` | Borders, active state fills, custom rules | `--bg-tertiary` |
| 🔥 | **High-Octane Orange** | `#FF4D24` | Primary brand accent, actions, energy | `--accent-orange` |
| 💎 | **Glacial Cyan** | `#00F2FE` | Secondary highlights, recovery elements | `--accent-teal` |
| ⬜ | **Frost White** | `#FFFFFF` | Core headlines, extreme readability copy | `--text-white` |

---

## 📐 2. Logo System

Our logo combines a minimalist mountain range peak (symbolizing the heights of performance) with a solid compound lifting barbell.

### A. 3 Logo Variants (Inline SVGs)

#### 1. On Dark Backgrounds (Vibrant Orange & White)
*For website menus, headers, and dark digital boards.*
```xml
<svg width="220" height="60" viewBox="0 0 220 60" xmlns="http://www.w3.org/2000/svg">
  <!-- Barbell Plates -->
  <rect x="15" y="18" width="6" height="24" rx="2" fill="#FF4D24"/>
  <rect x="25" y="12" width="8" height="36" rx="3" fill="#FF4D24"/>
  <!-- Shaft -->
  <line x1="33" y1="30" x2="77" y2="30" stroke="#FF4D24" stroke-width="4" stroke-linecap="round"/>
  <!-- Mountain Peaks -->
  <polygon points="55,10 40,32 70,32" fill="#FFFFFF"/>
  <polygon points="62,16 52,32 72,32" fill="#FF4D24" opacity="0.8"/>
  <!-- Text Elements -->
  <text x="90" y="32" font-family="'Outfit', sans-serif" font-weight="900" font-size="20" fill="#FFFFFF" letter-spacing="1">IRONPEAK</text>
  <text x="90" y="47" font-family="'Outfit', sans-serif" font-weight="700" font-size="12" fill="#FF4D24" letter-spacing="3">G Y M</text>
</svg>
```

#### 2. On Red Backgrounds (High-Contrast White & Obsidian)
*For merchandise, compression tees, and high-intensity banners.*
```xml
<svg width="220" height="60" viewBox="0 0 220 60" xmlns="http://www.w3.org/2000/svg">
  <rect x="15" y="18" width="6" height="24" rx="2" fill="#FFFFFF"/>
  <rect x="25" y="12" width="8" height="36" rx="3" fill="#FFFFFF"/>
  <line x1="33" y1="30" x2="77" y2="30" stroke="#FFFFFF" stroke-width="4"/>
  <polygon points="55,10 40,32 70,32" fill="#FFFFFF"/>
  <polygon points="62,16 52,32 72,32" fill="#08090C"/>
  <text x="90" y="32" font-family="'Outfit', sans-serif" font-weight="900" font-size="20" fill="#FFFFFF">IRONPEAK</text>
  <text x="90" y="47" font-family="'Outfit', sans-serif" font-weight="700" font-size="12" fill="#08090C" letter-spacing="3">G Y M</text>
</svg>
```

#### 3. On Light Backgrounds (Matte Black & Charcoal)
*For corporate letters, formal invoices, and light print documents.*
```xml
<svg width="220" height="60" viewBox="0 0 220 60" xmlns="http://www.w3.org/2000/svg">
  <rect x="15" y="18" width="6" height="24" rx="2" fill="#08090C"/>
  <rect x="25" y="12" width="8" height="36" rx="3" fill="#08090C"/>
  <line x1="33" y1="30" x2="77" y2="30" stroke="#08090C" stroke-width="4"/>
  <polygon points="55,10 40,32 70,32" fill="#08090C"/>
  <polygon points="62,16 52,32 72,32" fill="#888888" opacity="0.6"/>
  <text x="90" y="32" font-family="'Outfit', sans-serif" font-weight="900" font-size="20" fill="#08090C">IRONPEAK</text>
  <text x="90" y="47" font-family="'Outfit', sans-serif" font-weight="700" font-size="12" fill="#666666" letter-spacing="3">G Y M</text>
</svg>
```

---

## 🛡️ 3. Icon System Variations

To fit different media shapes, we support four official icon setups:

### A. The Mark (Pure Symbol)
*Used as favicon, subtle app dividers, and small accents.*
```xml
<svg width="60" height="60" viewBox="0 0 60 60" xmlns="http://www.w3.org/2000/svg">
  <rect x="8" y="18" width="5" height="24" rx="2" fill="#FF4D24"/>
  <rect x="17" y="12" width="6" height="36" rx="3" fill="#FF4D24"/>
  <line x1="23" y1="30" x2="37" y2="30" stroke="#FF4D24" stroke-width="4"/>
  <polygon points="45,10 30,32 60,32" fill="#FFFFFF"/>
</svg>
```

### B. Contained Badge (Hexagonal Shield)
*Used for visual elements like certificates, coach profiles, and badges.*
```xml
<svg width="60" height="60" viewBox="0 0 60 60" xmlns="http://www.w3.org/2000/svg">
  <polygon points="30,2 56,17 56,47 30,58 4,47 4,17" fill="none" stroke="#FF4D24" stroke-width="2"/>
  <polygon points="30,12 20,30 40,30" fill="#FFFFFF"/>
  <line x1="16" y1="35" x2="44" y2="35" stroke="#FF4D24" stroke-width="3"/>
</svg>
```

### C. Circular Stamp (The Performance Seal)
*Used on packaging, official equipment prints, and social profile covers.*
```xml
<svg width="60" height="60" viewBox="0 0 60 60" xmlns="http://www.w3.org/2000/svg">
  <circle cx="30" cy="30" r="28" fill="none" stroke="#FF4D24" stroke-width="2" stroke-dasharray="4,2"/>
  <polygon points="30,16 22,32 38,32" fill="#FFFFFF"/>
  <text x="30" y="44" font-family="'Outfit', sans-serif" font-weight="900" font-size="8" fill="#FF4D24" text-anchor="middle">PEAK</text>
</svg>
```

### D. The Monogram (IP Letters Grid)
*Used for small patterns, zipper pulls, and socks prints.*
```xml
<svg width="60" height="60" viewBox="0 0 60 60" xmlns="http://www.w3.org/2000/svg">
  <!-- Stylized "I" and "P" intersecting -->
  <rect x="18" y="10" width="6" height="40" rx="2" fill="#FFFFFF"/>
  <path d="M24,10 h14 a10,10 0 0,1 10,10 v0 a10,10 0 0,1 -10,10 h-14" fill="none" stroke="#FF4D24" stroke-width="6" stroke-linecap="round"/>
</svg>
```

---

## 🔠 4. Typography System

Our typography is clean, rigid, heavy, and structured for athletic performance:

*   **Primary Heading Font: `Bebas Neue`**
    - **Use Case:** Main hero headers, numbers, statistics, impact banners.
    - **Styles:** Regular/Bold (Capitalized).
    - **Aesthetic:** High impact, tall industrial stance, condensed widths.
*   **Body & Secondary Heading Font: `Barlow`**
    - **Use Case:** Subheaders, descriptions, layout lists, body readouts.
    - **Styles:** Medium (500), SemiBold (600), Bold (700).
    - **Aesthetic:** Highly legible, geometric clean sans-serif layout.

---

## 🚫 5. Usage Rules (Do's & Don'ts)

### ✅ Do's:
- Maintain a minimum of **20% padding** around the logo symbol.
- Use High-Octane Orange for call-to-actions and interactive highlights only.
- Render the logo on a dark charcoal background for maximum contrast.
- Keep the inline SVGs scalable to guarantee layout sharpness on Retina screens.

### ❌ Don'ts:
- Never stretch, squeeze, or skew the logo dimensions.
- Do not apply color gradients over the white mountain symbol (keep it solid white).
- Do not pair the logo with decorative serif or cursive fonts.
- Avoid using Glacial Cyan as a primary background color (accent only).

---

## 🖼️ 6. Brand Showcases

We have created two premium presentation assets showcasing this brand guidelines system in high-fidelity contexts:

1. **Brand Identity Board ([images/brand-board.png](file:///Users/parmeetsingh/Documents/Ironpeak%20gym/images/brand-board.png))**: Displays the complete circular color swatches, logo variants, and typography scale layout.
2. **Context Mockup Board ([images/brand-context.png](file:///Users/parmeetsingh/Documents/Ironpeak%20gym/images/brand-context.png))**: Features the barbell mark applied in three realistic contexts: printed on premium activewear chest, molded onto an athletic shaker bottle, and lit as a custom glowing orange neon sign inside our performance arena.
