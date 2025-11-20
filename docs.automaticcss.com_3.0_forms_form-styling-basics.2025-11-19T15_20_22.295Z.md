[Skip to main content](https://docs.automaticcss.com/3.0/forms/form-styling-basics#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/forms/form-styling-basics)

- [4.x](https://docs.automaticcss.com/forms/form-styling-basics)
- [3.x](https://docs.automaticcss.com/3.0/forms/form-styling-basics)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Backgrounds](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Cards](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Colors](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Columns](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Dimension](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Elements](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Flexbox](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Forms](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

  - [Form Styling Basics](https://docs.automaticcss.com/3.0/forms/form-styling-basics)
- [Functions](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Fundamentals](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Grids](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Icons](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Layout](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Masks](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Mixins](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Overlays](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Spacing](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/forms/form-styling-basics#)


- [Home page](https://docs.automaticcss.com/)
- Forms
- Form Styling Basics

Version: 3.x

On this page

# Form Styling Basics

ACSS provides automatic form styling for select form systems. To get started, make sure Load Forms is turned on in the Forms screen of the ACSS dashboard:

![](https://docs.automaticcss.com/assets/images/load-forms-31579b84746d7ccf5975c9a370cfcef6.webp)

Load Forms Setting

Once activated, you’ll see three tabs and multiple settings panels.

Form Styling is divided into three areas:

- Default – All global form styles that are shared between both color styles. This covers things like spacing, font size, gaps, and more.
- Light Styles – All styles associated with a “light” form.
- Dark Styles – All styles associated with a “dark” form.

If you don’t care to use either the dark or light style set, you can simply ignore that particular tab.

## The Premise of Form Styling [​](https://docs.automaticcss.com/3.0/forms/form-styling-basics\#the-premise-of-form-styling "Direct link to The Premise of Form Styling")

Most projects don’t have multiple different form styles. As with most things, consistency is the goal. Therefore, all the forms on your site should share certain structural and spacing values. In ACSS, this is done in the Default tab.

Beyond that, you want to be able to customize the colors and look and feel of your forms. The only time form styles need to differ a lot is when you need a dark form versus a light form. Thus, we have a style set for each.

Keep in mind that this is not related to [color scheme](https://docs.automaticcss.com/3.0/colors/color-scheme-dark-mode). The light and dark form styles can be deployed on your website regardless of color scheme settings.

## Styling Forms (Form Utility Classes) [​](https://docs.automaticcss.com/3.0/forms/form-styling-basics\#styling-forms-form-utility-classes "Direct link to Styling Forms (Form Utility Classes)")

**ACSS will not style your form unless one of the `.form--` utility classes is present.** Your options are `.form--light` and `.form--dark`.

Once you’ve placed the utility class directly on the form element in the builder, you’ll see the styles change to ACSS’ defaults. You can then configure your styles very easily using live preview.

## Supported Forms [​](https://docs.automaticcss.com/3.0/forms/form-styling-basics\#supported-forms "Direct link to Supported Forms")

The ACSS Light and dark form classes are currently compatible with the following form plugins

- WS Form
- Fluent Forms
- Bricks

Additional form plugins will also be supported in the near future.

## Important Note about WS Form [​](https://docs.automaticcss.com/3.0/forms/form-styling-basics\#important-note-about-ws-form "Direct link to Important Note about WS Form")

With version 1.10.x, WS Form introduced the new Styler system, offering greater control over WordPress form design.
However, this update has impacted the functionality of our form utility classes. Therefore, we currently recommend disabling the Styler until we have fully refactored our form framework.

When the Styler is disabled, our form utility classes work without any issues.

### Disabling the Styler [​](https://docs.automaticcss.com/3.0/forms/form-styling-basics\#disabling-the-styler "Direct link to Disabling the Styler")

To disable the Styler and revert to the legacy Customize method, add the following PHP code to your theme’s `functions.php` file (preferably in a child theme) or as a code snippet:

```php
add_filter('wsf_styler_enabled', function() { return false; });
```

After making this change, navigate to **WS Form > Settings** and click **Save** to regenerate the legacy CSS files.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Flexbox Classes](https://docs.automaticcss.com/3.0/flexbox/flexbox-classes) [Next\\
\\
Calc()](https://docs.automaticcss.com/3.0/functions/calc)

- [The Premise of Form Styling](https://docs.automaticcss.com/3.0/forms/form-styling-basics#the-premise-of-form-styling)
- [Styling Forms (Form Utility Classes)](https://docs.automaticcss.com/3.0/forms/form-styling-basics#styling-forms-form-utility-classes)
- [Supported Forms](https://docs.automaticcss.com/3.0/forms/form-styling-basics#supported-forms)
- [Important Note about WS Form](https://docs.automaticcss.com/3.0/forms/form-styling-basics#important-note-about-ws-form)
  - [Disabling the Styler](https://docs.automaticcss.com/3.0/forms/form-styling-basics#disabling-the-styler)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.