[Skip to main content](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class)

- [4.x](https://docs.automaticcss.com/accessibility/hidden-accessible-class)
- [3.x](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

  - [Clickable Parent](https://docs.automaticcss.com/3.0/accessibility/clickable-parent)
  - [Focus Classes](https://docs.automaticcss.com/3.0/accessibility/focus-classes)
  - [Global Focus Styling](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling)
  - [Hidden Accessible Class](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class)
  - [Focus Parent](https://docs.automaticcss.com/3.0/accessibility/focus-parent)
  - [Reduce Motion](https://docs.automaticcss.com/3.0/accessibility/reduce-motion)
- [Backgrounds](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Cards](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Colors](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Columns](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Dimension](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Elements](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Flexbox](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Forms](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Functions](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Fundamentals](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Grids](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Icons](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Layout](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Masks](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Mixins](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Overlays](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Spacing](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#)


- [Home page](https://docs.automaticcss.com/)
- Accessibility
- Hidden Accessible Class

Version: 3.x

On this page

# Hidden Accessible Class

Creating clickable elements without discernable text is a common accessibility mistake in web design. An example would be a group of social follow icons. The developer will add the icons to the page, link them to various social profiles, and then move on.

The problem is that assistive technology cannot announce what these items are or what they’re for. Instead, the element will be announced by reading its raw URL. This is a definite accessibility violation.

There are two solutions:

1. Use an [aria-label](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-label)
2. Use hidden accessibility text

Of course, aria labels aren’t without downsides:

- You can’t always add an `aria-label` (if the builder doesn’t allow you to access the relevant part of the element or doesn’t permit you to add HTML attributes in a given situation).
- Aria labels often aren’t translated by translation tools.
- Aria labels are often hidden and forgotten, creating disconnects and improper aria text when pages are edited.

A simple alternative method is the use of hidden accessibility text with the utility `.hidden-accessible`.

## Using the Hidden Accessible utility class [​](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class\#using-the-hidden-accessible-utility-class "Direct link to Using the Hidden Accessible utility class")

Let’s continue with our example above. You want to link a social icon to a social profile. Here’s your HTML:

```html
<a href="#"><i class="fb-icon"></i></a>
```

Again, screen readers and search engines have no idea what to do with this.

However, if we add text inside the link, the text will be announced and used as an anchor link:

```html
<a href="#"><i class="fb-icon"></i>Follow us on Facebook</a>
```

The link will be announced as “Follow us on Facebook.”

While this solves the accessibility problem, it creates a new UX/UI problem. We don’t want the text here! It breaks the design.

This is precisely where we need to deploy `.hidden-accessible`.

I’ll break the HTML up into multiple lines to make it easier for you to read:

```html
<a href="#">
    <i class="fb-icon"></i>
    <span class="hidden-accessible">Follow us on Facebook</span>
</a>
```

Hidden accessible hides the text from sighted users while retaining the information for assistive technology and search engines.

## How do I know there’s hidden text if it’s hidden? [​](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class\#how-do-i-know-theres-hidden-text-if-its-hidden "Direct link to How do I know there’s hidden text if it’s hidden?")

Good question! You’re right to be concerned. If you deploy hidden text everywhere, you might forget it’s there. Then, when you make changes to a page, you might forget to update the hidden text. This would be bad!

Thankfully, we’ve already thought of that. Unlike similar classes that hide text for accessibility purposes, Automatic.css deploys an accessibility icon next to any hidden text when you’re working in the builder.

This icon alerts you to the presence of hidden accessibility text so you can remember it’s there and remember to update it as needed.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Global Focus Styling](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling) [Next\\
\\
Focus Parent](https://docs.automaticcss.com/3.0/accessibility/focus-parent)

- [Using the Hidden Accessible utility class](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#using-the-hidden-accessible-utility-class)
- [How do I know there’s hidden text if it’s hidden?](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class#how-do-i-know-theres-hidden-text-if-its-hidden)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.