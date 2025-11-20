[Skip to main content](https://docs.automaticcss.com/3.0/mixins/content-grid-mixin#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-white.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/mixins/content-grid-mixin)

- [4.x](https://docs.automaticcss.com/mixins/content-grid-mixin)
- [3.x](https://docs.automaticcss.com/3.0/mixins/content-grid-mixin)

Search

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/accessibility/clickable-parent)

- [Backgrounds](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system)

- [Builder Configuration](https://docs.automaticcss.com/3.0/builder-configuration/how-to-setup-acss-with-bricks-builder)

- [Buttons & Links](https://docs.automaticcss.com/3.0/buttons-links/buttons)

- [Cards](https://docs.automaticcss.com/3.0/cards/card-framework)

- [Colors](https://docs.automaticcss.com/3.0/colors/semantic-colors)

- [Columns](https://docs.automaticcss.com/3.0/columns/css-columns)

- [Dimension](https://docs.automaticcss.com/3.0/dimension/object-fit-classes)

- [Display & Visibility](https://docs.automaticcss.com/3.0/display-visibility/display-classes)

- [Elements](https://docs.automaticcss.com/3.0/elements/ribbons)

- [Flexbox](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids)

- [Forms](https://docs.automaticcss.com/3.0/forms/form-styling-basics)

- [Functions](https://docs.automaticcss.com/3.0/functions/calc)

- [Fundamentals](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class)

- [Grids](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids)

- [Icons](https://docs.automaticcss.com/3.0/icons/icon-framework)

- [Layout](https://docs.automaticcss.com/3.0/layout/centering-classes)

- [Masks](https://docs.automaticcss.com/3.0/masks/gradient-fades)

- [Mixins](https://docs.automaticcss.com/3.0/mixins/clickable-parent)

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
- [Overlays](https://docs.automaticcss.com/3.0/overlays/overlay-classes)

- [Position & Z-index](https://docs.automaticcss.com/3.0/position-zindex/position-classes)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/setup/how-to-install-acss)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes)

- [Spacing](https://docs.automaticcss.com/3.0/spacing/padding-classes)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/typography/default-typography-styling)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem)


- [Home page](https://docs.automaticcss.com/)
- Mixins
- Content Grid Mixin

Version: 3.x

# Content Grid Mixin

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

You can deploy a [content grid layout](https://docs.automaticcss.com/3.0/grids/content-grid) to any box with the `content-grid()` mixin.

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
Centering Mixin](https://docs.automaticcss.com/3.0/mixins/centering-mixin) [Next\\
\\
Gradient Fades](https://docs.automaticcss.com/3.0/mixins/gradient-fades)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.