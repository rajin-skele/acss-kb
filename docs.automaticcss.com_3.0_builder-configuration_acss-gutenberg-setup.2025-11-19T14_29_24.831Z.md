[Skip to main content](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup)

- [4.x](https://docs.automaticcss.com/builder-configuration/acss-gutenberg-setup)
- [3.x](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Backgrounds](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

  - [ACSS & Bricks Builder Setup](https://docs.automaticcss.com/3.0/builder-configuration/how-to-setup-acss-with-bricks-builder)
  - [ACSS & Cwicly Setup](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-cwicly)
  - [ACSS & Breakdance Setup](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance)
  - [ACSS & Oxygen Builder Setup](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-oxygen)
  - [ACSS & GeneratePress & GenerateBlocks Setup](https://docs.automaticcss.com/3.0/builder-configuration/acss-generatepress-generateblocks-setup)
  - [ACSS & Gutenberg Setup](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup)
- [Buttons & Links](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Cards](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Colors](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Columns](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Dimension](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Elements](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Flexbox](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Forms](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Functions](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Fundamentals](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Grids](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Icons](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Layout](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Masks](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Mixins](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Overlays](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Spacing](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#)


- [Home page](https://docs.automaticcss.com/)
- Builder Configuration
- ACSS & Gutenberg Setup

Version: 3.x

On this page

# ACSS & Gutenberg Setup

Automatic.css is fully compatible with WordPress’ Gutenberg editor. Follow the instructions below.

## Activating Gutenberg Support [​](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup\#activating-gutenberg-support "Direct link to Activating Gutenberg Support")

By default, Gutenberg support is turned off. Open the ACSS dashboard and navigate to Options > Gutenberg.

There, you’ll find the options ACSS makes available to you to make the Block Editor behave in a more predictable way:

![The panel with Gutenberg-related options in the AutomaticCSS dashboard](https://docs.automaticcss.com/assets/images/acss-gutenberg-switches-v3.3-783x1024-d3d2135a03b69dde73d97af9093f620e.webp)

ACSS Gutenberg Options

- **Load Styles in Block Editor** — ACSS will render styles associated with utility classes and variables inside the block editor.
- **Use Block Editor for Page Building** — ACSS will make the block editor be 100% width (like a blank page canvas) so you can build a page with blocks properly, without worrying about the inside-out approach to styles in Gutenberg.
- **Generate Color Palette** — ACSS colors, shades, and transparencies will be available in the Gutenberg editor color palette along with any other colors generated elsewhere.
- **Replace Color Palette** — ACSS color system will fully replace all existing site color options.
- **Class-First Workflow** — ACSS will move the Gutenberg classes input to the top of the block editing window for faster, easier access.

## Pages, Posts, and Custom Post Types [​](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup\#pages-posts-and-custom-post-types "Direct link to Pages, Posts, and Custom Post Types")

By default, ACSS is available in both posts and pages, but with a critical visual difference.

Since pages are prone to being used for literal page building, the page editor will render full-width. And since blog posts are prone to being used for actual blog posts, the post editor will render the standard center-column narrow layout that you usually see in the Gutenberg post editor.

Additionally, support for custom post types is not available by default.

### Adding Support for Custom Post Types [​](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup\#adding-support-for-custom-post-types "Direct link to Adding Support for Custom Post Types")

To add support for custom post types, add the below snippet to your functions.php file and add the ID of all CPTs you want to add support for, separated by a comma.

```php
add_filter(
    'acss/gutenberg/allowed_post_types',
    function( $post_types ) {
        return array_merge( $post_types, array( 'post-type-slug', 'another-slug' )
        ); // Add your post types in the array().
    }
);
```

### “Page” Block Width & “Post” Block Width [​](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup\#page-block-width--post-block-width "Direct link to “Page” Block Width & “Post” Block Width")

Gutenberg controls the width of elements in the block editor by setting a max-width on every element and then inline-centering every element. The width of elements is a fixed value.

To provide users with more flexibility, ACSS overrides this default static value with a value you can edit in the ACSS dashboard:

Gutenberg block width settings in ACSS

In fact, we give you a value for each of two contexts: pages and posts.

**Page Block Width** sets the width of blocks when editing pages and **Post Block Width** sets the width of blocks when editing posts and custom post types.

Of course, there are often times where you want a custom post type to behave like a page. In these cases, you can tell ACSS to make blocks for those post types equal to page width blocks. This is what the “Page-Width Post Types” input is for.

Just append the slug of your post type, e.g. “events” to the class `.post-type` and wrap it in quotes. Comma separate each post type class and then hit save.

Example:

`".post-type-events", ".post-type-services"`

Of course, you have to make sure you have activated ACSS for those post types using the code snippet from the previous section.

That’s all there is to it. You’re now ready to use ACSS in Gutenberg.

Last updated on **Nov 17, 2025**

[Previous\\
\\
ACSS & GeneratePress & GenerateBlocks Setup](https://docs.automaticcss.com/3.0/builder-configuration/acss-generatepress-generateblocks-setup) [Next\\
\\
Buttons & Links](https://docs.automaticcss.com/3.0/buttons-links/buttons)

- [Activating Gutenberg Support](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#activating-gutenberg-support)
- [Pages, Posts, and Custom Post Types](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#pages-posts-and-custom-post-types)
  - [Adding Support for Custom Post Types](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#adding-support-for-custom-post-types)
  - [“Page” Block Width & “Post” Block Width](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup#page-block-width--post-block-width)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.