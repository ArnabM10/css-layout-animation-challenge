<div align="center">

# CSS Layout & Animation Challenge

A clean, modern single-page showcase of **Flexbox**, **CSS Grid** and **CSS animations**, built with semantic HTML5 and pure CSS3. No JavaScript, no frameworks.

[**🔗 Live Demo**](https://arnabm10.github.io/css-layout-animation-challenge/) · [**📂 Source Code**](https://github.com/ArnabM10/css-layout-animation-challenge)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![No JavaScript](https://img.shields.io/badge/JavaScript-none-lightgrey)
![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-222?logo=github)

</div>

---

## 📖 About

This project is a front-end practice challenge split into three focused tasks. Each one demonstrates a core CSS skill using clean, well-commented code and a cohesive design system based on CSS variables.

## ✨ Features

### 1. Flexbox Layout

---

- Responsive row of three feature cards using `display: flex`, `justify-content`, `align-items` and `gap`
- Flexible card widths with `flex: 1 1 0`
- Smooth hover elevation
- Cards stack vertically below **768px**

### 2. CSS Grid Layout

---

- Six-item dashboard built with `repeat(auto-fit, minmax())`
- Columns rearrange automatically across desktop, tablet and mobile, with no breakpoints needed
- Uniform spacing, subtle borders and shadows, and a clear visual hierarchy

### 3. CSS Animations

---

Five subtle components built with `transition`, `transform` and `@keyframes`:

| Component                   | Technique                                                   |
| --------------------------- | ----------------------------------------------------------- |
| Button hover animation      | Animated background fill using `scaleX` on a pseudo-element |
| Loading spinner             | Infinite `@keyframes` rotation                              |
| Fade-in content reveal      | Staggered `fadeInUp` keyframes with `animation-delay`       |
| Card lift effect            | `translateY` with a layered glow shadow                     |
| Animated underline nav link | Underline reveal using `::after` and `transform-origin`     |

## 🛠️ Tech Stack

---

- **HTML5**: semantic elements (`header`, `nav`, `main`, `section`, `article`, `footer`)
- **CSS3**: custom properties, Flexbox, Grid, transitions, keyframe animations, media queries
- **No JavaScript and no external libraries**

## ♿ Accessibility & Best Practices

---

- Semantic landmarks and labelled navigation
- Visible `:focus-visible` outlines for keyboard users
- `prefers-reduced-motion` support to disable animations on request
- Fully responsive layout
- Animations use `transform` and `opacity` for smooth performance

## 📁 Project Structure

---

```
css-layout-animation-challenge/
├── index.html        # Page markup
├── css/
│   └── style.css     # All styles, organised by section
└── README.md
```

## 🚀 Getting Started

---

No build step is required.

```bash
# 1. Clone the repository
git clone https://github.com/ArnabM10/css-layout-animation-challenge.git

# 2. Open the project folder
cd css-layout-animation-challenge

# 3. Open index.html in your browser
```

For live reloading, open the folder in VS Code and use the **Live Server** extension.

## 🎨 Customisation

---

All colours, spacing, radii, shadows and motion timings are defined as CSS variables at the top of `css/style.css`:

```css
:root {
  --color-primary: #4f46e5;
  --space-5: 1.5rem;
  --radius: 14px;
  --duration: 0.3s;
}
```

Change a variable once and the whole page updates.

## 🌐 Deployment

---

This site is hosted with **GitHub Pages** from the `main` branch (root folder):
**https://arnabm10.github.io/css-layout-animation-challenge/**

## 📚 What I Learned

---

- Building responsive layouts with Flexbox and Grid
- Using `auto-fit` with `minmax()` for breakpoint-free responsiveness
- Creating performant animations with `transform` and `@keyframes`
- Structuring maintainable CSS with a variable-based design system

---

<div align="center">

If you found this useful, consider giving it a ⭐

</div>
