[Skip to main content](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[4.x](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity)

- [4.x](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity)
- [3.x](https://docs.automaticcss.com/3.0/fundamentals/t-shirt-sizes-for-enhanced-simplicity)

Search````

- [Welcome](https://docs.automaticcss.com/)
- [Getting Started](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Accessibility](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Backgrounds](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Borders & Dividers](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Builder Configuration](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Buttons & Links](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Cards](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Colors](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Columns](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Dimension](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Display & Visibility](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Elements](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Flexbox](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Forms](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Functions](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Fundamentals](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

  - [How to Use a Utility Class](https://docs.automaticcss.com/fundamentals/how-to-use-a-utility-class)
  - [“T-Shirt Sizes” for Enhanced Simplicity & Consistency](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity)
  - [When Not to Use Utility Classes](https://docs.automaticcss.com/fundamentals/when-not-to-use-utility-classes)
  - [Deprecated Features](https://docs.automaticcss.com/fundamentals/deprecated-features)
  - [IDs vs. Classes vs. Utility Classes](https://docs.automaticcss.com/fundamentals/ids-vs-classes-vs-utility-classes)
  - [Pro Mode & Classless Workflow](https://docs.automaticcss.com/fundamentals/pro-mode-and-classless-workflow)
  - [Utility Classes: What & Why](https://docs.automaticcss.com/fundamentals/utility-classes-what-why)
  - [Variables: The Real Power of ACSS](https://docs.automaticcss.com/fundamentals/variables)
- [Grids](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Icons](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Layout](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Masks](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Mixins](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Overlays](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Position & Z-index](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Recipes](https://docs.automaticcss.com/recipes)

- [Shadow & Filters](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Spacing](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Textures & Overlays](https://docs.automaticcss.com/textures-overlays)
- [Typography](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)

- [Workflow enhancements](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity#)


- [Home page](https://docs.automaticcss.com/)
- Fundamentals
- “T-Shirt Sizes” for Enhanced Simplicity & Consistency

Version: 4.x

# “T-Shirt Sizes” for Enhanced Simplicity & Consistency

One of the “cons” of most CSS frameworks is that learning hundreds of utilities is time-consuming or impractical. Another “con” is having too many options for each utility. This is very true of frameworks that use abbreviated names, very granular utilities, and/or seemingly random values.

Automatic.css does not have this problem. While there are tons of utilities in the framework, users only have to learn one primary convention/syntax for sizing. Once you know the sizing syntax, you automatically know what your options are across all sizing utilities without having to refer to documentation or cheat sheets.

The syntax for sizing is what we call “t-shirt sizes.” Almost all non-contextual utilities that reference size values use the t-shirt sizing syntax with the options being: xs, s, m, l, xl, xxl. Here are some examples:

- `.margin--`
- `.gap--`
- `.pad--`
- `.width--`
- `.pad-section--`
- `.pad-header--`
- `.col-width--`
- `var(--space-)`
- `var(--width-)`

This doesn’t just make the framework easier to learn, it makes it easier to use and encourages greater consistency.

**Having _more_ options is positively correlated with more inconsistency across a site.** In other words, the more options you have to choose from, the more inconsistent your website will be. Or, users have to waste additional time referencing which values they used previously to do the next task correctly.

When you have fewer options, it’s easier and faster to use the same ones in the same situations. The use of contextual utilities like [contextual spacing](https://docs.automaticcss.com/spacing/contextual-spacing) and [contextual colors](https://docs.automaticcss.com/colors/semantic-colors) makes this even easier and faster.

So, almost any time you’re using a utility that references a size, you’ll have the same t-shirt size options available to you. There’s nothing else to memorize or reference!

Last updated on **Nov 17, 2025**

[Previous\\
\\
How to Use a Utility Class](https://docs.automaticcss.com/fundamentals/how-to-use-a-utility-class) [Next\\
\\
When Not to Use Utility Classes](https://docs.automaticcss.com/fundamentals/when-not-to-use-utility-classes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.