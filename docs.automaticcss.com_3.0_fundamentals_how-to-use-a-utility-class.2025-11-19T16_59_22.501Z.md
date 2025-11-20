[Skip to main content](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class)

- [4.x](https://docs.automaticcss.com/fundamentals/how-to-use-a-utility-class)
- [3.x](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Backgrounds](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Cards](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Colors](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Columns](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Dimension](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Elements](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Flexbox](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Forms](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Functions](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Fundamentals](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

  - [How to Use a Utility Class](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class)
  - [“T-Shirt Sizes” for Enhanced Simplicity & Consistency](https://docs.automaticcss.com/3.0/fundamentals/t-shirt-sizes-for-enhanced-simplicity)
  - [When Not to Use Utility Classes](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes)
  - [Deprecated Features](https://docs.automaticcss.com/3.0/fundamentals/deprecated-features)
  - [IDs vs. Classes vs. Utility Classes](https://docs.automaticcss.com/3.0/fundamentals/ids-vs-classes-vs-utility-classes)
  - [Pro Mode & Classless Workflow](https://docs.automaticcss.com/3.0/fundamentals/pro-mode-and-classless-workflow)
  - [Utility Classes: What & Why](https://docs.automaticcss.com/3.0/fundamentals/utility-classes-what-why)
  - [Variables: The Real Power of ACSS](https://docs.automaticcss.com/3.0/fundamentals/variables)
- [Grids](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Icons](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Layout](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Masks](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Mixins](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Overlays](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Spacing](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#)


- [Home page](https://docs.automaticcss.com/)
- Fundamentals
- How to Use a Utility Class

Version: 3.x

On this page

# How to Use a Utility Class

Using a utility class is relatively simple and straightforward, but there are two pre-requisites:

1. You have to know [what utility classes are available to you](https://community.automaticcss.com/c/classes/) based on what you’re trying to accomplish.
2. You have to apply the proper utility classes to the proper elements or you’ll get unintended results.

Applying Utility Classes Directly to Elements

In many cases, you’ll be applying a utility class directly to an element. For example, to add padding to a div, you simply add a padding class directly to the div.

**.pad–m** would give you medium padding inside the div.

If you want to _change_ the padding on the div, you’d remove the **.pad–m** class and use a different padding class. **.pad–l** would give you larger padding and **.pad–s** would give you smaller padding.

## Applying Utility Classes to a Parent Container [​](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class\#applying-utility-classes-to-a-parent-container "Direct link to Applying Utility Classes to a Parent Container")

Sometimes, you can – or need to – add the utility classes to a parent container.

For example, the **.grid–** classes get applied to a div or a section in order to position the child elements in the grid.

Another example would be **.text–** classes such as **.text–white**. When applied to a parent container, all text in that container will become white. You don’t have to put the **.text–white** class on every single item of text inside the container individually.

## Using Utility Classes as Overrides [​](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class\#using-utility-classes-as-overrides "Direct link to Using Utility Classes as Overrides")

You can use utility classes to override other styles. For example, if you want an H2 to be smaller, you can apply text size classes such as **.text–l** or **.text–m** to change its size.

**_.text–l_** \_makes an H2 smaller because the H2 size in the hierarchy corresponds with the “XL” size. H1 is the “XXL” size. “L” is obviously smaller than both of those.\_While there’s a little bit of a learning curve, it only takes a few days of practice before you’re blazing through site creation using utility classes.

## Stacking Utility Classes [​](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class\#stacking-utility-classes "Direct link to Stacking Utility Classes")

You often need to use more than one utility class to accomplish your design goals as utility classes are very specific by design.

Because of the way classes work in CSS, you can easily stack multiple classes onto the same element.

To create a card, for example, you would start with a div and then you’d add multiple utility classes to that same div to create the desired style.

If you wanted to have a card with medium padding, medium border radius, a base background color and white text, you’d add all the following to the div:

`.pad--m``.rounded--m``.bg--base``.text--white`

It doesn’t matter what order you add the classes in as they’re interchangeable.

## Situations to Avoid [​](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class\#situations-to-avoid "Direct link to Situations to Avoid")

One thing you want to avoid doing is stacking classes that try to accomplish the same thing.

For example, if you add `.pad--m` to get medium padding but then decide you want large padding, you shouldn’t stack the `.pad--l` class on the same element. Instead, you should add `.pad--l` and then remove .`pad--m`.

While having both classes typically won’t break anything because one will just override the other, it’s extremely inefficient and technically incorrect.

Last updated on **Nov 17, 2025**

[Previous\\
\\
rem() Function](https://docs.automaticcss.com/3.0/functions/rem-function) [Next\\
\\
“T-Shirt Sizes” for Enhanced Simplicity & Consistency](https://docs.automaticcss.com/3.0/fundamentals/t-shirt-sizes-for-enhanced-simplicity)

- [Applying Utility Classes to a Parent Container](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#applying-utility-classes-to-a-parent-container)
- [Using Utility Classes as Overrides](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#using-utility-classes-as-overrides)
- [Stacking Utility Classes](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#stacking-utility-classes)
- [Situations to Avoid](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class#situations-to-avoid)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.