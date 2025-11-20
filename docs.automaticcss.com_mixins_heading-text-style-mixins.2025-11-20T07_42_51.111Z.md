[Skip to main content](https://docs.automaticcss.com/mixins/heading-text-style-mixins#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[4.x](https://docs.automaticcss.com/mixins/heading-text-style-mixins)

- [4.x](https://docs.automaticcss.com/mixins/heading-text-style-mixins)
- [3.x](https://docs.automaticcss.com/3.0/mixins/heading-text-style-mixins)

Search````

- [Welcome](https://docs.automaticcss.com/)
- [Getting Started](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Accessibility](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Backgrounds](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Borders & Dividers](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Builder Configuration](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Buttons & Links](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Cards](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Colors](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Columns](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Dimension](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Display & Visibility](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Elements](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Flexbox](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Forms](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Functions](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Fundamentals](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Grids](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Icons](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Layout](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Masks](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Mixins](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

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
- [Overlays](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Position & Z-index](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Recipes](https://docs.automaticcss.com/recipes)

- [Shadow & Filters](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Spacing](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Textures & Overlays](https://docs.automaticcss.com/textures-overlays)
- [Typography](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)

- [Workflow enhancements](https://docs.automaticcss.com/mixins/heading-text-style-mixins#)


- [Home page](https://docs.automaticcss.com/)
- Mixins
- Heading & Text Style Mixins

Version: 4.x

On this page

# Heading & Text Style Mixins

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

Note: Mixins only work within the custom SCSS area of the ACSS dashboard.

## Heading Styles [​](https://docs.automaticcss.com/mixins/heading-text-style-mixins\#heading-styles "Direct link to Heading Styles")

You can apply any heading level’s global styles to a custom selector using `@heading-style();`

```css
.custom-heading {
    @include heading-style(h2);
}
```

This will attach all global heading styles as well as any styles specific to the heading level you reference, but will not output any properties that have a null value.

### Text Styles [​](https://docs.automaticcss.com/mixins/heading-text-style-mixins\#text-styles "Direct link to Text Styles")

You can apply any text level’s global styles to a custom selector using `@text-style();`

```css
.custom-text {
    @include text-style(l);
}
```

This will attach all global text styles as well as any styles specific to the text level you reference, but will not output any properties that have a null value.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Gradient Fades](https://docs.automaticcss.com/mixins/gradient-fades) [Next\\
\\
Icon Mixin](https://docs.automaticcss.com/mixins/icon-mixin)

- [Heading Styles](https://docs.automaticcss.com/mixins/heading-text-style-mixins#heading-styles)
  - [Text Styles](https://docs.automaticcss.com/mixins/heading-text-style-mixins#text-styles)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.