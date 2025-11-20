[Skip to main content](https://docs.automaticcss.com/3.0/dimension/boxed-layout#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/dimension/boxed-layout)

- [4.x](https://docs.automaticcss.com/dimension/boxed-layout)
- [3.x](https://docs.automaticcss.com/3.0/dimension/boxed-layout)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Backgrounds](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Cards](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Colors](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Columns](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Dimension](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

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
- [Display & Visibility](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Elements](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Flexbox](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Forms](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Functions](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Fundamentals](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Grids](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Icons](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Layout](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Masks](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Mixins](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Overlays](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Spacing](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/dimension/boxed-layout#)


- [Home page](https://docs.automaticcss.com/)
- Dimension
- Boxed Layout

Version: 3.x

On this page

# Boxed Layout

Boxed layouts are an interesting alternative to the edge-to-edge layouts of many websites. While you don’t see them as often anymore, they’re bound to make a comeback in the future and they’re certainly not looked down upon when executed correctly.

You can see an example of a boxed layout in the photo below.

![Boxed Layout Example](https://docs.automaticcss.com/assets/images/boxed-layout-example-8dd537b32a4f6b547a0190618c9307e8.webp)

Boxed Layout Example

There are three ingredients to making a boxed layout:

1. The `html` element of the website extends edge to edge and defines a “canvas” color or texture. In the example above, this is the black area.
2. The `body` element of the website is set to a fixed width and is the true “background” and visual “container” of the website. This is where you see the 1px orange border in the example above.
3. A content width is still defined at the container level to maintain proper content alignment within the overall structure and there’s still a gutter, the same as with any other website.

Automatic.css makes establishing a boxed layout, and styling your boxed layout, very easy.

## Boxed Layout Settings [​](https://docs.automaticcss.com/3.0/dimension/boxed-layout\#boxed-layout-settings "Direct link to Boxed Layout Settings")

Boxed Layout Settings

Navigate to Layout > Boxed Layout and enable the Boxed Layout toggle.

The following settings control your boxed layout. Read carefully because the accepted values aren’t completely obvious unless you’re a pro at CSS.

- **Device Background:** The canvas style behind your boxed layout, which extends edge-to-edge. This is a background shorthand property and accepts any valid background value including colors, gradients, and images.
- **Body Width:** The visual width of the contained boxed layout. Keep in mind that visitors will only see a boxed layout effect on devices _larger_ than this width.
- **Top Margin:** The space between your boxed layout and the top of the screen. This will effectively bump your site’s positioning in the canvas down from the top of the screen by the amount specified. Note: Due to the way web design works, a bottom margin is not possible on boxed layouts without completely changing the website’s structure.
- **Border Style:** You can optionally add a border to your boxed layout. This field accepts multiple values, allowing you to style each side independently. It uses the normal top, right, bottom, left value syntax.
- **Border Width:** Control the thickness of your border. Again, multiple values are possible. It uses the normal top, right, bottom, left value syntax.
- **Border Color:** Control the color of your border. Again, multiple values are possible. It uses the normal top, right, bottom, left value syntax.
- **Border Radius:** Control the radius of your boxed layout.
- **Body Shadow:** This is a box shadow added to the `body` element that creates a drop shadow effect behind your boxed layout. Accepts any valid `box-shadow` value including layered shadows.

When done well, boxed layouts can add visual interest and a sense of simplicity to your website. They also prevent many visual issues and alignment/layout issues that happen on very large screens since your content is effectively contained.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Width Utilities](https://docs.automaticcss.com/3.0/dimension/width-utilities) [Next\\
\\
Scroll Offset](https://docs.automaticcss.com/3.0/dimension/scroll-offsets)

- [Boxed Layout Settings](https://docs.automaticcss.com/3.0/dimension/boxed-layout#boxed-layout-settings)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.