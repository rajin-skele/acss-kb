[Skip to main content](https://docs.automaticcss.com/3.0/dimension/content-width-safe#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/dimension/content-width-safe)

- [4.x](https://docs.automaticcss.com/dimension/content-width-safe)
- [3.x](https://docs.automaticcss.com/3.0/dimension/content-width-safe)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Backgrounds](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Cards](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Colors](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Columns](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Dimension](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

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
- [Display & Visibility](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Elements](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Flexbox](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Forms](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Functions](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Fundamentals](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Grids](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Icons](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Layout](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Masks](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Mixins](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Overlays](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Spacing](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/dimension/content-width-safe#)


- [Home page](https://docs.automaticcss.com/)
- Dimension
- Content Width (Safe)

Version: 3.x

On this page

# Content Width (Safe)

You probably already know about the [Content Width](https://docs.automaticcss.com/3.0/dimension/content-width) utilities in ACSS, but do you know about Content Width Safe? This utility references your website’s content width while simultaneously creating a gutter on smaller screens. It’s extremely handy!

## What’s a gutter? [​](https://docs.automaticcss.com/3.0/dimension/content-width-safe\#whats-a-gutter "Direct link to What’s a gutter?")

A gutter is the inline padding that protects your content from touching the edge of the screen on smaller devices.

![Visualization of website gutter](https://docs.automaticcss.com/assets/images/visualization-website-gutter-5e860ee5fb4e2fb3f88f26903a0e6766.webp)

On advanced websites (and ACSS websites), the gutter is responsive. The larger the screen, the larger the gutter is (up to desktop, where the gutter no longer matters because the screen is much wider than the website’s content width).

Even though it’s responsive, it should be a referenceable value. Every section of your site should reference the gutter value to ensure that your gutter is equal throughout the site. A gutter that changes from section to section or element to element is a clear sign of amateur web design.

ACSS references the website’s gutter with `var(--section-space-x)`. This is because gutters are typically defined within the `section` element throughout a website, and the gutter is represented across the X-axis.

## What if there’s no gutter and I need a gutter? [​](https://docs.automaticcss.com/3.0/dimension/content-width-safe\#what-if-theres-no-gutter-and-i-need-a-gutter "Direct link to What if there’s no gutter and I need a gutter?")

There are two primary situations that you might find yourself in when it comes to needing a gutter and not having one:

1. You’re working in a `section` where the inline padding is set to “0.”
2. You’re not working in a `section` at all, thus there’s no gutter.

In the first case, since you’re working in a section, a container will define your website’s content width for you. The problem is, the content will touch the edges of the screen on smaller devices. This is probably not desirable.

In the second case, you’re without a section, so you’re without a content-width container by default, and without a gutter as well. The standard Content Width utilities won’t help you here. While you can set something to content width, it’s still not going to have a gutter.

What you need is a utility that references your website’s content width while simultaneously, somehow, creating a gutter.

That’s exactly what `.content-width--safe` and `var(--content-width-safe)` do.

1. Set’s the element’s `max-width` to content width.
2. Uses an intelligent `max()` function to establish a virtual gutter that’s equal to your website’s typical gutter.
3. Automatically centers your content (just like a typical section container does).

The variable `var(--content-width-safe)` does the first two of those, but you’ll need to do the third thing on your own. Here’s how it would look with CSS:

```css
.my-element {
    width: 100%;
    max-width: var(--content-width-safe);
    margin-inline: auto;
}
```

Notice once again that we’re using the variable with the `max-width` property. We want to avoid setting explicit widths for maximum responsiveness.

## When should I use content-width vs content-width–safe? [​](https://docs.automaticcss.com/3.0/dimension/content-width-safe\#when-should-i-use-content-width-vs-content-widthsafe "Direct link to When should I use content-width vs content-width–safe?")

Good question!

It’s certainly not either-or. It’s not preference. These are tools designed for specific situations, so it’s important to know the situation you’re in.

If you need to make an element equal to your website’s content width, and you’re working within a parent element that has a physical gutter, just use the Content Width utilities.

If you need to make an element equal to your website’s content width, and you’re working within a parent element without a physical gutter, use the Content Width Safe utilities.

## Caution: Double Gutter [​](https://docs.automaticcss.com/3.0/dimension/content-width-safe\#caution-double-gutter "Direct link to Caution: Double Gutter")

Make sure you don’t use the Content Width Safe utilities in a parent element that already establishes a gutter. This will result in a double gutter.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Content Width](https://docs.automaticcss.com/3.0/dimension/content-width) [Next\\
\\
Header Height](https://docs.automaticcss.com/3.0/dimension/header-height)

- [What’s a gutter?](https://docs.automaticcss.com/3.0/dimension/content-width-safe#whats-a-gutter)
- [What if there’s no gutter and I need a gutter?](https://docs.automaticcss.com/3.0/dimension/content-width-safe#what-if-theres-no-gutter-and-i-need-a-gutter)
- [When should I use content-width vs content-width–safe?](https://docs.automaticcss.com/3.0/dimension/content-width-safe#when-should-i-use-content-width-vs-content-widthsafe)
- [Caution: Double Gutter](https://docs.automaticcss.com/3.0/dimension/content-width-safe#caution-double-gutter)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.