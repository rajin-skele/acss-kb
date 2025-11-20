[Skip to main content](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/spacing/section-padding-classes)

- [4.x](https://docs.automaticcss.com/spacing/section-padding-classes)
- [3.x](https://docs.automaticcss.com/3.0/spacing/section-padding-classes)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Backgrounds](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Cards](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Colors](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Columns](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Dimension](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Elements](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Flexbox](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Forms](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Functions](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Fundamentals](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Grids](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Icons](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Layout](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Masks](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Mixins](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Overlays](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Spacing](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

  - [Padding Classes](https://docs.automaticcss.com/3.0/spacing/padding-classes)
  - [Contextual Spacing](https://docs.automaticcss.com/3.0/spacing/contextual-spacing)
  - [Gap Utilities](https://docs.automaticcss.com/3.0/spacing/gap-utilities)
  - [Header Padding Classes](https://docs.automaticcss.com/3.0/spacing/header-padding-classes)
  - [Margin Classes](https://docs.automaticcss.com/3.0/spacing/margin-classes)
  - [Section Padding Classes](https://docs.automaticcss.com/3.0/spacing/section-padding-classes)
  - [Section Spacing Setup](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup)
  - [Section Spacing Variables](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables)
  - [Smart Spacing](https://docs.automaticcss.com/3.0/spacing/smart-spacing)
  - [Spacing Variables](https://docs.automaticcss.com/3.0/spacing/spacing-variables)
  - [Standard Spacing Setup](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup)
- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#)


- [Home page](https://docs.automaticcss.com/)
- Spacing
- Section Padding Classes

Version: 3.x

On this page

# Section Padding Classes

Section padding tends to be a very misunderstood thing in web design. There are multiple ways to accomplish the same thing, and nobody has really set a standard for how things should be done.

At Automatic.css, we’ve been advocating for a [standard for section structure and spacing practices](https://geary.co/section-structure/) based on the methods that have the most pros and the least cons.

Here’s a video that discusses proper section fundamentals:

[PB101: L04 - How Sections & Containers Work - YouTube](https://www.youtube.com/watch?v=s5zmRePNN0A&embeds_referring_euri=https%3A%2F%2Fautomaticcss.com%2F)

Best practices suggest the following:

- Sections should consist of at least two elements: the `section` itself and and inner `div`.
- A “gutter” for the website (inline spacing between content and device edge) should be established with inline padding on the `section` element.
- The inner `div` should be the website’s [content width](https://docs.automaticcss.com/3.0/dimension/content-width) and auto-centered. This `div` should not have any extra inline padding and typically shouldn’t have any padding at all unless it’s going to have its own background styling.
- If a `section` needs more white space, you should almost always use extra block padding (top and bottom padding) for this. `Min-height` should be avoided here except in rare cases.
- The same rules apply for the site’s `header` and `footer`, though it’s also common for these elements to appear full-width rather than content-width.

Automatic.css is designed with these best practices in mind.

## Default Section Padding [​](https://docs.automaticcss.com/3.0/spacing/section-padding-classes\#default-section-padding "Direct link to Default Section Padding")

Make sure you read about [Section Spacing Setup](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup).

Also note that “M” section spacing is added to top level section elements by default. This can easily be overridden on a per-section basis using Section Padding Classes.

## Section Padding Classes [​](https://docs.automaticcss.com/3.0/spacing/section-padding-classes\#section-padding-classes "Direct link to Section Padding Classes")

It’s common to need to adjust the block padding in sections to create more or less white space. Knowing this, we’ve created utility classes specifically for doing this.

The naming convention for these classes is `.section--{size}`.

All of the typical t-shirt sizes are available (XS to XXL)

Section padding classes are unique in that they don’t apply padding equally to all sides. They’re designed to maintain a consistent inline gutter while only adjusting the section’s block padding.

It should be noted that ACSS is one of the only frameworks to offer a utility like this. Other frameworks require you to use separate padding-top and padding-bottom classes that are not specifically related to sections. Not only does this require you to use extra classes on each section, but it also creates a disconnect, making it impossible for you to tighten or loosen your section spacing globally.

## Section Spacing & Pro Mode [​](https://docs.automaticcss.com/3.0/spacing/section-padding-classes\#section-spacing--pro-mode "Direct link to Section Spacing & Pro Mode")

Since section padding classes are so important and useful and unique to each section, they stay active when [Pro Mode](https://docs.automaticcss.com/3.0/setup/pro-mode) is activated. They’re an example of a utility class that we still recommend using even when Pro Mode is active.

## “Tweener” Sizes [​](https://docs.automaticcss.com/3.0/spacing/section-padding-classes\#tweener-sizes "Direct link to “Tweener” Sizes")

It can be common to want an in-between size on occasion. You don’t necessarily need to create a new custom utility for this. Instead, you can calc an existing utility.

## Can I create custom section spacing classes? [​](https://docs.automaticcss.com/3.0/spacing/section-padding-classes\#can-i-create-custom-section-spacing-classes "Direct link to Can I create custom section spacing classes?")

Yes, you can quickly and easily create custom section spacing classes using the [fluid() function](https://docs.automaticcss.com/3.0/functions/fluid-function). Or you can simply [use a `calc()`](https://docs.automaticcss.com/3.0/functions/calc).

Last updated on **Nov 17, 2025**

[Previous\\
\\
Margin Classes](https://docs.automaticcss.com/3.0/spacing/margin-classes) [Next\\
\\
Section Spacing Setup](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup)

- [Default Section Padding](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#default-section-padding)
- [Section Padding Classes](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#section-padding-classes)
- [Section Spacing & Pro Mode](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#section-spacing--pro-mode)
- [“Tweener” Sizes](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#tweener-sizes)
- [Can I create custom section spacing classes?](https://docs.automaticcss.com/3.0/spacing/section-padding-classes#can-i-create-custom-section-spacing-classes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.