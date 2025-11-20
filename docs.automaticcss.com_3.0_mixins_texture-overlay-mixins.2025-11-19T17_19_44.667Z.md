[Skip to main content](https://docs.automaticcss.com/3.0/mixins/texture-overlay-mixins#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-white.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/mixins/texture-overlay-mixins)

- [4.x](https://docs.automaticcss.com/mixins/texture-overlay-mixins)
- [3.x](https://docs.automaticcss.com/3.0/mixins/texture-overlay-mixins)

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
- Texture & Overlay Mixins

Version: 3.x

On this page

# Texture & Overlay Mixins

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

Your custom [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays) are available as mixins, which makes it easy to assign them to BEM classes or global areas like the body tag.

## Texture Mixin [​](https://docs.automaticcss.com/3.0/mixins/texture-overlay-mixins\#texture-mixin "Direct link to Texture Mixin")

To apply your texture as a texture, use the `texture($number)` mixin. **As of right now, the mixins are only compatible with the numbered textures.** Even if you gave your texture a custom name, it can be referenced by its number without issue.

```css
body {
    @include texture(1);
}
```

Texture 1 will now be applied to the body tag of your site.

## Texture-Overlay Mixin [​](https://docs.automaticcss.com/3.0/mixins/texture-overlay-mixins\#texture-overlay-mixin "Direct link to Texture-Overlay Mixin")

![Enable Overlay Class on Textures](https://docs.automaticcss.com/assets/images/enable-overlay-class-becfaeab50ee2384851a1d98174132ee.webp)

To apply your texture as an overlay, ensure that the “Enable Overlay Class” option is on and then use the `texture-overlay($number)` mixin.

```css
body {
    @include texture-overlay(1);
}
```

Your texture will now be applied to the body tag as an overlay using a pseudo element.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Line Clamp Utilities](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities) [Next\\
\\
What are Mixins?](https://docs.automaticcss.com/3.0/mixins/what-are-mixins)

- [Texture Mixin](https://docs.automaticcss.com/3.0/mixins/texture-overlay-mixins#texture-mixin)
- [Texture-Overlay Mixin](https://docs.automaticcss.com/3.0/mixins/texture-overlay-mixins#texture-overlay-mixin)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.