[Skip to main content](https://docs.automaticcss.com/3.0/cards/card-framework#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/cards/card-framework)

- [4.x](https://docs.automaticcss.com/cards/card-framework)
- [3.x](https://docs.automaticcss.com/3.0/cards/card-framework)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Backgrounds](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Cards](https://docs.automaticcss.com/3.0/cards/card-framework#)

  - [Card Framework](https://docs.automaticcss.com/3.0/cards/card-framework)
- [Colors](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Columns](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Dimension](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Elements](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Flexbox](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Forms](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Functions](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Fundamentals](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Grids](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Icons](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Layout](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Masks](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Mixins](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Overlays](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Spacing](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/cards/card-framework#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/cards/card-framework#)


- [Home page](https://docs.automaticcss.com/)
- Cards
- Card Framework

Version: 3.x

On this page

# Card Framework

The Automatic.css Card Framework is an innovative new framework for managing card styling . It reduces the amount of work you have to do when building cards, ensures that card styling is extremely consistent, and improves the scalability and maintainability of your sites.

Note: This feature is currently in experimental mode while we do extensive testing and adjustments. Settings, variables, conventions, and workflows are subject to change.

## Enabling the Card Framework [​](https://docs.automaticcss.com/3.0/cards/card-framework\#enabling-the-card-framework "Direct link to Enabling the Card Framework")

The Card Framework is turned off by default, though we _highly recommend_ you turn it on. To enable the framework, navigate to Cards from the main dashboard and then toggle the framework on.

![Card Framework Panel](https://docs.automaticcss.com/assets/images/card-framework-panel-80041bec7ef702883bb71254137d50ed.webp)

Card Framework Panel

## Automatic Card Styling [​](https://docs.automaticcss.com/3.0/cards/card-framework\#automatic-card-styling "Direct link to Automatic Card Styling")

Turning the framework on won’t change anything out of the gate. The first decision you’ll want to make is whether or not you want ACSS to style your cards automatically.

Navigate to Cards > Options and find the toggle for “Style Cards Automatically.”

This setting works by Automatically styling all cards that have the word “card” in their class name. For example: `.article-card`, `.team-card`, `.product-card`, `.review-card`, etc.

Using specific class names isn’t necessary, you just have to use the word card somewhere in the name, which is already a well-accepted standard.

If you are working on a _new_ project, we recommend turning this setting _on_. If you’re working on an existing project with existing cards, we recommend leaving this setting _off_.

### Excluding Cards From Auto Styling [​](https://docs.automaticcss.com/3.0/cards/card-framework\#excluding-cards-from-auto-styling "Direct link to Excluding Cards From Auto Styling")

If the auto card styling is picking up a class that has the word card in it, which _should not_ get card styling, you can exclude that element from automatic card styling by adjusting the Auto Card Selector under “Targeting Settings.”

Here’s the default targeting:

```css
:is([class*='card']:where(:not([class*='__'], [class*='wrapper'])))
```

Just add any selectors you want to exclude to the `:not()` list using comma-separation.

```css
:is([class*='card']:where(:not([class*='__'], [class*='wrapper'], .excluded-card)))
```

Any selectors added here will be excluded from automatic card styling.

## Manual Card Targeting [​](https://docs.automaticcss.com/3.0/cards/card-framework\#manual-card-targeting "Direct link to Manual Card Targeting")

If you’re not going to use Automatic Card Styling, you need to use the Targeting Settings to identify which cards should be controlled by the ACSS Card Framework. This is done via the Manual Card Selectors input.

There are three approaches you might want to take here.

1. **A main card utility class like `.card`.** If you take this approach, any box with the class of `.card` will have the framework enabled and will be styled automatically.
2. **A card data attribute like `[data-card]`.** If you take this approach, any box with the attribute of `[data-card]` will have the framework enabled and will be styled automatically.
3. **List specific card selectors like `.article-card`.** Using this approach, any class listed in a comma-separate list will be styled automatically.

## How the Framework Works [​](https://docs.automaticcss.com/3.0/cards/card-framework\#how-the-framework-works "Direct link to How the Framework Works")

Once the framework is applied to a card (either manual or automatic), you’ll see default card styling and can start to manipulate that styling from the ACSS dashboard.

For example, you’ll see that the card has padding, border radius, a relative position, clipped overflow, and other similar default styles. These are all very helpful and consistent with the rest of the ACSS framework and are all controllable from the dashboard inputs.

ACSS uses tokens for all styling, which are all prefixed with the word “card.” You set your default styles from the dashboard and then are free to make any adjustments you need to make on a per-class basis.

For example, padding is applied with `var(--card-padding)`, gap is applied with `var(--card-gap)`, and radius is applied with `var(--card-radius)`. Remember, this is all done for you! You never have to do this manually.

## Styling Cards with BEM (Important) [​](https://docs.automaticcss.com/3.0/cards/card-framework\#styling-cards-with-bem-important "Direct link to Styling Cards with BEM (Important)")

[BEM](https://youtu.be/tha_ynmZRaA?si=wJyCCNn_aGwBmuEi) is the best all-around syntax for organizing CSS classes and flattening your CSS. The Card Framework is based on BEM principles and you’ll want to follow BEM practices when using the Card Framework to avoid complications and to unlock additional superpowers within the framework.

This is especially true when using Automatic Card Styling. The Card Framework looks for classes that contain “card,” but that don’t have a “\_\_” modifier. If the class structure for an Article Card looks like this, you’ll break the Auto Styling framework:

```css
.article-card   .article-card-heading  .article-card-text  .article-card-link
```

All of those classes contain the word “card” without any identification of which element is a child element. Therefore, ACSS will attempt to style every single one of those elements as a card.

The appropriate structure looks like this:

```css
.article-card   .article-card__heading  .article-card__text  .article-card__link
```

This is classic BEM and best practices. Following this syntax will improve the quality of your site and ensure the card framework operates flawlessly.

**Tip:** ACSS won’t style card classes that contain the word “wrapper” or “group” either. This makes it possible to add card wrapper classes without adopting the default card styling.

## Default Styling, Light Cards, and Dark Cards [​](https://docs.automaticcss.com/3.0/cards/card-framework\#default-styling-light-cards-and-dark-cards "Direct link to Default Styling, Light Cards, and Dark Cards")

Once you start building your first card, you’ll need to start adjusting the styling to suit the design you’re trying to achieve.

For most sites, your cards will either be primarily light or primarily dark. The Card Framework supports both and you can set the most prominent one as the default via **Options > Primary Card Style.**

### Default Styling [​](https://docs.automaticcss.com/3.0/cards/card-framework\#default-styling "Direct link to Default Styling")

Default styling is styling that applies to all cards, whether they’re light or dark. This is things like spacing, typography, border styling (other than color), etc.

You can configure all your default styling in the Default panel. The following options are available (make sure you read the details – some elements require specific class names to take effect):

- **Spacing**
  - **Card Padding** – Main padding value for card content. It’s applied automatically to the main card wrapper, but can be removed from there and used in any part of the card.
  - **Card Content Gap** – The gap between all content inside cards. Is applied automatically to the main card wrapper, but can be applied manually to internal wrappers as well.
- **Typography**
  - **Heading Size** – The size of the main heading of the card, which is identified by `**__heading**`.
  - **Text Size** – The default size of text inside your card.
- **Borders**
  - **Concentric Radius** – Optionally sets card radius using concentric math to improve the radius UI of cards with boxed icons, media, avatars, etc.
  - **Border Width** – The thickness of the card border (set to your global border width by default).
  - **Border Style** – The style of the card border (solid, dotted, etc.)
  - **Border Radius** – The radius of the card (set to your global radius by default).
- **Icons**
Targeted with `__icon`
  - **Icon Size** – Size of the main icon in an icon card, as signified by.
  - **Icon Radius** – Radius of the main icon in an icon card.
- **Avatars** (Photo/Headshot, etc.)
Targeted with `__avatar`
  - **Avatar Size** – Size of the main avatar in an avatar card.
  - **Border Width** – Border width for the main avatar.
  - **Border Style** – Style of the border on the main avatar.
  - **Radius** – Radius of the main avatar (use `50vw` for a perfect circle).
  - **Aspect Ratio** – Aspect ratio of the main avatar. Use `1` for circles.
- **Media** (Featured Image, Featured Video, etc.)
Targeted with `__media`
  - **Radius** – Radius of the main media in a card
  - **Aspect Ratio** – Aspect ratio of the
  - **Object Fit**

## Light Styling & Dark Styling [​](https://docs.automaticcss.com/3.0/cards/card-framework\#light-styling--dark-styling "Direct link to Light Styling & Dark Styling")

Styles that are specific to light and dark variants are set in the Light and Dark panels respectively.

Each option has the following settings:

- **Background** – The background of your card, which supports any valid background value including images, linear gradients, etc.
- **Heading Color** – The color of your main card heading, set with `__heading`.
- **Text Color** – The color of your text.
- **Link Color & Link Color Hover** – The color of your links.
- **Button Style** – The style of any button in a card, triggered by the existence of any `.btn--` class.
- **Border Color** – The color of the card’s border.
- **Icon Style** – The style of the main icon, chosen from the Icon Framework. Again, make sure the class name uses `__icon`.
- **Avatar Border Color** – The color of the border on avatars. Make sure the class name uses `__avatar`.
- **Card Shadow** – The color and style of the shadow for your cards.

By default, if Primary Card Style is set to “Light,” your cards will be light by default and without any additional input. If it’s set to “Dark,” your cards will be dark by default.

You can call the opposite style manually on any card using one of two modifiers:

- **`--alt`** – The alt class will flip a card to the opposite style and continue to flip the card accordingly if the default ever changes.
- **`--dark` or `--light`** – These are specific classes that will call that specific style and persist indefinitely, completely independent of the “Primary Card Style” setting.

If you’re designing a card that’s always supposed to be the opposite from the others around it, use `--alt` modifier. If you’re designing a card that should be light or dark and never change, use the specific `--light` and `--dark` modifiers.

Remember, this follows proper BEM conventions. If you want to use the dark modifier, your structure should look like this:

`<div class="article-card article-card--dark">`

Notice that both classes are used. You shouldn’t use the modifier class alone by itself.

## Creating Cards [​](https://docs.automaticcss.com/3.0/cards/card-framework\#creating-cards "Direct link to Creating Cards")

The card workflow is simple – create cards as you normally do and simply follow the proper BEM conventions. Let the card framework apply its defaults and then override them where necessary.

If there’s a situation where you want to reference a card style in a place its not being applied automatically, use the Card Framework tokens.

For example, let’s say you want to remove the main padding and gap on your article cards and apply the card padding to the inner content wrapper instead. It would look like this:

```css
.article-card {
    padding: 0;
    gap: 0;
}

.article-card__content-wrapper {
    padding: var(--card-padding);
    gap: var(--card-gap);
}
```

This might seem like we’re undoing things the framework is doing, only to do them elsewhere. However, you’ll quickly realize that the styling decisions you have to make and properties you have to set are reduced by 80% to 90% when using the Card Framework. Not only that, but all your card styling is completely standardized and globally controllable.

## Container Query Support [​](https://docs.automaticcss.com/3.0/cards/card-framework\#container-query-support "Direct link to Container Query Support")

The Card Framework has unique and simple support for container queries. This allows you to change the card’s design or layout based on the size of the container it’s in.

First, enable Auto Container Query Support in Card Options:

This automatically gives any wrapping element of your cards a `container-type` of `inline-size`, opening the door for styling your card with container queries.

The easiest way to add a container query is to select the card class you want to style, go to custom CSS, and use the [card container recipe](https://docs.automaticcss.com/3.0/recipes/card-container-recipe). There’s also a [card container mixin](https://docs.automaticcss.com/3.0/mixins/card-container-mixin) if you prefer using the SCSS editor.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Auto Button Styling & Exclusions](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions) [Next\\
\\
Semantic Colors](https://docs.automaticcss.com/3.0/colors/semantic-colors)

- [Enabling the Card Framework](https://docs.automaticcss.com/3.0/cards/card-framework#enabling-the-card-framework)
- [Automatic Card Styling](https://docs.automaticcss.com/3.0/cards/card-framework#automatic-card-styling)
  - [Excluding Cards From Auto Styling](https://docs.automaticcss.com/3.0/cards/card-framework#excluding-cards-from-auto-styling)
- [Manual Card Targeting](https://docs.automaticcss.com/3.0/cards/card-framework#manual-card-targeting)
- [How the Framework Works](https://docs.automaticcss.com/3.0/cards/card-framework#how-the-framework-works)
- [Styling Cards with BEM (Important)](https://docs.automaticcss.com/3.0/cards/card-framework#styling-cards-with-bem-important)
- [Default Styling, Light Cards, and Dark Cards](https://docs.automaticcss.com/3.0/cards/card-framework#default-styling-light-cards-and-dark-cards)
  - [Default Styling](https://docs.automaticcss.com/3.0/cards/card-framework#default-styling)
- [Light Styling & Dark Styling](https://docs.automaticcss.com/3.0/cards/card-framework#light-styling--dark-styling)
- [Creating Cards](https://docs.automaticcss.com/3.0/cards/card-framework#creating-cards)
- [Container Query Support](https://docs.automaticcss.com/3.0/cards/card-framework#container-query-support)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.