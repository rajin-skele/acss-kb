[Skip to main content](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/dimension/object-fit-classes)

- [4.x](https://docs.automaticcss.com/dimension/object-fit-classes)
- [3.x](https://docs.automaticcss.com/3.0/dimension/object-fit-classes)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Backgrounds](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Cards](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Colors](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Columns](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Dimension](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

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
- [Display & Visibility](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Elements](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Flexbox](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Forms](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Functions](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Fundamentals](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Grids](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Icons](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Layout](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Masks](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Mixins](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Overlays](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Spacing](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/dimension/object-fit-classes#)


- [Home page](https://docs.automaticcss.com/)
- Dimension
- Object Fit Classes

Version: 3.x

# Object Fit Classes

There are situations where you need to set a width, [height](https://docs.automaticcss.com/3.0/dimension/height-classes), or [aspect ratio](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes) on an image that doesn’t respect the image’s original aspect ratio. When this occurs, the image “stretches” and looks warped.

**Object Fit** classes force the image to look appropriate in the new aspect ratio by cropping into the image (`.object-fit--cover`). Or, they force it back to its original aspect ratio within the new container bounds (`.object-fit--contain`).

Note: “Contain” is similar to the technique of letterboxing in video production. It’s used far less often than “cover.”

As is true with background images, you can also choose which area of the image to preserve (`.object-fit--[area]`) with “area” being one of the following named coordinates:

- top-left
- top-center
- top-right
- center-left
- center-right
- bottom-left
- bottom-center
- bottom-right

Note: There’s no center-center option because that’s the default position of object-fit.

Here’s an example of how and when to use object-fit classes:

```html
<img class="aspect--16-9 object-fit--cover object-fit--center-right" src="sample-image.jpg" />
```

In the above example `.aspect--16-9` changes the aspect ratio of the image to 16×9. The image had an original aspect ratio of 6×4, thus we need to use object-fit to prevent improper stretching. The class `.object-fit--cover` establishes that we want to use the cover method (cropping) and .`object-fit--center-right` instructs the browser to preserve the right-most side of the image when cropping.

Notice how all three classes are used simultaneously to achieve the desired outcome.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Masonry Layouts](https://docs.automaticcss.com/3.0/columns/masonry-layouts) [Next\\
\\
Content Width](https://docs.automaticcss.com/3.0/dimension/content-width)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.