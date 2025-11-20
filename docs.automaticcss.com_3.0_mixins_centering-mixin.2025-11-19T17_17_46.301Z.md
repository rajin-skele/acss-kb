[Skip to main content](https://docs.automaticcss.com/3.0/mixins/centering-mixin#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/mixins/centering-mixin)

- [4.x](https://docs.automaticcss.com/)
- [3.x](https://docs.automaticcss.com/3.0/mixins/centering-mixin)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Backgrounds](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Cards](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Colors](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Columns](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Dimension](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Elements](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Flexbox](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Forms](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Functions](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Fundamentals](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Grids](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Icons](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Layout](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Masks](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Mixins](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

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
- [Overlays](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Spacing](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/mixins/centering-mixin#)


- [Home page](https://docs.automaticcss.com/)
- Mixins
- Centering Mixin

Version: 3.x

On this page

# Centering Mixin

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

Automatic.css’ [centering classes](https://docs.automaticcss.com/3.0/layout/centering-classes) are powered by the `center()` mixin, which is also available for users to use on their own. Here’s what it looks like

```php
@include center($alignment, $output);
```

The `center()` mixin accepts two arguments: `$alignment` and `$output`.

The $alignment argument accepts all the same alignments that are available with the [centering classes](https://docs.automaticcss.com/3.0/layout/centering-classes):

- `all` – center across both axes
- `left` – center vertically, align left
- `right` – center vertically, align right
- `top` – center horizontally at the top
- `bottom` – center horizontally at the bottom

The $output arguments accepts:

- `full` – The full output
- `core` – The flex properties output only
- `tokens` – The tokens/values output only

It’s important to note that the `$alignment` argument defaults to “all” and the `$output` argument is not required.

If you want to center everything, it’s as easy as this (since “all” is the default):

```css
.my-centered-box {
  @include center;
}
```

Here’s an example of centering vertically, but aligning left:

```css
.my-centered-box {
  @include center(left);
}
```

And here’s an example of how to set initial centering and then manipulate it at a breakpoint using [breakpoint mixins](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins):

```css
.my-centered-box {
  @include center;
  @include breakpoint(l) {
    @include center(left, tokens);
  }
}
```

In the above example, the “tokens” output is all you need at each breakpoint when you’ve already established the full output for the current selector (by using the mixin once already). This is because the tokens output sets new values for the properties that already exist without repeating everything again. It’ll work even if you don’t use the “tokens” output, but the tokens output is more efficient.

## Why is my selector output twice? [​](https://docs.automaticcss.com/3.0/mixins/centering-mixin\#why-is-my-selector-output-twice "Direct link to Why is my selector output twice?")

When using the `center()` mixin, you’ll notice a double selector output. This is normal – the mixin is designed to double the selector to increase specificity and improve compatibility with various page builders.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Breakpoint Mixins](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins) [Next\\
\\
Content Grid Mixin](https://docs.automaticcss.com/3.0/mixins/content-grid-mixin)

- [Why is my selector output twice?](https://docs.automaticcss.com/3.0/mixins/centering-mixin#why-is-my-selector-output-twice)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.