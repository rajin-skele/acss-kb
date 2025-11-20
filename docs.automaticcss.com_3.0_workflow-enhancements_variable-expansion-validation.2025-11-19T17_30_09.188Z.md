[Skip to main content](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation)

- [4.x](https://docs.automaticcss.com/workflow-enhancements/variable-expansion-validation)
- [3.x](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Backgrounds](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Cards](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Colors](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Columns](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Dimension](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Elements](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Flexbox](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Forms](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Functions](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Fundamentals](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Grids](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Icons](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Layout](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Masks](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Mixins](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Overlays](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Spacing](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#)

  - [Auto-BEM Builder Enhancement Feature](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem)
  - [Real-Time Dashboard](https://docs.automaticcss.com/3.0/workflow-enhancements/real-time-dashboard)
  - [Bricks Button UI Compatibility](https://docs.automaticcss.com/3.0/workflow-enhancements/bricks-button-ui-compatibility)
  - [Pixel to Rem Auto-Conversion](https://docs.automaticcss.com/3.0/workflow-enhancements/prem)
  - [Right Click Context Menu](https://docs.automaticcss.com/3.0/workflow-enhancements/right-click-context-menu)
  - [Variable Expansion & Validation](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation)

- [Home page](https://docs.automaticcss.com/)
- Workflow enhancements
- Variable Expansion & Validation

Version: 3.x

On this page

# Variable Expansion & Validation

Automatic.css makes using variables and calc() expressions easy with our “Variable Expansion” feature.

Start by turning on Variable Expansion in the dashboard under Options > Workflow Enhancements:

![Workflow Enhancements Panel](https://docs.automaticcss.com/assets/images/workflow-enhancements-bb852512e75570bff13c4ec3ec03cd09.webp)

Workflow Enhancements Panel

Now, you can stop typing `var()` and `calc()` expressions in the builder.

## Using variable expansion in input fields [​](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation\#using-variable-expansion-in-input-fields "Direct link to Using variable expansion in input fields")

In an input field, you can expand any variable by typing the stem (e.g. “–primary”) and hitting the Enter key. ACSS will automatically turn “`--primary`” into “`var(--primary)`.”

For calculations, you can simply type the calculation. For example, ACSS will turn “`50vh + 100px`” into “`calc(50vh + 100px)`.”

You can also use variable stems and math at the same time. ACSS will turn “`--space-m * 1.1`” into “`calc(var(--space-m) * 1.1)`“.

## Using variable expansion in CSS [​](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation\#using-variable-expansion-in-css "Direct link to Using variable expansion in CSS")

CSS and code blocks also support variable expansion. The difference is that expansion happens when closing a line with “;” instead of with the Enter key.

Let’s say you’re going to type “`--space-l * 1.1`” as a property value. Sometimes people expect the `--space-l` to expand to `var(--space-l)` as they go, or they try to hit enter to trigger it. This is incorrect/unnecessary. All you have to do is finish typing the entire value and then close off the value with “;” as you normally do when writing CSS. The “;” will trigger the expansion of everything within the string.

## String validation [​](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation\#string-validation "Direct link to String validation")

This feature also provides validation to ensure that your `var()` and `calc()` expressions are accurate and won’t throw CSS errors. If an expression is invalid, you’ll see warnings for an incorrect number of brackets. This is tremendously helpful at catching errors and potentially creating stylesheet breakage with invalid `var()`s.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Right Click Context Menu](https://docs.automaticcss.com/3.0/workflow-enhancements/right-click-context-menu)

- [Using variable expansion in input fields](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#using-variable-expansion-in-input-fields)
- [Using variable expansion in CSS](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#using-variable-expansion-in-css)
- [String validation](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation#string-validation)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.