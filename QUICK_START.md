# Quick Reference Guide

## 🚀 Getting Started in 5 Minutes

### 1. Read This First
- [ ] [AI Usage Policy](AI_USAGE_POLICY.md) - **MANDATORY**
- [ ] [Assignment Instructions](ASSIGNMENT.md) - Complete details

### 2. Review the Design
- [ ] Open [Figma Design Link](https://www.figma.com/design/NHZSxuZJFqZoiuSDsy6uOS/LOAN-WEBSITE--Community-?t=JfWEraFSSdSX1kWP-0)
- [ ] Take screenshots or notes of key sections
- [ ] Identify color palette and fonts
- [ ] Note spacing and layout patterns

### 3. Start Coding
- [ ] Open `submission/index.html` in your editor
- [ ] Open `submission/css/style.css` in your editor
- [ ] Start with HTML structure first
- [ ] Add CSS styling second
- [ ] Test in browser frequently

## 📋 Essential Checklist

### HTML Requirements
- [ ] Semantic HTML5 elements
- [ ] Proper document structure
- [ ] Meta tags (viewport, charset)
- [ ] All sections from design
- [ ] Meaningful class names

### CSS Requirements
- [ ] Match Figma colors
- [ ] Match Figma typography
- [ ] Use CSS variables
- [ ] Responsive design
- [ ] Hover effects

### Before Submission
- [ ] Validate HTML (W3C)
- [ ] Validate CSS (W3C)
- [ ] Test on mobile
- [ ] Test on desktop
- [ ] Can explain all code

## 🎯 Common Sections to Implement

1. **Header/Navigation** - Logo + Menu + CTA button
2. **Hero Section** - Main headline + subtext + button
3. **Features** - 3-4 feature cards with icons
4. **Benefits/Process** - Steps or benefits list
5. **Footer** - Links + contact info + copyright

## 🔧 Quick Code Snippets

### Basic HTML Structure
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Loan Website</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header><!-- Navigation --></header>
    <main>
        <section class="hero"><!-- Hero content --></section>
        <section class="features"><!-- Features --></section>
    </main>
    <footer><!-- Footer content --></footer>
</body>
</html>
```

### Basic CSS Reset
```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

### Flexbox Container
```css
.container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
```

### Responsive Layout
```css
/* Mobile first */
.features {
    display: grid;
    grid-template-columns: 1fr;
    gap: 2rem;
}

/* Desktop */
@media (min-width: 768px) {
    .features {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

## 🆘 Quick Help

### Problem: Colors don't match
- Use color picker in Figma
- Use hex codes in CSS
- Use CSS variables for consistency

### Problem: Layout is broken on mobile
- Add viewport meta tag
- Use relative units (%, rem, em)
- Test with Chrome DevTools (F12)

### Problem: Elements not aligned
- Use flexbox or grid
- Check margin/padding values
- Use browser DevTools to inspect

### Problem: Code not working
- Check browser console (F12)
- Validate HTML and CSS
- Check for typos
- Ensure CSS file is linked

## 📚 Quick Resources
- [MDN Docs](https://developer.mozilla.org/) - Reference
- [CSS Tricks](https://css-tricks.com/) - Tutorials
- [Can I Use](https://caniuse.com/) - Browser support
- [RESOURCES.md](RESOURCES.md) - Full resource list

## ⏱️ Time Management

### Recommended Schedule
- **Day 1**: Read requirements, analyze design, plan structure
- **Day 2**: Build HTML structure
- **Day 3**: Add CSS styling
- **Day 4**: Implement responsive design
- **Day 5**: Test, refine, validate
- **Day 6**: Final review and submission

### Don't Wait Until the Last Day!
Starting early allows time for:
- Learning and understanding concepts
- Getting help when stuck
- Testing thoroughly
- Making refinements

## ✅ Final Pre-Submission Check

Run through this checklist before submitting:

1. **Code Quality**
   - [ ] HTML validates without errors
   - [ ] CSS validates without errors
   - [ ] Code is properly indented
   - [ ] Comments explain complex parts

2. **Functionality**
   - [ ] All links work
   - [ ] All images load
   - [ ] Responsive on mobile
   - [ ] Works in 2+ browsers

3. **Design**
   - [ ] Matches Figma design
   - [ ] Colors are correct
   - [ ] Fonts are correct
   - [ ] Spacing is similar

4. **Understanding**
   - [ ] Can explain all HTML elements
   - [ ] Can explain all CSS properties
   - [ ] Followed AI usage policy
   - [ ] Ready for code review

## 💪 You Got This!

Remember:
- Start simple, then enhance
- Test frequently
- Ask questions when stuck
- Understanding > Completion
- Learn from mistakes

---

**Need detailed information? See [ASSIGNMENT.md](ASSIGNMENT.md)**
**Need learning resources? See [RESOURCES.md](RESOURCES.md)**
