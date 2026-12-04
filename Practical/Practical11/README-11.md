# Practical 23–24: Student Profile Webpage (CSS Selectors, Specificity & Inheritance)

## Objective
Create a student profile webpage demonstrating element, class, ID, attribute, and combined selectors along with specificity and inheritance.

## Files Included
- `practical_23-24_selectors.html`
- `practical_23-24_profile.css`

## Concepts Demonstrated
- **CSS Inheritance:** Inheriting `font-family`, `color`, and `line-height` from `body` down to nested elements.
- **Specificity Hierarchy:** Resolving conflicting text colors across an element selector (`p` → `0-0-1`), class selector (`.highlight` → `0-1-0`), and ID selector (`#special-note` → `1-0-0`).
- **Combinator Selectors:** Child (`>`), descendant (space), and adjacent sibling (`+`) selectors.
- **Attribute Selectors:** Exact match (`a[target="_blank"]`), prefix match (`a[href^="mailto:"]`), and custom data attribute (`a[data-type="document"]`).

## How to Run
Keep both `practical_23-24_selectors.html` and `practical_23-24_profile.css` in the same folder, then open `practical_23-24_selectors.html` in your browser.
