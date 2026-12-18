# CSS-imporatant-notes

## 20 Important CSS Questions and Answers

### 1. What is CSS?

**Answer:** CSS (Cascading Style Sheets) defines the presentation of HTML elements, including layout, colors, fonts, spacing, and responsive behavior.

### 2. What are the different ways to add CSS to a webpage?

**Answer:** CSS can be added using:

- Inline styles: `style="color: red"`
- Internal styles: `<style>...</style>` inside `<head>`
- External stylesheets: `<link rel="stylesheet" href="styles.css">`

External stylesheets are preferred for reusable and maintainable projects.

### 3. What is CSS specificity?

**Answer:** Specificity determines which CSS rule wins when multiple rules target the same element. The general priority is:

`Inline styles > IDs > Classes, attributes, and pseudo-classes > Elements and pseudo-elements`

Example: `#main` is more specific than `.container`, and `.container` is more specific than `div`.

### 4. What is the CSS cascade?

**Answer:** The cascade resolves conflicting declarations using origin, importance, specificity, and source order. In general, more specific rules win, and later rules win when specificity and importance are equal.

### 5. What does `!important` do?

**Answer:** `!important` gives a declaration the highest priority and overrides normal specificity:

```css
.message {
  color: red !important;
}
```

It should be used rarely because it makes styles difficult to maintain and override.

### 6. What is the CSS box model?

**Answer:** The box model describes the space occupied by an element:

```text
content + padding + border + margin
```

With `box-sizing: border-box`, `width` and `height` include the content, padding, and border.

### 7. What is the difference between `block`, `inline`, and `inline-block` elements?

**Answer:**

- `block`: Starts on a new line and accepts width and height.
- `inline`: Flows within text and does not accept width or height reliably.
- `inline-block`: Flows inline but accepts width and height.

### 8. What is the difference between `position: relative` and `position: absolute`?

**Answer:** `position: relative` moves an element relative to its normal position while keeping its layout space. `position: absolute` removes the element from normal flow and positions it relative to the nearest positioned ancestor.

### 9. What is `position: fixed`?

**Answer:** `position: fixed` positions an element relative to the browser viewport. It remains in place when the page scrolls.

### 10. What is `position: sticky`?

**Answer:** `position: sticky` acts like `relative` until the element reaches a defined scroll position, after which it behaves like `fixed` within its containing block.

### 11. What is Flexbox?

**Answer:** Flexbox is a one-dimensional layout system for arranging items in a row or column. Common properties include `flex-direction`, `justify-content`, `align-items`, `gap`, and `flex`.

```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 16px;
}
```

### 12. What is CSS Grid?

**Answer:** CSS Grid is a two-dimensional layout system for rows and columns.

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
```

### 13. What is the difference between Flexbox and Grid?

**Answer:** Flexbox is designed for one-dimensional layouts and content-driven sizing. Grid is designed for two-dimensional layouts and precise control over rows and columns. They are often used together.

### 14. What are pseudo-classes and pseudo-elements?

**Answer:** Pseudo-classes select elements based on state, such as `:hover`, `:focus`, and `:first-child`. Pseudo-elements style part of an element, such as `::before`, `::after`, and `::first-letter`.

### 15. What is the difference between `em`, `rem`, and `px`?

**Answer:**

- `px`: An absolute pixel unit.
- `em`: Relative to the font size of the element or its parent.
- `rem`: Relative to the root element's font size, usually `html`.

`rem` is commonly preferred for consistent typography and spacing.

### 16. What are media queries?

**Answer:** Media queries apply styles based on device or viewport characteristics, making responsive design possible.

```css
@media (max-width: 768px) {
  .container {
    flex-direction: column;
  }
}
```

### 17. What is the difference between `display: none` and `visibility: hidden`?

**Answer:** `display: none` removes the element from layout and occupies no space. `visibility: hidden` hides the element but keeps its layout space.

### 18. What are CSS transitions and animations?

**Answer:** Transitions animate a property from one value to another during a state change. Animations use keyframes for more complex, repeatable sequences.

```css
.button {
  transition: background-color 0.3s ease;
}

@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}
```

### 19. What is inheritance in CSS?

**Answer:** Inherited properties pass values from a parent element to its descendants. Examples include `color` and `font-family`. Properties such as `margin`, `padding`, and `border` are not inherited.

### 20. How can you improve CSS performance and maintainability?

**Answer:** Use reusable classes, avoid unnecessary `!important`, keep selectors simple, remove unused CSS, minimize deep specificity, use logical naming conventions, and prefer external stylesheets.