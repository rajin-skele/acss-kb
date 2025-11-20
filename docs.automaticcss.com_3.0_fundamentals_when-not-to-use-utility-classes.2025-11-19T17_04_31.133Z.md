[Skip to main content](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes)

- [4.x](https://docs.automaticcss.com/fundamentals/when-not-to-use-utility-classes)
- [3.x](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Backgrounds](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Cards](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Colors](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Columns](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Dimension](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Elements](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Flexbox](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Forms](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Functions](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Fundamentals](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

  - [How to Use a Utility Class](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class)
  - [“T-Shirt Sizes” for Enhanced Simplicity & Consistency](https://docs.automaticcss.com/3.0/fundamentals/t-shirt-sizes-for-enhanced-simplicity)
  - [When Not to Use Utility Classes](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes)
  - [Deprecated Features](https://docs.automaticcss.com/3.0/fundamentals/deprecated-features)
  - [IDs vs. Classes vs. Utility Classes](https://docs.automaticcss.com/3.0/fundamentals/ids-vs-classes-vs-utility-classes)
  - [Pro Mode & Classless Workflow](https://docs.automaticcss.com/3.0/fundamentals/pro-mode-and-classless-workflow)
  - [Utility Classes: What & Why](https://docs.automaticcss.com/3.0/fundamentals/utility-classes-what-why)
  - [Variables: The Real Power of ACSS](https://docs.automaticcss.com/3.0/fundamentals/variables)
- [Grids](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Icons](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Layout](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Masks](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Mixins](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Overlays](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Spacing](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#)


- [Home page](https://docs.automaticcss.com/)
- Fundamentals
- When Not to Use Utility Classes

Version: 3.x

On this page

# When Not to Use Utility Classes

It’s important to understand that Automatic.css is \*\*\* **NOT\*\*\*** a “utility-first framework.”

When a framework is “utility-first” it means that you’re supposed to use utility classes for pretty much everything. You’re not creating custom classes and you’re not writing any CSS. That’s the goal anyway.

Automatic.css rejects a utility-first philosophy because a utility-first approach is not scalable or future proof in a page builder scenario.

If you are custom coding a website, scalability and future proofing are less of an issue because you have more flexibility in how code can be duplicated, repeated, and component-ized.

When using page builders, however, utility-first is a disaster.

## An Example of a Big Problem With Utility Classes… [​](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes\#an-example-of-a-big-problem-with-utility-classes "Direct link to An Example of a Big Problem With Utility Classes…")

Let’s say you create product card with an image, heading, description, price, and a few other elements. It could take two dozen or more utility classes to create a single card if you’re purely using utility classes.

Now, you duplicate that card 8 more times to create a product grid. And you use that same grid on 5 other pages of your site. What do you do when the card design needs to change?

When you use utility classes exclusively, you lose global control over re-usable components. There’s no “source of truth” for the component’s styling.

## A General Rule of Thumb… [​](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes\#a-general-rule-of-thumb "Direct link to A General Rule of Thumb…")

**If you’re creating something on a page that is going to be used again, either on that page or on other pages, then you shouldn’t use utility classes.**

Instead, you should create custom classes and you should create them using an organized naming convention. We recommend the BEM method:

[BEM 101: How to Make Web Design Organized & Scalable - YouTube](https://www.youtube.com/watch?v=tha_ynmZRaA&embeds_referring_euri=https%3A%2F%2Fautomaticcss.com%2F)

Here’s a critical detail: With most utility frameworks, you’d need to abandon the framework at this point and just use completely custom styling.

With Automatic.css, though, you don’t have to abandon the framework. Nor should you!

This is exactly where [ACSS variables](https://community.automaticcss.com/c/variables/) come into play. By creating custom classes that leverage ACSS variables, you can create global components that are responsive and perfectly match the rest of your site’s styling.

With ACSS, you get the best of both worlds: the consistency of a framework and the global control of custom classes!

Last updated on **Nov 17, 2025**

[Previous\\
\\
“T-Shirt Sizes” for Enhanced Simplicity & Consistency](https://docs.automaticcss.com/3.0/fundamentals/t-shirt-sizes-for-enhanced-simplicity) [Next\\
\\
Deprecated Features](https://docs.automaticcss.com/3.0/fundamentals/deprecated-features)

- [An Example of a Big Problem With Utility Classes…](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#an-example-of-a-big-problem-with-utility-classes)
- [A General Rule of Thumb…](https://docs.automaticcss.com/3.0/fundamentals/when-not-to-use-utility-classes#a-general-rule-of-thumb)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.