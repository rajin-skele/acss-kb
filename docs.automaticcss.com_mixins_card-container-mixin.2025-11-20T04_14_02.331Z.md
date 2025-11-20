[Skip to main content](https://docs.automaticcss.com/mixins/card-container-mixin#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[4.x](https://docs.automaticcss.com/mixins/card-container-mixin)

- [4.x](https://docs.automaticcss.com/mixins/card-container-mixin)
- [3.x](https://docs.automaticcss.com/3.0/mixins/card-container-mixin)

Search````

- [Welcome](https://docs.automaticcss.com/)
- [Getting Started](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Accessibility](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Backgrounds](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Borders & Dividers](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Builder Configuration](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Buttons & Links](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Cards](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Colors](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Columns](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Dimension](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Display & Visibility](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Elements](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Flexbox](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Forms](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Functions](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Fundamentals](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Grids](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Icons](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Layout](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Masks](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Mixins](https://docs.automaticcss.com/mixins/card-container-mixin#)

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
- [Overlays](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Position & Z-index](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Recipes](https://docs.automaticcss.com/recipes)

- [Shadow & Filters](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Spacing](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Textures & Overlays](https://docs.automaticcss.com/textures-overlays)
- [Typography](https://docs.automaticcss.com/mixins/card-container-mixin#)

- [Workflow enhancements](https://docs.automaticcss.com/mixins/card-container-mixin#)


- [Home page](https://docs.automaticcss.com/)
- Mixins
- Card Container Mixin

Version: 4.x

On this page

# Card Container Mixin

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

The Card Container Mixin is used for applying container query styles to any card in the [Card Framework](https://docs.automaticcss.com/cards/card-framework).

## Example [​](https://docs.automaticcss.com/mixins/card-container-mixin\#example "Direct link to Example")

```css
.your-card {
    @include card-container("inline-size > 767px") {
        // Your styles here
    }
}
```

Make sure the following are true in order for this mixin to work:

1. The Card Framework is turned on.
2. Auto Container Query support for Cards is turned on.
3. The range syntax is expressed in quotes.
4. The selector you’re targeting (`.your-card`) has enough specificity to override the non-container query styles.

If you run into specificity issues that are causing your container query styles to not work, you can use the double selector trick to increase the specificity:

```css
.your-card.your-card {
    @include card-container("inline-size > 767px") {
        // Your styles here
    }
}
```

In many page builder scenarios, it might be better to use the [Card Container Recipe](https://docs.automaticcss.com/recipes/card-container-recipe) instead of this mixin, since you’ll be able to keep all your CSS attached to the actual card element.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Focus Parent](https://docs.automaticcss.com/mixins/focus-parent) [Next\\
\\
Button Mixins](https://docs.automaticcss.com/mixins/button-mixins)

- [Example](https://docs.automaticcss.com/mixins/card-container-mixin#example)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.