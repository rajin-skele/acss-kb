[Skip to main content](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins)

- [4.x](https://docs.automaticcss.com/mixins/breakpoint-mixins)
- [3.x](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Backgrounds](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Cards](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Colors](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Columns](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Dimension](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Elements](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Flexbox](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Forms](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Functions](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Fundamentals](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Grids](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Icons](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Layout](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Masks](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Mixins](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

  - [Clickable Parent](https://docs.automaticcss.com/3.0/mixins/clickable-parent)
  - [Focus Parent](https://docs.automaticcss.com/3.0/mixins/focus-parent)
  - [Card Container Mixin](https://docs.automaticcss.com/3.0/mixins/card-container-mixin)
  - [Button Mixins](https://docs.automaticcss.com/3.0/mixins/button-mixins)
  - [Auto Grid Mixin](https://docs.automaticcss.com/3.0/mixins/auto-grid-mixin)
  - [Border Mixin](https://docs.automaticcss.com/3.0/mixins/border-mixin)
  - [Breakpoint Mixins](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins)
  - [Centering Mixin](https://docs.automaticcss.com/3.0/mixins/centering-mixin)
  - [Content Grid Mixin](https://docs.automaticcss.com/3.0/mixins/content-grid-mixin)
  - [Gradient Fades](https://docs.automaticcss.com/3.0/mixins/gradient-fades)
  - [Heading & Text Style Mixins](https://docs.automaticcss.com/3.0/mixins/heading-text-style-mixins)
  - [Icon Mixin](https://docs.automaticcss.com/3.0/mixins/icon-mixin)
  - [Line Clamp Utilities](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities)
  - [Texture & Overlay Mixins](https://docs.automaticcss.com/3.0/mixins/texture-overlay-mixins)
  - [What are Mixins?](https://docs.automaticcss.com/3.0/mixins/what-are-mixins)
- [Overlays](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Spacing](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins#)


- [Home page](https://docs.automaticcss.com/)
- Mixins
- Breakpoint Mixins

Version: 3.x

# Breakpoint Mixins

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

Note: Mixins only work within the custom SCSS area of the ACSS dashboard.

ACSS has mixins for both max-width and min-width media queries. These allow you to write dynamic media queries easily:

**Standard media query:**

```css
@include breakpoint(extension) {
  // Your CSS goes here.
}
```

**Mobile first media query:**

```css
@include breakpoint-up(extension) {
  // Your CSS goes here.
}
```

“Extension” is the name of the breakpoint extension, e.g., xl, l, m, s.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Border Mixin](https://docs.automaticcss.com/3.0/mixins/border-mixin) [Next\\
\\
Centering Mixin](https://docs.automaticcss.com/3.0/mixins/centering-mixin)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.