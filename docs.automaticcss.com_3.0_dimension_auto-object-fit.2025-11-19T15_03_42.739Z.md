[Skip to main content](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/dimension/auto-object-fit)

- [4.x](https://docs.automaticcss.com/dimension/auto-object-fit)
- [3.x](https://docs.automaticcss.com/3.0/dimension/auto-object-fit)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Backgrounds](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Cards](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Colors](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Columns](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Dimension](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

  - [Object Fit Classes](https://docs.automaticcss.com/3.0/dimension/object-fit-classes)
  - [Content Width](https://docs.automaticcss.com/3.0/dimension/content-width)
  - [Content Width (Safe)](https://docs.automaticcss.com/3.0/dimension/content-width-safe)
  - [Header Height](https://docs.automaticcss.com/3.0/dimension/header-height)
  - [Breakout Classes](https://docs.automaticcss.com/3.0/dimension/breakout-classes)
  - [Height Classes](https://docs.automaticcss.com/3.0/dimension/height-classes)
  - [Aspect Ratio Classes](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes)
  - [Width Utilities](https://docs.automaticcss.com/3.0/dimension/width-utilities)
  - [Boxed Layout](https://docs.automaticcss.com/3.0/dimension/boxed-layout)
  - [Scroll Offset](https://docs.automaticcss.com/3.0/dimension/scroll-offsets)
  - [Auto Object Fit](https://docs.automaticcss.com/3.0/dimension/auto-object-fit)
- [Display & Visibility](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Elements](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Flexbox](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Forms](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Functions](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Fundamentals](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Grids](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Icons](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Layout](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Masks](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Mixins](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Overlays](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Spacing](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/dimension/auto-object-fit#)


- [Home page](https://docs.automaticcss.com/)
- Dimension
- Auto Object Fit

Version: 3.x

# Auto Object Fit

Are you tired of setting `object-fit: cover;` every single time you change the dimensions of an image or set an [aspect ratio](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes)? Just turn on ACSS’ automatic `object-fit` feature under Options > Workflow Enhancements.

![Auto Object Fit](https://docs.automaticcss.com/assets/images/auto-object-fit-b974bd9c1a6f2f95679323bfb0088507.webp)

Auto Object Fit

This setting will automatically set images to `object-fit: cover;` allowing you to freely manipulate image dimensions without warping and without extra handling.

Note that ACSS does this with the following two variables:

- `--object-fit`
- `--object-position`

This means that you’re free to adjust the object-fit and position at any point in time on any image or even large groups of images.

For example, if you wanted all images in a page, template, or box to be set to `contain` instead of `cover`, you could do this:

```css
.this-specific-area {
    --object-fit: contain;
}
```

Now all your images will use the new value of `contain`. This is a great time-saving feature that presents zero limitations to your workflow.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Scroll Offset](https://docs.automaticcss.com/3.0/dimension/scroll-offsets) [Next\\
\\
Display Classes](https://docs.automaticcss.com/3.0/display-visibility/display-classes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.