[Skip to main content](https://docs.automaticcss.com/fundamentals/variables#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[4.x](https://docs.automaticcss.com/fundamentals/variables)

- [4.x](https://docs.automaticcss.com/fundamentals/variables)
- [3.x](https://docs.automaticcss.com/3.0/fundamentals/variables)

Search````

- [Welcome](https://docs.automaticcss.com/)
- [Getting Started](https://docs.automaticcss.com/fundamentals/variables#)

- [Accessibility](https://docs.automaticcss.com/fundamentals/variables#)

- [Backgrounds](https://docs.automaticcss.com/fundamentals/variables#)

- [Borders & Dividers](https://docs.automaticcss.com/fundamentals/variables#)

- [Builder Configuration](https://docs.automaticcss.com/fundamentals/variables#)

- [Buttons & Links](https://docs.automaticcss.com/fundamentals/variables#)

- [Cards](https://docs.automaticcss.com/fundamentals/variables#)

- [Colors](https://docs.automaticcss.com/fundamentals/variables#)

- [Columns](https://docs.automaticcss.com/fundamentals/variables#)

- [Dimension](https://docs.automaticcss.com/fundamentals/variables#)

- [Display & Visibility](https://docs.automaticcss.com/fundamentals/variables#)

- [Elements](https://docs.automaticcss.com/fundamentals/variables#)

- [Flexbox](https://docs.automaticcss.com/fundamentals/variables#)

- [Forms](https://docs.automaticcss.com/fundamentals/variables#)

- [Functions](https://docs.automaticcss.com/fundamentals/variables#)

- [Fundamentals](https://docs.automaticcss.com/fundamentals/variables#)

  - [How to Use a Utility Class](https://docs.automaticcss.com/fundamentals/how-to-use-a-utility-class)
  - [“T-Shirt Sizes” for Enhanced Simplicity & Consistency](https://docs.automaticcss.com/fundamentals/t-shirt-sizes-for-enhanced-simplicity)
  - [When Not to Use Utility Classes](https://docs.automaticcss.com/fundamentals/when-not-to-use-utility-classes)
  - [Deprecated Features](https://docs.automaticcss.com/fundamentals/deprecated-features)
  - [IDs vs. Classes vs. Utility Classes](https://docs.automaticcss.com/fundamentals/ids-vs-classes-vs-utility-classes)
  - [Pro Mode & Classless Workflow](https://docs.automaticcss.com/fundamentals/pro-mode-and-classless-workflow)
  - [Utility Classes: What & Why](https://docs.automaticcss.com/fundamentals/utility-classes-what-why)
  - [Variables: The Real Power of ACSS](https://docs.automaticcss.com/fundamentals/variables)
- [Grids](https://docs.automaticcss.com/fundamentals/variables#)

- [Icons](https://docs.automaticcss.com/fundamentals/variables#)

- [Layout](https://docs.automaticcss.com/fundamentals/variables#)

- [Masks](https://docs.automaticcss.com/fundamentals/variables#)

- [Mixins](https://docs.automaticcss.com/fundamentals/variables#)

- [Overlays](https://docs.automaticcss.com/fundamentals/variables#)

- [Position & Z-index](https://docs.automaticcss.com/fundamentals/variables#)

- [Recipes](https://docs.automaticcss.com/recipes)

- [Shadow & Filters](https://docs.automaticcss.com/fundamentals/variables#)

- [Spacing](https://docs.automaticcss.com/fundamentals/variables#)

- [Textures & Overlays](https://docs.automaticcss.com/textures-overlays)
- [Typography](https://docs.automaticcss.com/fundamentals/variables#)

- [Workflow enhancements](https://docs.automaticcss.com/fundamentals/variables#)


- [Home page](https://docs.automaticcss.com/)
- Fundamentals
- Variables: The Real Power of ACSS

Version: 4.x

On this page

# Variables: The Real Power of ACSS

Variables, or “custom properties” in CSS, are the modern standard for assigning values. Variables make web development more efficient, consistent, and maintainable.

ACSS was one of the first utility frameworks to encourage using variables while giving users an entire library of variables that perfectly map to utility classes. And really, ACSS variables are the most potent aspect of Automatic.css.

## How variables work [​](https://docs.automaticcss.com/fundamentals/variables\#how-variables-work "Direct link to How variables work")

A variable in CSS is just a token, or placeholder, for a value.

Here’s a typical scenario where you need to set the background color of a card:

```css
.my-card {
    background-color: #08001F;
}
```

That color isn’t random. It is a dark color commonly used across many parts of our example website, which means it’s referenced over and over again.

Using the hex code is undesirable because:

1. Hex codes are hard to remember. You’ll probably need to look it up whenever you use it.
2. If the color changes in the future, you’ll have to change the hex code everywhere it was used manually.
3. Hex codes can’t be changed dynamically based on certain conditions.
4. Hex codes can’t be manipulated. For example, you can’t set alpha transparency, adjust its hue, adjust its saturation, or adjust its lightness.

It’s better to use a variable here because a variable solves all these common challenges.

```css
.my-card {
    background-color: var(--base-dark);
}
```

`--base-dark` is the variable, but it must be wrapped in a `var()` function to use it.

At first, this takes a little getting used to, but the learning curve is relatively flat. After a few times, it’ll become second nature.

## How do variables get their values? [​](https://docs.automaticcss.com/fundamentals/variables\#how-do-variables-get-their-values "Direct link to How do variables get their values?")

Values are assigned to variables in one of two places:

- At the site’s `:root` level (global variables)
- At the element/class level (local variables)

In Automatic.css, all variables are defined for you at the `:root` level making them available site-wide by default. They map to all of your chosen values in the ACSS dashboard. There are variables for colors, font sizes, border radius, spacing, and more.

[Open the cheat sheet](https://automaticcss.com/cheat-sheet/) and filter the utility type to “variable” to see all available variables.

## How & when to use a variable in ACSS [​](https://docs.automaticcss.com/fundamentals/variables\#how--when-to-use-a-variable-in-acss "Direct link to How & when to use a variable in ACSS")

Variables should be used when you create a custom class for an element. This is common in situations where you want to maintain global control over an element’s styling. Thus you don’t want to use utility classes.

Here’s a great video that will help you understand when to use utility classes vs custom classes:

[Utility Classes vs Custom Classes in ACSS (Best Practices) - YouTube](https://www.youtube.com/watch?v=bNzWVAPlMgU&embeds_referring_euri=https%3A%2F%2Fautomaticcss.com%2F)

When using a custom class, it means you will assign values for different CSS properties manually. For example, we need to define padding for our example card above.

```css
.my-card {
    background-color: var(--base-dark);
    padding: var(--space-l);
}
```

We could very easily choose a random value for our spacing (e.g. 3em), but then we’d lose many benefits of the ACSS variable, namely consistency and automatic responsiveness.

## Overriding variables with local values [​](https://docs.automaticcss.com/fundamentals/variables\#overriding-variables-with-local-values "Direct link to Overriding variables with local values")

A key benefit of using global variables is that you can change the variable’s value at any time and it’ll apply everywhere that variable has been used. There’s another benefit, though – the ability to override a variable’s value in specific places.

Let’s say that “my-card” is being used in a specific place where we want to change its text color and background color.

Here’s the code we have our card so far:

```css
.my-card {
    background-color: var(--base-dark);
    color: var(--white);
    padding: var(--space-l);
}
```

All we need to do is give our tokens new values. We just have to do this within a specific context, like when there’s a specific data attribute present:

```css
[data-theme-style="secondary"] .my-card {
    --base-dark: var(--secondary);
    --white: var(--secondary-ultra-dark);
}
```

This would change the value of `--base-dark` to whatever the value of our `--secondary` color is. And it would change the text color from `--white` to whatever the value of `--secondary-ultra-dark` is.

You could also do this with a modifier class:

```css
.my-card--secondary {
    --base-dark: var(--secondary);
    --white: var(--secondary-ultra-dark);
}
```

You could also do it to a single card by applying this technique at the ID level:

```css
#my-card-3125 {
    --base-dark: var(--secondary);
    --white: var(--secondary-ultra-dark);
}
```

The point is that variables have additional superpowers where static values do not.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Utility Classes: What & Why](https://docs.automaticcss.com/fundamentals/utility-classes-what-why) [Next\\
\\
Auto Alternating Grids](https://docs.automaticcss.com/grids/auto-alternating-grids)

- [How variables work](https://docs.automaticcss.com/fundamentals/variables#how-variables-work)
- [How do variables get their values?](https://docs.automaticcss.com/fundamentals/variables#how-do-variables-get-their-values)
- [How & when to use a variable in ACSS](https://docs.automaticcss.com/fundamentals/variables#how--when-to-use-a-variable-in-acss)
- [Overriding variables with local values](https://docs.automaticcss.com/fundamentals/variables#overriding-variables-with-local-values)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.