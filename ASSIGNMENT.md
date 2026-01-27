# Assignment 2: Loan Website Landing Page

## Overview
Create a responsive landing page for a loan website based on the provided Figma design. This assignment will help you practice HTML structure, CSS styling, and responsive design principles.

## ⚠️ MANDATORY: Read First
**Before starting this assignment, you MUST read and understand the [AI Usage Policy](AI_USAGE_POLICY.md).**

## Design Reference
- **Figma Design Link**: [LOAN WEBSITE Community Design](https://www.figma.com/design/NHZSxuZJFqZoiuSDsy6uOS/LOAN-WEBSITE--Community-?t=JfWEraFSSdSX1kWP-0)
- Review the design carefully and note all the sections, colors, typography, and layout details

## Learning Objectives
By completing this assignment, you will:
- Practice creating semantic HTML structure
- Apply CSS styling to match a design specification
- Implement responsive layouts using modern CSS techniques
- Understand the box model, flexbox, and grid layouts
- Learn proper code organization and file structure

## Requirements

### 1. HTML Structure (40 points)
- [ ] Use semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`)
- [ ] Create a proper document structure with `<!DOCTYPE html>`, `<html>`, `<head>`, and `<body>`
- [ ] Include appropriate meta tags (viewport, charset, description)
- [ ] Use meaningful class names and IDs
- [ ] Ensure proper heading hierarchy (h1, h2, h3)
- [ ] Include all sections visible in the Figma design

### 2. CSS Styling (40 points)
- [ ] Match colors, fonts, and spacing from the Figma design
- [ ] Implement proper typography (font families, sizes, weights, line heights)
- [ ] Use CSS variables for consistent theming (colors, spacing)
- [ ] Apply the box model correctly (margin, padding, border)
- [ ] Create hover effects for interactive elements
- [ ] Ensure visual hierarchy matches the design

### 3. Responsive Design (10 points)
- [ ] Website should work on desktop screens (1200px+)
- [ ] Implement mobile-friendly layout (320px - 768px)
- [ ] Use media queries for responsive breakpoints
- [ ] Test on different screen sizes

### 4. Code Quality (10 points)
- [ ] Clean, well-organized code with proper indentation
- [ ] Meaningful comments explaining complex sections
- [ ] Separate CSS file (not inline styles)
- [ ] No broken links or missing resources
- [ ] Valid HTML and CSS (use W3C validators)

## Project Structure
```
assignment_2/
├── AI_USAGE_POLICY.md
├── ASSIGNMENT.md
├── README.md
├── submission/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   ├── images/
│   │   └── (your images here)
│   └── README.md (optional: document your design decisions)
```

## Getting Started

### Step 1: Analyze the Design
1. Open the Figma design link
2. Study the layout, sections, and components
3. Note the color palette and typography
4. Identify reusable patterns and components
5. Sketch out the HTML structure on paper

### Step 2: Set Up Your Files
1. Create the folder structure shown above
2. Create `index.html` in the `submission/` folder
3. Create `style.css` in the `submission/css/` folder
4. Set up basic HTML boilerplate

### Step 3: Build Incrementally
1. Start with HTML structure (header, sections, footer)
2. Add content to each section
3. Apply basic CSS styling
4. Refine spacing, colors, and typography
5. Add responsive design
6. Test and refine

## Design Sections to Implement

Based on typical loan website designs, your page should include:

1. **Header/Navigation**
   - Logo
   - Navigation menu
   - Call-to-action button

2. **Hero Section**
   - Headline
   - Subheading
   - Call-to-action button(s)
   - Hero image or background

3. **Features/Services Section**
   - Multiple feature cards or columns
   - Icons or images
   - Descriptive text

4. **Benefits/How It Works Section**
   - Step-by-step process or benefits list
   - Supporting visuals

5. **Testimonials/Trust Section** (if in design)
   - Customer reviews or trust indicators

6. **Footer**
   - Contact information
   - Links
   - Social media icons
   - Copyright notice

## Tips for Success

### HTML Best Practices:
- Use semantic elements for better accessibility
- Keep your HTML structure clean and logical
- Use descriptive class names (e.g., `hero-section`, `feature-card`)
- Validate your HTML using [W3C Validator](https://validator.w3.org/)

### CSS Best Practices:
- Use CSS variables for colors and repeated values
- Organize your CSS logically (layout, typography, components)
- Use flexbox or grid for layouts instead of floats
- Mobile-first approach: write mobile styles first, then add desktop styles
- Validate your CSS using [W3C CSS Validator](https://jigsaw.w3.org/css-validator/)

### Responsive Design Tips:
- Use relative units (%, em, rem, vh, vw) instead of fixed pixels where appropriate
- Test with browser developer tools (F12 → Device toolbar)
- Common breakpoints: 320px (mobile), 768px (tablet), 1024px (desktop)

## Resources

### Recommended Reading:
- [MDN HTML Documentation](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [MDN CSS Documentation](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [CSS Tricks - A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [CSS Tricks - A Complete Guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)

### Tools:
- [W3C HTML Validator](https://validator.w3.org/)
- [W3C CSS Validator](https://jigsaw.w3.org/css-validator/)
- [Can I Use](https://caniuse.com/) - Check browser compatibility

## Submission Guidelines

### What to Submit:
1. All files in the `submission/` folder
2. Working `index.html` file that can be opened in a browser
3. `style.css` with all your styling
4. Any images used in the `images/` folder
5. (Optional) README.md documenting your design decisions

### Before Submission Checklist:
- [ ] I have read and followed the AI Usage Policy
- [ ] All links and images work correctly
- [ ] The page displays correctly in at least two browsers
- [ ] I have tested responsive design on mobile and desktop
- [ ] My HTML validates without errors
- [ ] My CSS validates without errors
- [ ] I can explain every line of code in my submission
- [ ] The design closely matches the Figma reference

## Grading Rubric

| Category | Points | Criteria |
|----------|--------|----------|
| HTML Structure | 40 | Semantic HTML, proper structure, all sections implemented |
| CSS Styling | 40 | Matches design, proper use of CSS, visual appeal |
| Responsive Design | 10 | Works on mobile and desktop, proper media queries |
| Code Quality | 10 | Clean code, organization, comments, validation |
| **Total** | **100** | |

### Bonus Points (up to 10 extra):
- Exceptional attention to detail matching the design
- Advanced CSS techniques (animations, transitions)
- Accessibility features (ARIA labels, keyboard navigation)
- Cross-browser testing documentation

## Timeline
- **Assignment Released**: [To be announced]
- **Due Date**: [To be announced]
- **Late Submission**: [Policy to be announced]

## Getting Help

### When Stuck:
1. Review course materials and lectures
2. Check the recommended resources above
3. Ask specific questions (not "do it for me")
4. Attend office hours or lab sessions
5. Discuss concepts with classmates (but write your own code!)

### Remember:
- Start early - don't wait until the last minute
- Build incrementally and test frequently
- Understanding is more important than completion
- Ask questions when you're stuck, but try first!

## Academic Integrity

This is an **individual assignment**. You may:
- Discuss general concepts with classmates
- Ask for help understanding errors or concepts
- Use online resources for learning

You may NOT:
- Copy code from classmates
- Submit code you don't understand
- Share your complete solution with others

**By submitting this assignment, you affirm that the work is your own and that you understand all code submitted.**

---

Good luck! Remember, the goal is to learn and grow your skills. Take your time, understand each concept, and build something you're proud of! 🚀
