[Skip to main content](https://docs.automaticcss.com/3.0/dimension/content-width#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/dimension/content-width)

- [4.x](https://docs.automaticcss.com/dimension/content-width)
- [3.x](https://docs.automaticcss.com/3.0/dimension/content-width)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Backgrounds](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Cards](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Colors](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Columns](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Dimension](https://docs.automaticcss.com/3.0/dimension/content-width#)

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
- [Display & Visibility](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Elements](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Flexbox](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Forms](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Functions](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Fundamentals](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Grids](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Icons](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Layout](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Masks](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Mixins](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Overlays](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Spacing](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/dimension/content-width#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/dimension/content-width#)


- [Home page](https://docs.automaticcss.com/)
- Dimension
- Content Width

Version: 3.x

On this page

# Content Width

The content width of a website is defined as the width from the left edge of the content to the right edge of the content on a screen that’s large enough not to compress the content.

![website content width example](https://docs.automaticcss.com/assets/images/website-content-width-example-187ad56e330d7941b7e9d36cda6edc9f.webp)

The content width of your website is an important value. You’ll commonly want to set elements to the website’s content width, or to a value that’s somehow relative to the website’s content width.

You can easily do this in Automatic.css with two utilities: `.content-width` and `var(--content-width)`.

## Setting Your Website’s Content Width [​](https://docs.automaticcss.com/3.0/dimension/content-width\#setting-your-websites-content-width "Direct link to Setting Your Website’s Content Width")

Your website’s content width is set in the ACSS Viewport tab.

The second value is the most important value. It’s the width of your content on desktop devices. This is the value that is referenced by the utilities.

Once you’ve set your website’s content width, you need to inform your page builder of this value. The best way of doing this is with var(–content-width). You don’t want to tell the page builder the same static value because this creates a potential disconnect should your content width ever change.

If you set your content width in ACSS and then reference that value everywhere else with variables, you’re free to make changes to this value without anything breaking.

## The Content Width Utility Class [​](https://docs.automaticcss.com/3.0/dimension/content-width\#the-content-width-utility-class "Direct link to The Content Width Utility Class")

Any time you need to set an element’s width to your website’s content width, you can use the `.content-width` variable. This variable actually sets the element’s max-width instead of its literal width to ensure it’s still responsive.

## The Content Width Variable [​](https://docs.automaticcss.com/3.0/dimension/content-width\#the-content-width-variable "Direct link to The Content Width Variable")

I already mentioned that you can use var(–content-width) in your page builder’s global theme styles, but you can do a lot more with this variable.

Any time you need a custom element (an element with a BEM class) to be content width, it’s best to use the variable instead of the utility class. Set the element’s `width` to 100% and then use the variable with the `max-width` property.

```css
.custom-element {
    width: 100%;
    max-width: var(--content-width);
}
```

Another everyday use is within calculations.

Let’s say I want an elemeent to be 75% of the content width. I can easily do this:

```css
.my-element {
    width: 100%;
    max-width: calc(var(--content-width) * .75)
}
```

You might say, “why not just make the element 75% of the container?”

While that would work on desktop, it wouldn’t have the same effect on mobile. On mobile, it’ll always remain 75% wide, which is often undesirable. Using the content-width variable gets you 75% on desktop and 100% on mobile because the max-width variable is referencing a fixed value rather than a percentage.

In essence, the variable is automatically responsive while the percentage value causes complications on mobile devices.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Object Fit Classes](https://docs.automaticcss.com/3.0/dimension/object-fit-classes) [Next\\
\\
Content Width (Safe)](https://docs.automaticcss.com/3.0/dimension/content-width-safe)

- [Setting Your Website’s Content Width](https://docs.automaticcss.com/3.0/dimension/content-width#setting-your-websites-content-width)
- [The Content Width Utility Class](https://docs.automaticcss.com/3.0/dimension/content-width#the-content-width-utility-class)
- [The Content Width Variable](https://docs.automaticcss.com/3.0/dimension/content-width#the-content-width-variable)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.