[Skip to main content](https://docs.automaticcss.com/mixins/content-grid-mixin#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[4.x](https://docs.automaticcss.com/mixins/content-grid-mixin)

- [4.x](https://docs.automaticcss.com/mixins/content-grid-mixin)
- [3.x](https://docs.automaticcss.com/3.0/mixins/content-grid-mixin)

Search````

- [Welcome](https://docs.automaticcss.com/)
- [Getting Started](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Accessibility](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Backgrounds](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Borders & Dividers](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Builder Configuration](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Buttons & Links](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Cards](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Colors](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Columns](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Dimension](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Display & Visibility](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Elements](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Flexbox](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Forms](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Functions](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Fundamentals](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Grids](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Icons](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Layout](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Masks](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Mixins](https://docs.automaticcss.com/mixins/content-grid-mixin#)

  - [Clickable Parent](https://docs.automaticcss.com/mixins/clickable-parent)
  - [Focus Parent](https://docs.automaticcss.com/mixins/focus-parent)
  - [Card Container Mixin](https://docs.automaticcss.com/mixins/card-container-mixin)
  - [Button Mixins](https://docs.automaticcss.com/mixins/button-mixins)
  - [Auto Grid Mixin](https://docs.automaticcss.com/mixins/auto-grid-mixin)
  - [Border Mixin](https://docs.automaticcss.com/mixins/border-mixin)
  - [Breakpoint Mixins](https://docs.automaticcss.com/mixins/breakpoint-mixins)
  - [Centering Mixin](https://docs.automaticcss.com/mixins/center-mixin)
  - [Content Grid Mixin](https://docs.automaticcss.com/mixins/content-grid-mixin)
  - [Gradient Fades](https://docs.automaticcss.com/mixins/gradient-fades)
  - [Heading & Text Style Mixins](https://docs.automaticcss.com/mixins/heading-text-style-mixins)
  - [Icon Mixin](https://docs.automaticcss.com/mixins/icon-mixin)
  - [Line Clamp Utilities](https://docs.automaticcss.com/mixins/line-clamp-utilities)
  - [Texture & Overlay Mixins](https://docs.automaticcss.com/mixins/texture-overlay-mixins)
  - [What are Mixins?](https://docs.automaticcss.com/mixins/what-are-mixins)
- [Overlays](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Position & Z-index](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Recipes](https://docs.automaticcss.com/recipes)

- [Shadow & Filters](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Spacing](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Textures & Overlays](https://docs.automaticcss.com/textures-overlays)
- [Typography](https://docs.automaticcss.com/mixins/content-grid-mixin#)

- [Workflow enhancements](https://docs.automaticcss.com/mixins/content-grid-mixin#)


- [Home page](https://docs.automaticcss.com/)
- Mixins
- Content Grid Mixin

Version: 4.x

# Content Grid Mixin

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

You can deploy a [content grid layout](https://docs.automaticcss.com/grids/content-grid) to any box with the `content-grid()` mixin.

```php
.my-awesome-grid {   @include content-grid; }
```

This is an argument-less mixin that’s essentially plug and play. Once you’ve applied it to a box, you can assign children to content grid zones using the `grid-column` property.

```css
.my-awesome-grid > :is(figure, picture, img) {
    grid-column: feature;
}
```

The above example assigns all figure elements, picture elements, and images to the “feature” zone.

You can also still use all the content grid `.feature--` utility classes, assuming you have them turned on.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Centering Mixin](https://docs.automaticcss.com/mixins/center-mixin) [Next\\
\\
Gradient Fades](https://docs.automaticcss.com/mixins/gradient-fades)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.