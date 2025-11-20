[Skip to main content](https://docs.automaticcss.com/3.0/dimension/header-height#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/dimension/header-height)

- [4.x](https://docs.automaticcss.com/dimension/header-height)
- [3.x](https://docs.automaticcss.com/3.0/dimension/header-height)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Backgrounds](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Cards](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Colors](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Columns](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Dimension](https://docs.automaticcss.com/3.0/dimension/header-height#)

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
- [Display & Visibility](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Elements](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Flexbox](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Forms](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Functions](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Fundamentals](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Grids](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Icons](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Layout](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Masks](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Mixins](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Overlays](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Spacing](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/dimension/header-height#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/dimension/header-height#)


- [Home page](https://docs.automaticcss.com/)
- Dimension
- Header Height

Version: 3.x

On this page

# Header Height

Establishing a variable that matches your header height is very helpful in modern development for various use cases. For example, let’s say your header is sticky and you’re using a sticky element on your page. You need a top value on your sticky element that references your website’s header height.

Automatic.css creates a `--header-height` variable automatically. You just have to tell ACSS what the height of your header is. Once ACSS has this information, it can automatically create super helpful content offsets, sticky offsets, scroll offsets, etc.

First, let’s talk about how to set your header heights. Then we’ll run through all the things ACSS can help you with when it comes to your header height.

## Header Height Values [​](https://docs.automaticcss.com/3.0/dimension/header-height\#header-height-values "Direct link to Header Height Values")

![Header Height Values](https://docs.automaticcss.com/assets/images/header-height-values-c35403d906fa021bc09a727df2293143.webp)

Header Heights

In the ACSS dashboard, navigate to Layout and then Header.

ACSS needs to know the height of your header at each breakpoint. This is easy to find by loading your site on the front end, right clicking your header, and getting the computed height. Do this at each breakpoint and insert the value into the inputs.

Note: If your header height ever changes, recalculate these values.

## Offset Page Content Automatically [​](https://docs.automaticcss.com/3.0/dimension/header-height\#offset-page-content-automatically "Direct link to Offset Page Content Automatically")

Offset Content Automatically Option

If your website uses a sticky header, it means that your header takes up some of the room in the hero section of your pages. This makes your hero spacing look off-balance.

In this case, turn on the “Offset Page Content Automatically” option. Automatic.css will now fix every page on your website automatically, restoring perfectly balanced spacing to the first section on every page.

### Exclude Headers & Pages From Content Offset [​](https://docs.automaticcss.com/3.0/dimension/header-height\#exclude-headers--pages-from-content-offset "Direct link to Exclude Headers & Pages From Content Offset")

In some cases, you might want to remove the offset on certain pages or when certain headers are present. This is possible using the exclusion options that activate when you turn on Offset Content Automatically.

Exclude Headers & Exclude Pages for Offset Content Automatically Option

You can exclude specific headers by entering any valid selector for the header. A data attribute is a really good way to do this because it also allows you to make a header sticky or not sticky from the back-end of WordPress.

We provide a default data attribute `[data-sticky-header="0"]` that you can use, which is already excluded by default. Of course, you can use any selector or list of selectors you’d like, just make sure to wrap each selector in quotes and comma separate them.

You can also disable the offset on specific pages by referencing the unique body class of the page (WordPress adds a body class to every page automatically) or by using the default utility class `.content-offset--off`.

## Sticky Offset [​](https://docs.automaticcss.com/3.0/dimension/header-height\#sticky-offset "Direct link to Sticky Offset")

The same issue with scroll-to-hash happens with sticky elements. By default sticky elements stick to the top of the screen. A sticky header will cover them up if you don’t give the sticky element an offset value.

If you want Automatic.css to automatically rescue your sticky elements and offset them, turn on the “Offset Sticky Elements Automatically” setting in the Sticky Styling panel (Additional Styling):

Offset Sticky Automatically Option

Now, when you use the `.sticky` class, you don’t have to worry about an offset. ACSS will use your header height and your offset preferences from above to generate the appropriate offset.

Of course, this can be overridden on a case-by-case basis by setting a custom top value for any sticky element.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Content Width (Safe)](https://docs.automaticcss.com/3.0/dimension/content-width-safe) [Next\\
\\
Breakout Classes](https://docs.automaticcss.com/3.0/dimension/breakout-classes)

- [Header Height Values](https://docs.automaticcss.com/3.0/dimension/header-height#header-height-values)
- [Offset Page Content Automatically](https://docs.automaticcss.com/3.0/dimension/header-height#offset-page-content-automatically)
  - [Exclude Headers & Pages From Content Offset](https://docs.automaticcss.com/3.0/dimension/header-height#exclude-headers--pages-from-content-offset)
- [Sticky Offset](https://docs.automaticcss.com/3.0/dimension/header-height#sticky-offset)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.