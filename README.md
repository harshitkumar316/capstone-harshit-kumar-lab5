# Web Dev I Lab Assignment 5: Capstone – Responsive Website Project

## 1. Project Title & Theme
- **Project Title:** Learnify – Online Learning Platform
- **Theme Chosen:** Online Learning Platform
- **Student Name:** Harshit Kumar (BCA AI & DS - Sec B)

## 2. Short Description of Sections Implemented
- **Header & Navigation (`<header>`, `<nav>`):** Sticky top bar featuring the Learnify brand logo, course search bar, internal navigation links, Login/Sign Up buttons, and an accessible "Skip to main content" link.
- **Hero Banner (`<section>`):** Full-width gradient banner with headline, tagline, and course search CTA form.
- **Popular Categories (`<section>`):** Responsive CSS Grid showcasing 8 learning categories with hover lift animations.
- **Featured Courses & Filter Bar (`<section>`, `<aside>`, `<article>`):** Visual filter controls (Level, Price, Certificate) paired with a 3-column grid of course cards containing custom SVG thumbnails, ratings, pricing, and enrollment buttons.
- **Student Testimonials & Pricing Plans (`<section>`, `<article>`):** Learner reviews and a 3-tier pricing comparison grid highlighting the Pro Learner plan.
- **Inquiry Form & Footer (`<form>`, `<footer>`):** Validated contact/inquiry form with labels and placeholders, followed by a dark footer with quick links and SVG social icons.

## 3. Breakpoints Used & Main Layout Techniques
- **Layout Techniques:** CSS Flexbox (header, search bars, course metadata, footer) and CSS Grid (categories, featured courses, testimonials, pricing plans) with CSS custom properties (`:root`) and relative units (`rem`, `%`).
- **Responsive Breakpoints:**
  - **Mobile (`<= 767px`):** Single-column stacked layout for navigation, hero search, and all card grids.
  - **Tablet (`>= 768px` / `48rem`):** Horizontal header and hero search bar, plus 3-column grids for categories, courses, testimonials, and pricing.
  - **Desktop (`>= 1024px` / `64rem`):** Expands categories to a 6-column grid and scales hero spacing and typography.

## 4. How to Open & View
1. Download or clone this repository to your local machine.
2. Open the `index.html` file in any modern web browser (Chrome, Edge, or Firefox).
3. To test responsiveness, open Developer Tools (`Ctrl + Shift + I`) and toggle the Device Toolbar (`Ctrl + Shift + M`) across mobile, tablet, and desktop widths.
