[Skip to main content](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg)

- [4.x](https://docs.automaticcss.com/backgrounds/is-background-is-bg)
- [3.x](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Backgrounds](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

  - [Background Color Classes](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes)
  - [“Is Background” (.is-bg)](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg)
- [Borders & Dividers](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Cards](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Colors](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Columns](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Dimension](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Elements](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Flexbox](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Forms](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Functions](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Fundamentals](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Grids](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Icons](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Layout](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Masks](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Mixins](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Overlays](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Spacing](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#)


- [Home page](https://docs.automaticcss.com/)
- Backgrounds
- “Is Background” (.is-bg)

Version: 3.x

On this page

# “Is Background” (.is-bg)

3.2.10

It’s a very common requirement in web design to take an element and place it in the background. Or, more commonly, _as_ the background.

Doing this requires specific CSS on the element in question as well as CSS changes to the direct parent of the element.

In Automatic.css, it’s achieved with one simple utility class: `.is-bg`.

## Making a real image a background image [​](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg\#making-a-real-image-a-background-image "Direct link to Making a real image a background image")

Advanced developers often want to use real images as background images instead of using the CSS `background-image` property. This is because real images have a number of advantages: they’re indexable, they’re compatible with lazy load, they can have alt tags, they’re compatible with src-set, you can make use of the `<picture>` tag, and so on.

To make a real image a background image with ACSS, add an image element to the page (often in a section), and then add `.is-bg` to the image.

That’s all there is to it.

Now you can add additional classes to the image, like [overlay classes](https://docs.automaticcss.com/3.0/overlays/overlay-classes), [object-position classes](https://docs.automaticcss.com/3.0/dimension/object-fit-classes), [flip classes](https://docs.automaticcss.com/3.0/layout/flip-classes), [opacity classes](https://docs.automaticcss.com/3.0/display-visibility/opacity-classes), etc.

## Make any box a background [​](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg\#make-any-box-a-background "Direct link to Make any box a background")

`.is-bg` is compatible with almost any element. This means you can take a blank box and make it a background. Then you can style the box however you’d like.

If you add a blank box with `.is-bg` immediately after your image that’s also using `.is-bg`, the box will act as an overlay on that image. You can actually stack layers indefinitely like this.

## How `.is-bg` works [​](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg\#how-is-bg-works "Direct link to how-is-bg-works")

The utility works by positioning the element absolutely, forcing its dimensions to match the exact dimensions of its parent, and setting the z-index to `-2` for infinite layering without affecting content or other features like overlay which occupy the `-1` layer.

It also identifies the direct parent, sets the `position` to `relative` and creates a new stacking context using `isolation`.

All values for `.is-bg` are tokenized, with the real values being added as fallbacks. This means you can interact-with and easily override any of the `.is-bg` tokens:

- `--bg-position` – defaults to absolute
- `--bg-inset` – defaults to 0
- `--bg-width` – defaults to 100%
- `--bg-height` – defaults to 100%
- `--bg-radius` – defaults to 0
- `--bg-z-index` – defaults to -2
- `--bg-object-fit` – defaults to cover (only applies to images)
- `--bg-object-position` – defaults to center (only applies to images)

Yes, this means you can also get creative with how your background elements behave/appear/animate.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Background Color Classes](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes) [Next\\
\\
Global Border System](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system)

- [Making a real image a background image](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#making-a-real-image-a-background-image)
- [Make any box a background](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#make-any-box-a-background)
- [How `.is-bg` works](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg#how-is-bg-works)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.