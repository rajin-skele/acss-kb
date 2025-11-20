[Skip to main content](https://docs.automaticcss.com/3.0/grids/variable-grid#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/grids/variable-grid)

- [4.x](https://docs.automaticcss.com/grids/variable-grid)
- [3.x](https://docs.automaticcss.com/3.0/grids/variable-grid)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Backgrounds](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Cards](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Colors](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Columns](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Dimension](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Elements](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Flexbox](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Forms](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Functions](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Fundamentals](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Grids](https://docs.automaticcss.com/3.0/grids/variable-grid#)

  - [Auto Alternating Grids](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids)
  - [Grid Variables](https://docs.automaticcss.com/3.0/grids/grid-variables)
  - [Auto Grid Mixin](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin)
  - [Auto Grids](https://docs.automaticcss.com/3.0/grids/auto-grids)
  - [Content Grid](https://docs.automaticcss.com/3.0/grids/content-grid)
  - [Grid Classes](https://docs.automaticcss.com/3.0/grids/grid-classes-standard)
  - [Masonry Layouts](https://docs.automaticcss.com/3.0/grids/masonry-layouts)
  - [Variable Grids](https://docs.automaticcss.com/3.0/grids/variable-grid)
- [Icons](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Layout](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Masks](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Mixins](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Overlays](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Spacing](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/grids/variable-grid#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/grids/variable-grid#)


- [Home page](https://docs.automaticcss.com/)
- Grids
- Variable Grids

Version: 3.x

On this page

# Variable Grids

Variable Grid is a unique, powerful, lightweight, automatically responsive grid system that’s not currently found in any other framework. In this article, we’ll discuss how Variable Grids work and when you should and shouldn’t use them.

## How Variable Grids work [​](https://docs.automaticcss.com/3.0/grids/variable-grid\#how-variable-grids-work "Direct link to How Variable Grids work")

In a [traditional grid system](https://docs.automaticcss.com/3.0/grids/grid-classes-standard), grid cells stack at specific breakpoints (based on your choices at each breakpoint). This means that the grid is responding to the size of the device or window and not the size of the elements in the grid.

In our **Variable Grid system**, grid cells stack automatically when items in the grid are squeezed to their minimum allowed width. Instead of the grid responding to a specific device size, it responds only to the current width of its children.

One of the problems with the traditional grid system, other than needing a ton of utility classes to pull it off, is that you can’t always protect child elements from getting too narrow. If the “too narrow” point happens between breakpoints, there’s not much you can do about it.

With Variable Grids, this is never a problem. You decide what the minimum allowed width for items in the grid is, and the Variable Grid will fill itself at each breakpoint accordingly.

## Benefits of Variable Grids [​](https://docs.automaticcss.com/3.0/grids/variable-grid\#benefits-of-variable-grids "Direct link to Benefits of Variable Grids")

There are some benefits to Variable Grids over traditional grids:

- **Automatically responsive.** You don’t have to make decisions at different breakpoints.
- **Works very similar to container queries, but without container queries & easier than container queries.** The grid responds to the child’s size rather than to device breakpoints.
- **Low-input.** It’s two utilities, max.
- **Lightweight.** The entire Variable Grid system is five lines of code (vs. 430 lines for utility classes for a traditional grid system).
- **There are no column count limitations.** Unlike other grid systems, there are no column-count utilities. You can have anywhere from 1 to 1000 (assuming 1000 items are small enough to fit in a row).
- **Variable Grids are simpler to manipulate dynamically**. You can use Javascript to quickly set or change the grid structure on the fly.

## Limitations of Variable Grids [​](https://docs.automaticcss.com/3.0/grids/variable-grid\#limitations-of-variable-grids "Direct link to Limitations of Variable Grids")

Variable Grids aren’t perfect for every situation. If you want tight control over the number of columns in the grid or the number of columns at each breakpoint, or you want uneven columns, you might want to opt for traditional grids.

The first two things are controllable with Variable Grids, but you might find that achieving this level of control with Variable Grids is a little more cumbersome. Uneven columns are not achievable without spans, and once you get into this level of manipulation, you should question your decision to use a Variable Grid in the first place.

## How to create a Variable Grid [​](https://docs.automaticcss.com/3.0/grids/variable-grid\#how-to-create-a-variable-grid "Direct link to How to create a Variable Grid")

There are three ways to create a variable grid: utility class, variable-grid-columns recipe, and variable-grid recipe.

To create a variable grid with the utility class, simply assign the `.variable-grid` class to any box. Unlike our other grid systems, there are no additional classes to use.

If the box is the content width of your website, like a traditional `section` container, you’ll immediately get two equal columns that are automatically responsive. In some cases (like a 50/50 content layout), this may fit your needs perfectly. You can move on without giving the grid any additional input.

In cases where you need more than two columns or you have elements that are sensitive to specific widths (like cards), the next step is to tell the Variable Grid what the minimum width is. This is done with the `var(--min)` utility.

```css
%root% {
    --min: 380px;
}
```

Typically you’ll want to set this `--min` value at the ID level so it only applies to that specific instance of variable grid.

In a page builder like Bricks, you can set the value of the variable two ways.

The first method is to add the `--min` via the custom CSS tab. This is probably the fastest, most obvious, and most maintainable method.

![var(--min) added via custom CSS in Bricks](https://docs.automaticcss.com/assets/images/var--min-1af6932abd312650dbf27434df928a9f.webp)

Note: Do not attach this custom CSS to the `.variable-grid` class itself. That would apply the same width to every instance of variable grids across your website. Since the grids you’ll be building are all different, you want to assign the `--min` to each unique instance. This is best done at the ID level.

The second method is to add the –min via the data attributes feature:

This adds the `--min` as an inline CSS style which, by default, only applies to that unique instance of your grid.

We named this “Variable Grid” because of the variable nature of how they behave and the fact that it’ll help remind you that they’re based on a `--min` variable.

The **recipe** methods allow you to attach variable grids to custom classes.

`@variable-grid-columns` gives you the literal grid-template-columns value for Variable Grid. Type the name of the recipe and hit enter in the `grid-template-columns` input and it’ll expand to the full `grid-template-columns` value.

You can then use the `--min` variable as shown above, but this time you can attach the `--min` to the custom class you made for the grid.

The second recipe method is the full recipe for Variable Grid. On your custom grid class, navigate to the CSS input and then type `@variable-grid;` –– as soon as you type “;” on the end, the recipe will expand.

The full recipe gives you all the Variable Grid code, including a `--min` that you can customize.

## Understanding `var(--min)` [​](https://docs.automaticcss.com/3.0/grids/variable-grid\#understanding-var--min "Direct link to understanding-var--min")

There are two ways to use `var(--min)`. The first is to set a minimum allowed width for grid children (literal use). The second is to use `var(--min)` as more of an “optimal” width.

Variable grids work by filling the grid with as many children as will fit in a row, according to the minimum width. As long as the minimum width hasn’t been achieved, the grid will keep filling the row with more items.

Let’s say you’re creating a grid of team member cards. In your mind, you want a three-column grid. But when you set `var(--min)` according to the bare minimum you want those cards to ever be, the grid might turn out to be a four-column grid.

Instead of choosing a bare minimum value, you can choose a slightly bigger minimum value. With this new minimum, the grid may now only fit three cards in a row. All good!

## Changing var(–min) at breakpoints [​](https://docs.automaticcss.com/3.0/grids/variable-grid\#changing-varmin-at-breakpoints "Direct link to Changing var(–min) at breakpoints")

Variable Grids are automatically responsive. A downside of this is that you might find an uneven grid at a specific breakpoint, or even an orphaned item.

In CSS Grid land, this is seen as perfectly acceptable, though it offends some people’s OCD. Thankfully, if your OCD is triggered by this, it’s a fixable solution.

You can re-assign the value of `var(--min)` at any breakpoint. All you have to do is choose a new value that restructures the grid to your desired configuration.

Being OCD about this will limit the “automatic” nature of Variable Grids, but that’s the tradeoff.

## Setting or changing var(–min) dynamically with Javascript [​](https://docs.automaticcss.com/3.0/grids/variable-grid\#setting-or-changing-varmin-dynamically-with-javascript "Direct link to Setting or changing var(–min) dynamically with Javascript")

If you’re in a situation where you need to set or change the behavior a grid (like the number of items per row) dynamically with Javascript, Variable Grids might be a good option. Instead of having to dynamically add or remove classes, or create additional variables, you can simply change the value of `var(--min)` dynamically with inline CSS.

```html
<div class="my-variable-grid" style="--min: 320px;"></div>
```

## Have fun! [​](https://docs.automaticcss.com/3.0/grids/variable-grid\#have-fun "Direct link to Have fun!")

Variable Grids are not the be-all, end-all of CSS Grid, but they’re extremely helpful in a variety of situations that require even grids. The fact that they’re so lightweight is a huge benefit as well.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Masonry Layouts](https://docs.automaticcss.com/3.0/grids/masonry-layouts) [Next\\
\\
Icon Framework](https://docs.automaticcss.com/3.0/icons/icon-framework)

- [How Variable Grids work](https://docs.automaticcss.com/3.0/grids/variable-grid#how-variable-grids-work)
- [Benefits of Variable Grids](https://docs.automaticcss.com/3.0/grids/variable-grid#benefits-of-variable-grids)
- [Limitations of Variable Grids](https://docs.automaticcss.com/3.0/grids/variable-grid#limitations-of-variable-grids)
- [How to create a Variable Grid](https://docs.automaticcss.com/3.0/grids/variable-grid#how-to-create-a-variable-grid)
- [Understanding `var(--min)`](https://docs.automaticcss.com/3.0/grids/variable-grid#understanding-var--min)
- [Changing var(–min) at breakpoints](https://docs.automaticcss.com/3.0/grids/variable-grid#changing-varmin-at-breakpoints)
- [Setting or changing var(–min) dynamically with Javascript](https://docs.automaticcss.com/3.0/grids/variable-grid#setting-or-changing-varmin-dynamically-with-javascript)
- [Have fun!](https://docs.automaticcss.com/3.0/grids/variable-grid#have-fun)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.