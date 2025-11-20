[Skip to main content](https://docs.automaticcss.com/3.0/typography/fluid-text#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-white.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/typography/fluid-text)

- [4.x](https://docs.automaticcss.com/typography/fluid-text)
- [3.x](https://docs.automaticcss.com/3.0/typography/fluid-text)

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

- [Overlays](https://docs.automaticcss.com/3.0/overlays/overlay-classes)

- [Position & Z-index](https://docs.automaticcss.com/3.0/position-zindex/position-classes)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/setup/how-to-install-acss)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes)

- [Spacing](https://docs.automaticcss.com/3.0/spacing/padding-classes)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/typography/default-typography-styling)

  - [Default Typography Styling](https://docs.automaticcss.com/3.0/typography/default-typography-styling)
  - [Fluid Headings](https://docs.automaticcss.com/3.0/typography/fluid-headings)
  - [Fluid Text](https://docs.automaticcss.com/3.0/typography/fluid-text)
  - [Marker Classes](https://docs.automaticcss.com/3.0/typography/marker-classes)
  - [Text Classes](https://docs.automaticcss.com/3.0/typography/text-classes)
  - [Text & Heading Line Length](https://docs.automaticcss.com/3.0/typography/text-heading-line-length)
  - [Typography Variables](https://docs.automaticcss.com/3.0/typography/typography-variables)
- [Workflow enhancements](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem)


- [Home page](https://docs.automaticcss.com/)
- Typography
- Fluid Text

Version: 3.x

On this page

# Fluid Text

Automatic.css’s typography system controls the font size of text across your site.

**All text sizes are automatically responsive,** and unlike with other frameworks, **text sizes in Automatic.css follow a perfect mathematical scale.**

## **Root Font Size** [​](https://docs.automaticcss.com/3.0/typography/fluid-text\#root-font-size "Direct link to root-font-size")

The first setting in the Typography tab is for Root Font Size. It’s essential to set the root font size as a percentage for maximum accessibility.

![Typography Panel for Root Font Size](<Base64-Image-Removed>)

Typography Panel for Root Font Size

The most common root font sizes are **100%** and **62.5%**.

In Automatic.css, the default is 100% because that’s the typical standard. 62.5% makes it easier to calculate rem values (1rem = 10px), but ACSS has [Auto Rem Conversion](https://docs.automaticcss.com/3.0/workflow-enhancements/prem) to help with that, so setting root font size to 62.5% is not necessary.

## Fluid Text Setup [​](https://docs.automaticcss.com/3.0/typography/fluid-text\#fluid-text-setup "Direct link to Fluid Text Setup")

Next, you’re asked to set your base font size for fluid text.

The “base” font size serves two purposes:

1. It sets the default size of paragraph text on desktop.
2. It sets the starting point for the mathematical typography scale (for other sizes)

\_While these values are stated in pixel units, they’re converted to rem on the back end. Automatic.css uses rem, em, and dynamic units exclusively.\_The “S” and “XS” sizes are scaled \*down\* from the “M” size while all the other sizes are scaled up.

## Fluid Text Scale [​](https://docs.automaticcss.com/3.0/typography/fluid-text\#fluid-text-scale "Direct link to Fluid Text Scale")

The second most crucial thing to customize within Automatic.css is the typography scale. This scale controls the degree of variance between text sizes.

You can choose from popular typography scales or set your own scale manually.

It’s common to want to use a tighter scale on mobile devices than on desktop since mobile devices don’t have enough room to fit more extreme scales, so Automatic.css lets you set the desktop and mobile scales independently.

If you don’t want the scale to change between devices, make the Typography Scale and Mobile Typography Scale equal (double-check that the scale you’ve chosen works well on all devices).

Note: To generate a hierarchy, the scale values must be greater than 1.

## Text Size Overrides [​](https://docs.automaticcss.com/3.0/typography/fluid-text\#text-size-overrides "Direct link to Text Size Overrides")

You can manually override text sizes in Automatic.css. When you override a size, you’re effectively removing it from the mathematical scale. No sizes above or below the size you’ve overridden will be **affected.**

Font Size Override

To override a size, input a value into the min and max field. The min field controls the bottom end of the fluid range. The max field controls the top (desktop) end of the range. These values are plugged into the clamp() and calc() functions to ensure these custom sizes are automatically responsive.

## How do I dial in the proper font sizes? [​](https://docs.automaticcss.com/3.0/typography/fluid-text\#how-do-i-dial-in-the-proper-font-sizes "Direct link to How do I dial in the proper font sizes?")

The primary values controlling font sizes in Automatic are the base values and the scale values.

The Base sizes allow you to adjust ALL SIZES EVENLY.

The Scales allow you to adjust the VARIANCE between sizes (larger scales create a larger variance, and smaller scales create more minor variance).

## Can I create custom font sizes? [​](https://docs.automaticcss.com/3.0/typography/fluid-text\#can-i-create-custom-font-sizes "Direct link to Can I create custom font sizes?")

Yes, you can quickly and easily create additional custom font sizes using the [fluid() function](https://docs.automaticcss.com/3.0/functions/fluid-function).

Last updated on **Nov 17, 2025**

[Previous\\
\\
Fluid Headings](https://docs.automaticcss.com/3.0/typography/fluid-headings) [Next\\
\\
Marker Classes](https://docs.automaticcss.com/3.0/typography/marker-classes)

- [**Root Font Size**](https://docs.automaticcss.com/3.0/typography/fluid-text#root-font-size)
- [Fluid Text Setup](https://docs.automaticcss.com/3.0/typography/fluid-text#fluid-text-setup)
- [Fluid Text Scale](https://docs.automaticcss.com/3.0/typography/fluid-text#fluid-text-scale)
- [Text Size Overrides](https://docs.automaticcss.com/3.0/typography/fluid-text#text-size-overrides)
- [How do I dial in the proper font sizes?](https://docs.automaticcss.com/3.0/typography/fluid-text#how-do-i-dial-in-the-proper-font-sizes)
- [Can I create custom font sizes?](https://docs.automaticcss.com/3.0/typography/fluid-text#can-i-create-custom-font-sizes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.