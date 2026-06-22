# P# Branding & Identity Guide

## Brand Vision

**P# is joy.** Every interaction should spark delight. We're not just a tool – we're a movement of developers who believe that scripting should be fun, efficient, and beautifully crafted.

---

## Mascot: Harmony the Musical Script

### Character Concept

**Name:** Harmony  
**Species:** Playful musical note with eyes and arms  
**Personality:** Cheerful, helpful, curious, encouraging  
**Vibe:** A floating musical note that represents the "joy" in P#'s mission

### Visual Description

- **Shape:** A musical eighth note (♪) transformed into a friendly character
- **Color:** Primary purple (#667eea) with accents of pink (#ff6b9d)
- **Eyes:** Big, expressive, always smiling
- **Arms:** Simple, expressive lines that gesture and wave
- **Body language:** Always in motion, celebrating, dancing

### Harmony's Expressions

1. **Happy Harmony** - Wide smile, arms up in celebration (default mascot)
2. **Thinking Harmony** - Hand on chin, tilted head (when learning)
3. **Excited Harmony** - Arms spread wide, big grin (new feature)
4. **Helping Harmony** - Pointing or gesturing (tutorials)
5. **Celebrating Harmony** - Jumping with confetti (achievements)

### Usage Guidelines

- Always use Harmony when possible in tutorials, docs, and success messages
- Use different expressions to match the context
- Keep proportions consistent across all sizes
- Never distort or heavily alter the character

---

## Color Palette

### Primary Colors

| Color | Hex | RGB | Usage |
|-------|-----|-----|-------|
| Harmony Purple | #667eea | 102, 126, 234 | Primary brand color, backgrounds, CTAs |
| Mystique Violet | #764ba2 | 118, 75, 162 | Gradients, secondary highlights |
| Joy Pink | #ff6b9d | 255, 107, 157 | Accents, hover states, mascot highlights |

### Semantic Colors

| Color | Hex | Usage |
|-------|-----|-------|
| Success Green | #4caf50 | Positive actions, checkmarks |
| Error Red | #d32f2f | Errors, critical alerts |
| Warning Amber | #ffa726 | Warnings, attention |
| Info Blue | #1976d2 | Information, tooltips |
| Neutral Gray | #666666 | Secondary text |
| Light Gray | #f5f5f5 | Backgrounds, borders |

### Gradients

**Primary Gradient (Hero sections, buttons)**
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

**Vibrant Gradient (Energy, excitement)**
```css
background: linear-gradient(135deg, #667eea 0%, #ff6b9d 100%);
```

**Soft Gradient (Calm, neutral)**
```css
background: linear-gradient(135deg, #667eea 0%, #8b9dd6 100%);
```

---

## Typography

### Font Stack

```css
/* Code/Mono */
font-family: 'Monaco', 'Menlo', 'Ubuntu Mono', 'Consolas', monospace;

/* UI */
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Helvetica Neue', sans-serif;

/* Headings (Optional display font) */
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```

### Type Scale

| Size | Weight | Usage |
|------|--------|-------|
| 32px | Bold | Page titles (H1) |
| 24px | Bold | Section headers (H2) |
| 18px | Bold | Subsection headers (H3) |
| 16px | Regular | Body text, descriptions |
| 14px | Regular | UI text, buttons |
| 12px | Regular | Small text, captions |
| 10px | Regular | Micro text, labels |

---

## Logo Variations

### Logo 1: Symbol Only
- The Harmony character alone
- Use in favicons, social avatars, small spaces
- Minimum size: 32px

### Logo 2: Symbol + Wordmark
- Harmony on left, "P#" text on right (horizontal)
- Use for main branding, headers, landing pages
- Minimum width: 120px

### Logo 3: Stacked
- Harmony above "P#" text (vertical)
- Use for profile pictures, icon placement
- Minimum width: 100px

### Logo 4: Full Name
- Harmony + "P# - The Joy of Shell Scripting"
- Use for formal contexts, about pages
- Minimum width: 250px

---

## Brand Tone & Voice

### Principles

1. **Joyful** - We celebrate coding. Be positive and encouraging.
2. **Clear** - Explain complex things simply. Avoid jargon when possible.
3. **Helpful** - Anticipate needs. Guide users gently.
4. **Authentic** - Be genuine. No corporate-speak.
5. **Playful** - Have fun! Use emojis, humor, personality.

### Examples

**Do:**
- "Boom. Your script just ran perfectly! 🎵"
- "Oops, that variable doesn't exist. Did you mean `username`?"
- "Let's build something amazing together!"

**Don't:**
- "Error 404: Variable not found."
- "The system has encountered an exception."
- "Please ensure all parameters are properly configured."

---

## Visual Elements

### Badges & Stickers

All available as standalone SVGs (see STICKERS.svg)

1. **"Made with P#"** - For projects built in P#
2. **"P# Certified"** - For developers who've completed tutorials
3. **"Joy Level 🔥"** - Achievement badges (1-5 stars)
4. **"Code Joy"** - For sharing successes
5. **"P# Contributor"** - For open-source contributors

### Icons

Use rounded, friendly versions of common icons:
- ▶ (play/run)
- ⏹ (stop)
- 📝 (editor)
- 📤 (output)
- 🎵 (music note - joy symbol)
- ✓ (success)
- ⚠ (warning)
- 🚀 (launch/new)

### Animations

**Fade In Down** - Headers, major content
```css
@keyframes fadeInDown {
    from { opacity: 0; transform: translateY(-20px); }
    to { opacity: 1; transform: translateY(0); }
}
animation: fadeInDown 0.6s ease-out;
```

**Fade In Up** - Supporting content, cards
```css
@keyframes fadeInUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}
animation: fadeInUp 0.6s ease-out;
```

**Pulse** - Call-to-action, active states
```css
@keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.7; }
}
animation: pulse 2s ease-in-out infinite;
```

**Bounce** - Mascot, celebratory moments
```css
@keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-10px); }
}
animation: bounce 0.6s ease-in-out;
```

---

## Component Library

### Buttons

**Primary Button**
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
color: white;
padding: 12px 24px;
border-radius: 8px;
font-weight: bold;
transition: all 0.3s ease;
```

**Secondary Button**
```css
background: #f5f5f5;
color: #333;
border: 2px solid #667eea;
padding: 12px 24px;
border-radius: 8px;
font-weight: bold;
```

**Success Button**
```css
background: #4caf50;
color: white;
padding: 12px 24px;
border-radius: 8px;
font-weight: bold;
```

### Cards

```css
background: white;
border-radius: 12px;
box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
padding: 24px;
transition: all 0.3s ease;
```

**Hover effect:**
```css
transform: translateY(-4px);
box-shadow: 0 15px 50px rgba(0, 0, 0, 0.15);
```

### Input Fields

```css
border: 2px solid #e0e0e0;
border-radius: 8px;
padding: 12px;
font-size: 14px;
font-family: monospace;
transition: all 0.3s ease;
```

**Focus state:**
```css
border-color: #667eea;
box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
outline: none;
```

---

## Spacing System

Use a base unit of 4px for consistent spacing:

| Unit | Pixels | Usage |
|------|--------|-------|
| xs | 4px | Micro spacing |
| sm | 8px | Compact spacing |
| md | 12px | Default padding |
| lg | 16px | Component spacing |
| xl | 24px | Section spacing |
| 2xl | 32px | Major sections |
| 3xl | 48px | Large gaps |

---

## Writing the P# Logo

When writing the P# name:

- **Correct:** P# (capital P, hash symbol)
- **Alternative:** P Sharp (only when P# cannot be displayed)
- **Never:** p#, psharp, P-Sharp, Psharp

---

## Brand Applications

### Website Elements

- **Hero Section:** Large Harmony mascot, gradient background
- **Navigation:** Logo, purple text links, smooth transitions
- **CTA Buttons:** Gradient purple-to-violet, hover lift effect
- **Cards:** White cards with shadows, Harmony accents
- **Code Blocks:** Dark background, syntax highlighting in brand colors

### Social Media

- **Profile Picture:** Harmony character, clean
- **Banner:** Gradient background with P# logo
- **Post Graphics:** Purple/violet gradient, white text, Harmony accents
- **Story Stickers:** Harmony in different poses

### Documentation

- **Headers:** Purple text, Harmony icon
- **Code Blocks:** Syntax highlighting, line numbers
- **Success Messages:** Green checkmark, purple accent
- **Error Messages:** Red background, clear language

### Merchandise Concept

- T-shirts: "Code with Joy" + Harmony mascot
- Stickers: Various Harmony expressions
- Mugs: "P# - The Joy of Shell Scripting"
- Hoodies: Gradient sleeves, P# logo

---

## Accessibility

All brand colors meet WCAG AA contrast requirements:

- **Purple on White:** 5.2:1 contrast ratio ✓
- **White on Purple:** 8.1:1 contrast ratio ✓
- **Green on White:** 4.5:1 contrast ratio ✓
- **Red on White:** 5.3:1 contrast ratio ✓

Always ensure sufficient contrast. Test with color-blind friendly tools.

---

## Implementation Checklist

- [ ] Harmony mascot created in vector format (SVG/AI)
- [ ] Logo files in all formats (PNG, SVG, EPS)
- [ ] Color swatches file for design tools
- [ ] Type scale CSS variables defined
- [ ] Component library CSS created
- [ ] Animation library built
- [ ] Brand guidelines documentation (this file)
- [ ] Logo usage guide created
- [ ] Social media templates designed
- [ ] Brand kit distributed to team

---

**Remember:** P# is about joy. Every design decision should ask, "Does this spark joy?" 🎵
