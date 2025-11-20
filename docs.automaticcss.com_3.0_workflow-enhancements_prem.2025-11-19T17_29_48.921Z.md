[Skip to main content](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/workflow-enhancements/prem)

- [4.x](https://docs.automaticcss.com/workflow-enhancements/prem)
- [3.x](https://docs.automaticcss.com/3.0/workflow-enhancements/prem)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Backgrounds](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Cards](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Colors](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Columns](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Dimension](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Elements](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Flexbox](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Forms](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Functions](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Fundamentals](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Grids](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Icons](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Layout](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Masks](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Mixins](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Overlays](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Spacing](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#)

  - [Auto-BEM Builder Enhancement Feature](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem)
  - [Real-Time Dashboard](https://docs.automaticcss.com/3.0/workflow-enhancements/real-time-dashboard)
  - [Bricks Button UI Compatibility](https://docs.automaticcss.com/3.0/workflow-enhancements/bricks-button-ui-compatibility)
  - [Pixel to Rem Auto-Conversion](https://docs.automaticcss.com/3.0/workflow-enhancements/prem)
  - [Right Click Context Menu](https://docs.automaticcss.com/3.0/workflow-enhancements/right-click-context-menu)
  - [Variable Expansion & Validation](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation)

- [Home page](https://docs.automaticcss.com/)
- Workflow enhancements
- Pixel to Rem Auto-Conversion

Version: 3.x

On this page

# Pixel to Rem Auto-Conversion

In most scenarios, modern web design calls for using relative units over static units (pixels). One of the most common and useful relative units is the `rem` unit.

As explained in the below video, rem units map directly to the root font size of the website. In most cases, the root font size is 100%, and rendered by most browsers as 16px.

[PB101: L05 - Static vs Relative Units - YouTube](https://www.youtube.com/watch?v=cwfxZRLqyus&embeds_referring_euri=https%3A%2F%2Fautomaticcss.com%2F)

The challenge with using rem units is that they’re hard to calculate on the fly if you use pixels as a reference point.

For example, if you need 60px of spacing, how many rems is that? It’s 60 divided by 16, which equals 3.75rem. Many people can do that math on the fly, but what happens when dealing with decimals? 64.5px is 4.03125rem. That’s not math that most people can do in their heads. And since time is money, breaking out a calculator every two minutes to calculate rem units is out of the question.

Enter ACSS’ **Pixel to Rem Auto-Conversion (ctr)** feature.

When entering values in builder input fields, you can type the pixel value you want and add “ctr” as the unit. When you use “ctr” and press enter, Automatic.css will automatically swap the pixel value for the correct rem value. And yes, it does this based on your website’s root font size, whether you’ve chosen 100%, 62.5%, or anything else.

## What about custom CSS? [​](https://docs.automaticcss.com/3.0/workflow-enhancements/prem\#what-about-custom-css "Direct link to What about custom CSS?")

Good news! The same auto-conversion works in custom CSS when using the builder’s CSS areas in the builder canvas. The semicolon will trigger the conversion rather than the return key. If the ctr is used prior to the end of the line, it’s okay – the conversion will still take place as soon as you add the semicolon on the end of the line.

## What about custom CSS outside of the builder? [​](https://docs.automaticcss.com/3.0/workflow-enhancements/prem\#what-about-custom-css-outside-of-the-builder "Direct link to What about custom CSS outside of the builder?")

While we can’t run the auto-converter in every tool that’s ever been built for adding CSS to a website, we do offer a new [ctr() function](https://docs.automaticcss.com/3.0/functions/ctr). So, any tool that allows you to write SCSS and hook into Automatic.css, like WPCodeBox, will allow you to use the auto-converter when writing your custom CSS.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Bricks Button UI Compatibility](https://docs.automaticcss.com/3.0/workflow-enhancements/bricks-button-ui-compatibility) [Next\\
\\
Right Click Context Menu](https://docs.automaticcss.com/3.0/workflow-enhancements/right-click-context-menu)

- [What about custom CSS?](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#what-about-custom-css)
- [What about custom CSS outside of the builder?](https://docs.automaticcss.com/3.0/workflow-enhancements/prem#what-about-custom-css-outside-of-the-builder)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.