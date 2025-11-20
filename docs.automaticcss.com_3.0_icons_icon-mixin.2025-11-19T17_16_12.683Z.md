[Skip to main content](https://docs.automaticcss.com/3.0/icons/icon-mixin#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/icons/icon-mixin)

- [4.x](https://docs.automaticcss.com/icons/icon-mixin)
- [3.x](https://docs.automaticcss.com/3.0/icons/icon-mixin)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Backgrounds](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Cards](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Colors](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Columns](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Dimension](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Elements](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Flexbox](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Forms](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Functions](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Fundamentals](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Grids](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Icons](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

  - [Icon Framework](https://docs.automaticcss.com/3.0/icons/icon-framework)
  - [Icon Mixin](https://docs.automaticcss.com/3.0/icons/icon-mixin)
- [Layout](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Masks](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Mixins](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Overlays](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Spacing](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/icons/icon-mixin#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/icons/icon-mixin#)


- [Home page](https://docs.automaticcss.com/)
- Icons
- Icon Mixin

Version: 3.x

# Icon Mixin

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

You can apply Icon Framework styling to any icon using the Icon Mixin.

The syntax for the icon mixin is `icon($style, $box-style)` with both `$style` and `$box-style` being optional arguments\*.

Here’s an example of the most basic use of the mixin, which will apply whatever your default icon style is.

```css
.my-icon {   @include icon; }
```

If you need to call a specific style, you can do that like this:

```css
.my-icon {   @include icon(dark); }
```

This will apply the dark icon style. Acceptable values are `light` or `dark`.

Lastly, you can also control whether the boxed icon styles will apply or not:

```css
.my-icon {   @include icon(dark, off); }
```

The acceptable values for `$box-style` are `box` (sets style to boxed) or any value not equal to “box.” If the value is anything other than “box” then the boxed styles will not be applied.

Additionally, it’s important to remember that arguments are answered in order and you can’t answer a second argument without answering a first argument.

This is invalid:

```css
.my-icon {   @include icon(box); }
```

\\* The `$style` argument is only optional when not answering the `$box-style` argument.

Additionally, you should keep in mind that the best scenario for overriding the box styling is when you have boxed icons set as the default and you need a specific icon or group of icons to not have boxed styling.

If boxed icon styling is set to off by default, calling it with the mixin won’t work out of the box because ACSS doesn’t load variables or code for features that are turned off. You would need to add these things by hand to make this work.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Icon Framework](https://docs.automaticcss.com/3.0/icons/icon-framework) [Next\\
\\
Centering Classes](https://docs.automaticcss.com/3.0/layout/centering-classes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.