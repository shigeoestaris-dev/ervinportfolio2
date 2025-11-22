# CSS Style Explanation

This document explains the CSS code used in your portfolio website.

## 📋 Table of Contents
1. [Global Reset & Variables](#global-reset--variables)
2. [Body & Container](#body--container)
3. [Navigation Bar](#navigation-bar)
4. [Header Section](#header-section)
5. [Section Styles](#section-styles)
6. [Personal Information Cards](#personal-information-cards)
7. [Education Timeline](#education-timeline)
8. [Career Cards](#career-cards)
9. [Skills Grid](#skills-grid)
10. [Animations](#animations)
11. [Responsive Design](#responsive-design)

---

## 🎨 Global Reset & Variables

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```
**Explanation:** This resets all default browser margins and padding. `box-sizing: border-box` makes padding and borders included in element width/height calculations.

```css
:root {
    --purple-primary: #8b5cf6;
    --purple-secondary: #a78bfa;
    --purple-dark: #6d28d9;
    --purple-light: #c4b5fd;
    --bg-dark: #1a1a2e;
    --bg-darker: #16213e;
    --bg-card: #0f3460;
    --text-primary: #e0e0e0;
    --text-secondary: #b0b0b0;
}
```
**Explanation:** CSS variables (custom properties) store color values. Use `var(--purple-primary)` anywhere to apply the color. Makes it easy to change the theme.

---

## 🌐 Body & Container

```css
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, var(--bg-dark) 0%, var(--bg-darker) 100%);
    color: var(--text-primary);
    line-height: 1.6;
    min-height: 100vh;
    overflow-x: hidden;
}
```
**Explanation:**
- Sets the font family
- Creates a diagonal gradient background (dark blue to darker blue)
- Sets text color to light gray
- `min-height: 100vh` makes the page at least full viewport height
- `overflow-x: hidden` prevents horizontal scrolling

```css
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
}
```
**Explanation:** Centers content with max width of 1200px. `margin: 0 auto` centers horizontally.

---

## 🧭 Navigation Bar

```css
.navbar {
    position: sticky;
    top: 0;
    z-index: 1000;
    background: rgba(26, 26, 46, 0.9);
    backdrop-filter: blur(10px);
}
```
**Explanation:**
- `position: sticky` keeps the navbar at the top when scrolling
- `z-index: 1000` ensures it stays above other content
- `backdrop-filter: blur(10px)` creates a frosted glass effect

```css
.nav-btn {
    background: rgba(139, 92, 246, 0.2);
    border: 2px solid rgba(139, 92, 246, 0.4);
    border-radius: 25px;
    transition: all 0.3s ease;
}
```
**Explanation:**
- Semi-transparent purple background (0.2 = 20% opacity)
- Rounded corners (25px = pill shape)
- `transition` makes changes smooth

```css
.nav-btn::before {
    content: '';
    position: absolute;
    left: -100%;
    background: linear-gradient(...);
}
.nav-btn:hover::before {
    left: 100%;
}
```
**Explanation:** Creates a sliding light effect on hover. The `::before` pseudo-element starts off-screen and slides across when you hover.

---

## 📝 Header Section

```css
.greeting {
    font-size: 3.5rem;
    background: linear-gradient(135deg, var(--purple-primary), var(--purple-secondary));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    animation: glow 2s ease-in-out infinite alternate;
}
```
**Explanation:**
- Large text (3.5rem)
- Gradient text effect: purple gradient applied to text
- `background-clip: text` makes the gradient show through the text
- `text-fill-color: transparent` makes the text transparent so gradient shows
- Glowing animation that pulses

```css
.animated-line {
    width: 200px;
    background: linear-gradient(90deg, transparent, var(--purple-primary), transparent);
    animation: expand 2s ease-in-out infinite;
}
```
**Explanation:** Creates a decorative line that expands and contracts with a purple gradient.

---

## 📦 Section Styles

```css
.section {
    background: rgba(15, 52, 96, 0.4);
    border-radius: 20px;
    backdrop-filter: blur(10px);
    border: 1px solid rgba(139, 92, 246, 0.2);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.section:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 30px rgba(139, 92, 246, 0.3);
}
```
**Explanation:**
- Semi-transparent dark blue background
- Rounded corners (20px)
- Glass effect with `backdrop-filter`
- On hover: lifts up 5px and adds purple shadow

```css
.section-title::after {
    content: '';
    position: absolute;
    width: 100px;
    height: 3px;
    background: linear-gradient(...);
}
```
**Explanation:** Adds an animated underline below section titles using the `::after` pseudo-element.

---

## 👤 Personal Information Cards

```css
.info-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}
```
**Explanation:** CSS Grid layout that automatically fits cards. Each card is at least 250px wide, and they fill available space.

```css
.info-card {
    display: flex;
    align-items: center;
    gap: 15px;
}
.info-card:hover {
    transform: translateX(10px);
}
```
**Explanation:**
- Flexbox layout for icon and text side-by-side
- On hover: slides 10px to the right

```css
.info-icon {
    animation: bounce 2s ease-in-out infinite;
}
```
**Explanation:** Icons bounce up and down continuously.

---

## 🎓 Education Timeline

```css
.education-timeline::before {
    content: '';
    position: absolute;
    width: 3px;
    background: linear-gradient(180deg, var(--purple-primary), var(--purple-secondary));
}
```
**Explanation:** Creates a vertical purple gradient line (timeline) using `::before`.

```css
.timeline-dot {
    width: 20px;
    height: 20px;
    border-radius: 50%;
    animation: pulse 2s ease-in-out infinite;
}
```
**Explanation:** Circular dots on the timeline that pulse (grow and shrink).

---

## 💼 Career Cards

```css
.career-card {
    background: linear-gradient(135deg, rgba(139, 92, 246, 0.2), rgba(167, 139, 250, 0.1));
}
.career-card:hover {
    transform: translateY(-10px) scale(1.05);
}
```
**Explanation:**
- Diagonal gradient background
- On hover: lifts up 10px and scales to 105% size

```css
.career-icon {
    animation: float 3s ease-in-out infinite;
}
```
**Explanation:** Icons float up and down slowly.

---

## 🎨 Skills Grid

```css
.skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
}
```
**Explanation:** Grid layout where each skill card is at least 280px wide.

```css
.skill-item {
    display: flex;
    flex-direction: column;
    min-height: 150px;
}
```
**Explanation:** Flexbox column layout so title and description stack vertically. Minimum height ensures consistency.

```css
.skill-item::before {
    left: -100%;
}
.skill-item:hover::before {
    left: 100%;
}
```
**Explanation:** Same sliding light effect as navigation buttons.

```css
.skill-title {
    border-bottom: 2px solid rgba(139, 92, 246, 0.3);
}
```
**Explanation:** Purple underline below skill titles.

---

## ✨ Animations

### fadeInDown
```css
@keyframes fadeInDown {
    from {
        opacity: 0;
        transform: translateY(-30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}
```
**Explanation:** Element fades in while sliding down from 30px above.

### glow
```css
@keyframes glow {
    from {
        text-shadow: 0 0 20px rgba(139, 92, 246, 0.5);
    }
    to {
        text-shadow: 0 0 30px rgba(139, 92, 246, 0.8), 0 0 40px rgba(167, 139, 250, 0.5);
    }
}
```
**Explanation:** Text shadow grows and changes color, creating a glowing effect.

### pulse
```css
@keyframes pulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.1); }
}
```
**Explanation:** Element scales from 100% to 110% and back, creating a pulsing effect.

### expand
```css
@keyframes expand {
    0%, 100% { transform: scaleX(1); }
    50% { transform: scaleX(1.2); }
}
```
**Explanation:** Element expands horizontally (120% width) and contracts back.

### bounce
```css
@keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-10px); }
}
```
**Explanation:** Element moves up 10px and back down.

### float
```css
@keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-15px); }
}
```
**Explanation:** Similar to bounce but slower and moves up 15px.

### slideInRight
```css
@keyframes slideInRight {
    from {
        opacity: 0;
        transform: translateX(-30px);
    }
    to {
        opacity: 1;
        transform: translateX(0);
    }
}
```
**Explanation:** Element fades in while sliding from left to right.

### drawLine
```css
@keyframes drawLine {
    from { height: 0; }
    to { height: 100%; }
}
```
**Explanation:** Line draws from top to bottom (height grows from 0 to 100%).

---

## 📱 Responsive Design

```css
@media (max-width: 768px) {
    .greeting {
        font-size: 2.5rem;
    }
    .skills-grid {
        grid-template-columns: 1fr;
    }
}
```
**Explanation:** For tablets and smaller screens:
- Reduces font sizes
- Stacks grid items in a single column
- Adjusts padding and spacing

```css
@media (max-width: 480px) {
    .nav-container {
        flex-direction: column;
    }
    .nav-btn {
        width: 100%;
    }
}
```
**Explanation:** For mobile phones:
- Navigation buttons stack vertically
- Buttons take full width
- Further reduces font sizes

---

## 🎯 Key CSS Concepts Used

1. **CSS Variables** - Reusable color values
2. **Flexbox** - For aligning items in rows/columns
3. **CSS Grid** - For responsive card layouts
4. **Pseudo-elements** (`::before`, `::after`) - For decorative elements
5. **Transitions** - Smooth property changes
6. **Animations** - Continuous or triggered effects
7. **Gradients** - Color transitions
8. **Backdrop Filter** - Glass/frosted effect
9. **Transform** - Moving, scaling, rotating elements
10. **Media Queries** - Responsive design for different screen sizes

---

## 💡 Tips

- **Opacity values** (0.0 to 1.0): Lower = more transparent
- **rgba()**: Red, Green, Blue, Alpha (transparency)
- **rem units**: Relative to root font size (1rem = 16px typically)
- **vh/vw**: Viewport height/width (100vh = full screen height)
- **z-index**: Higher numbers appear on top
- **transition**: Makes changes smooth over time
- **transform**: Moves/rotates/scales without affecting layout





