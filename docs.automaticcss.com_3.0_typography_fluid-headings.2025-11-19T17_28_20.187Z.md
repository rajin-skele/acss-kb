[Skip to main content](https://docs.automaticcss.com/3.0/typography/fluid-headings#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/typography/fluid-headings)

- [4.x](https://docs.automaticcss.com/typography/fluid-headings)
- [3.x](https://docs.automaticcss.com/3.0/typography/fluid-headings)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Backgrounds](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Cards](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Colors](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Columns](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Dimension](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Elements](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Flexbox](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Forms](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Functions](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Fundamentals](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Grids](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Icons](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Layout](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Masks](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Mixins](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Overlays](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Spacing](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/typography/fluid-headings#)

  - [Default Typography Styling](https://docs.automaticcss.com/3.0/typography/default-typography-styling)
  - [Fluid Headings](https://docs.automaticcss.com/3.0/typography/fluid-headings)
  - [Fluid Text](https://docs.automaticcss.com/3.0/typography/fluid-text)
  - [Marker Classes](https://docs.automaticcss.com/3.0/typography/marker-classes)
  - [Text Classes](https://docs.automaticcss.com/3.0/typography/text-classes)
  - [Text & Heading Line Length](https://docs.automaticcss.com/3.0/typography/text-heading-line-length)
  - [Typography Variables](https://docs.automaticcss.com/3.0/typography/typography-variables)
- [Workflow enhancements](https://docs.automaticcss.com/3.0/typography/fluid-headings#)


- [Home page](https://docs.automaticcss.com/)
- Typography
- Fluid Headings

Version: 3.x

On this page

# Fluid Headings

Automatic.css’s typography system controls the font size of headings across your site.

**All heading sizes are automatically responsive,** and unlike with other frameworks, **heading sizes in Automatic.css follow a perfect mathematical scale.**

## Fluid Heading Setup [​](https://docs.automaticcss.com/3.0/typography/fluid-headings\#fluid-heading-setup "Direct link to Fluid Heading Setup")

To access settings for your headings, navigate to Typography > Headings in the dashboard.

![ACSS Base Heading Settings](<Base64-Image-Removed>)

ACSS Base Heading Settings

To start, set a base font size for your headings.

The “base” font size serves two purposes:

1. It sets the default size of H4 headings on desktop.
2. It sets the starting point for the mathematical typography scale (for other sizes)

Typically, your base heading size should be slightly larger than your base text size. For example, if base text size is set to 18px, you can set your base heading size to 20px.

## Heading Type Scale [​](https://docs.automaticcss.com/3.0/typography/fluid-headings\#heading-type-scale "Direct link to Heading Type Scale")

The second most crucial thing to customize within Automatic.css is the headings scale. The scale controls the degree of variance between heading sizes.

You can choose from popular typography scales (use the up/down arrows on your keyboard in the scale inputs) or set your scale manually.

It’s common to want to use a tighter scale on mobile devices than on desktop since mobile devices don’t have enough room to fit more extreme scales.

If you don’t want the scale to change between devices, make the Typography Scale and Mobile Typography Scale equal (double-check that the scale you’ve chosen works well on all devices).

**Note:** To generate a hierarchy, the scale values must be greater than 1.

## Fluid Heading Overrides [​](https://docs.automaticcss.com/3.0/typography/fluid-headings\#fluid-heading-overrides "Direct link to Fluid Heading Overrides")

You can manually override heading sizes in Automatic.css. When you override a size, you’re effectively removing it from the mathematical scale. **No sizes above or below the size you’ve overridden will be affected.**

To override a heading size, click the heading level you’d like to target from within the tabs in the Typography > Headings area.

ACSS Heading Size Override

You’ll find the inputs to override that heading size toward the bottom of the list of inputs.

To override a size, input a value into the mobile or desktop field. You can override the max without overriding the min and vice versa. If an override value is not specified, ACSS will just use the default value.

## H5 & H6 Minimums [​](https://docs.automaticcss.com/3.0/typography/fluid-headings\#h5--h6-minimums "Direct link to H5 & H6 Minimums")

Because you have complete control over the type scale, creating a hierarchy where “S” and “XS” text sizes are too small and inaccessible for most users is possible.

As a protection, you can use the “min” fields in the text overrides for these sizes to set fixed minimums that “S” and “XS” will never go below. We do this for you by default out of the box, but you can adjust it if you’d like.

Heading Minimum Size

## How do I dial in the proper font sizes? [​](https://docs.automaticcss.com/3.0/typography/fluid-headings\#how-do-i-dial-in-the-proper-font-sizes "Direct link to How do I dial in the proper font sizes?")

The primary values controlling font sizes in Automatic are the base and scale values.

The Base sizes allow you to adjust ALL SIZES EVENLY.

The Scales allow you to adjust the VARIANCE between sizes (larger scales create a larger variance, and smaller scales create more minor variance).

The final lever is to manually override any individual size.

## Can I create custom heading sizes? [​](https://docs.automaticcss.com/3.0/typography/fluid-headings\#can-i-create-custom-heading-sizes "Direct link to Can I create custom heading sizes?")

Yes, you can quickly and easily create custom heading sizes using the [fluid() function](https://docs.automaticcss.com/3.0/functions/fluid-function).

Last updated on **Nov 17, 2025**

[Previous\\
\\
Default Typography Styling](https://docs.automaticcss.com/3.0/typography/default-typography-styling) [Next\\
\\
Fluid Text](https://docs.automaticcss.com/3.0/typography/fluid-text)

- [Fluid Heading Setup](https://docs.automaticcss.com/3.0/typography/fluid-headings#fluid-heading-setup)
- [Heading Type Scale](https://docs.automaticcss.com/3.0/typography/fluid-headings#heading-type-scale)
- [Fluid Heading Overrides](https://docs.automaticcss.com/3.0/typography/fluid-headings#fluid-heading-overrides)
- [H5 & H6 Minimums](https://docs.automaticcss.com/3.0/typography/fluid-headings#h5--h6-minimums)
- [How do I dial in the proper font sizes?](https://docs.automaticcss.com/3.0/typography/fluid-headings#how-do-i-dial-in-the-proper-font-sizes)
- [Can I create custom heading sizes?](https://docs.automaticcss.com/3.0/typography/fluid-headings#can-i-create-custom-heading-sizes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.