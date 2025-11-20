[Skip to main content](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[4.x](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder)

- [4.x](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder)
- [3.x](https://docs.automaticcss.com/3.0/builder-configuration/how-to-setup-acss-with-bricks-builder)

Search````

- [Welcome](https://docs.automaticcss.com/)
- [Getting Started](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Accessibility](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Backgrounds](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Borders & Dividers](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Builder Configuration](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

  - [ACSS & Bricks Builder Setup](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder)
  - [ACSS & Gutenberg Setup](https://docs.automaticcss.com/builder-configuration/acss-gutenberg-setup)
- [Buttons & Links](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Cards](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Colors](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Columns](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Dimension](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Display & Visibility](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Elements](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Flexbox](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Forms](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Functions](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Fundamentals](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Grids](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Icons](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Layout](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Masks](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Mixins](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Overlays](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Position & Z-index](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Recipes](https://docs.automaticcss.com/recipes)

- [Shadow & Filters](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Spacing](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Textures & Overlays](https://docs.automaticcss.com/textures-overlays)
- [Typography](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)

- [Workflow enhancements](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#)


- [Home page](https://docs.automaticcss.com/)
- Builder Configuration
- ACSS & Bricks Builder Setup

Version: 4.x

On this page

If you’re using Bricks Builder and Automatic.css, please follow the setup steps below.

# Option \#1: Automatic Setup

We provide two settings files to establish the default settings for your Bricks project automatically. One is a Bricks Settings file and the other is a Bricks Theme file.

**Warning:** These files should be used to start a new project. Uploading them to an existing project will overwrite your settings and defaults.

## Step \#1: Import Bricks Settings File [​](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder\#step-1-import-bricks-settings-file "Direct link to Step \#1: Import Bricks Settings File")

Download this [Bricks Settings file (JSON)](https://docs.automaticcss.com/builder-configuration/assets/bricks-settings-acss-formatted.json) and upload it to your Bricks Settings Panel:

![](https://docs.automaticcss.com/assets/images/bricks-import-settings-1e6b71b48c6da98a2d84043e532c423e.webp)

## Step \#2: Import Bricks Theme File [​](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder\#step-2-import-bricks-theme-file "Direct link to Step \#2: Import Bricks Theme File")

Bricks uses Global [Theme Styles](https://academy.bricksbuilder.io/article/theme-styles/) to control a lot of your website’s default styling. Most of this should be left undefined, but a few settings need to be set up.

Download this [Bricks Theme file (.json)](https://docs.automaticcss.com/assets/files/bricks-theme-style-acss-821dc60a9beeecad7fbad86174a12239.json) and upload it to the Bricks Global [Theme Styles](https://academy.bricksbuilder.io/article/theme-styles/) area.

Open Bricks Builder by editing any page or template. Once in the editor, click the settings wheel toward the top left: Bricks Global Styles

Create New Theme Style in Bricks

Upload Bricks Theme Style JSON File

Once you’ve uploaded both files, you’re good to go. You can now proceed with customizing any empty settings based on your preferences (such as setting your font family in Typography > Body/Headings).

# Option \#2: Manual Setup

If you don’t want to use our settings files, you can configure the settings manually. Here are the steps:

## Step \#1: Configure Bricks Settings [​](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder\#step-1-configure-bricks-settings "Direct link to Step \#1: Configure Bricks Settings")

Navigate to Bricks > Settings in the WordPress Admin:

Bricks Builder Settings

Configure as follows:

### General [​](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder\#general "Direct link to General")

| **[Post Types](https://academy.bricksbuilder.io/article/editing-with-bricks)** |  |
| --- | --- |
| Posts | Off (recommended) |
| Pages | On |

| **[SVG Uploads](https://academy.bricksbuilder.io/article/svg-uploads)** |  |
| --- | --- |
| Administrator | On |
| Editor | User Preference |
| Author | User Preference |
| Contributor | User Preference |
| Subscriber | User Preference |

| **Miscellaneous** |  |
| --- | --- |
| Disable Bricks Open Graph Meta Tags | On |
| Disable Bricks SEO Meta Tags | On |
| Add element ID as needed | On |
| Smooth Scroll (CSS) | Off |
| Query Bricks data in search results | On ( [Read more](https://forum.bricksbuilder.io/t/can-someone-please-explain-query-bricks-data-in-search-results-what-does-it-do/4404)) |
| Save form submissions in database | User Preference |

| **Custom Breakpoints** |  |
| --- | --- |
| [https://docs.automaticcss.com/setup/website-width-breakpoints](https://docs.automaticcss.com/setup/website-width-breakpoints) | User Preference |

[Custom breakpoints](https://academy.bricksbuilder.io/article/responsive-editing/#custom-breakpoints) are best configured before you start working on your site.

### Builder Access [​](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder\#builder-access "Direct link to Builder Access")

| **Builder access** |  |
| --- | --- |
| Administrator | Full access |
| Editor | Edit Content |
| Author | User Preference |
| Contributor | User Preference |
| Subscriber | User Preference |

Set [builder access](https://academy.bricksbuilder.io/article/builder-access) per user role. To define access for a specific user edit the user profile directly.

### Templates [​](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder\#templates "Direct link to Templates")

| **Remote Templates** |  |
| --- | --- |
| Name | Frames |
| URL | [https://bricks.getframes.io](https://bricks.getframes.io/) |
| Password | \\*\\*\\* Your Frames License \*\*\* |

only if you own Frames

### Builder [​](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder\#builder "Direct link to Builder")

| **Canvas** |  |
| --- | --- |
| Disable element spacing | On |

| **Structure Panel** |  |
| --- | --- |
| Duplicate | On |
| Delete | On |
| Expand active element into view | On |

| **Dynamic Data** |  |
| --- | --- |
| Render dynamic data text on canvas | On |

| **Global Class Import** |  |
| --- | --- |
| Import Manager | Never |

### Performance [​](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder\#performance "Direct link to Performance")

| **Performance** |  |
| --- | --- |
| Disable class chaining | **On (REQUIRED)** |
| [CSS loading method](https://academy.bricksbuilder.io/article/asset-loading) | Inline Styles |

Once you’ve configured the settings, it’s time to setup your Global Theme Styles.

## Step \#2: Global Theme Styles [​](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder\#step-2-global-theme-styles "Direct link to Step \#2: Global Theme Styles")

Open Bricks Builder by editing any page. Once in the editor, click the settings wheel toward the top left:

Bricks Global Styles

Next, click on Theme Styles. Once the panel opens, click the plus sign to add a new theme:

Create New Theme Style in Bricks

Give your Theme Style a name and click “Create.”

The first thing you need to do is assign your new theme style to your entire website. You can do that in the Conditions tab:

Bricks Theme Style Conditions

**Warning:** If you don’t assign your theme styles, you won’t see them at all and ACSS won’t work properly. Make sure you assign the styles to your entire website.

**Warning:** These settings **should only be used to start a new project.** Changing them on an existing project will overwrite your current settings, all your headings that aren’t individually set will become h2. Importing templates that don’t have explicit settings will also use your defaults.

Here are the rest of the settings (panels & settings that aren’t mentioned require no changes):

- **Typography**: Set your Font Family for both body and headings.
- **Typography (Required)**: Set HTML Font Size to `var(--root-font-size)`
- **Element – Container (Required)**: Set width to `var(--content-width)`
- **Element – Code (Recommended)**: Set theme to Tomorrow Night
- **Element – Heading (Recommended to ease workflow)**: Set default Tag to H2
- **Element – Typography (Recommended to ease workflow)**: Set default Tag to p
- **Element – Image**: Set caption to no caption

Using these settings means headings will be h2. When the defaults are not what you need, change the individual element after adding it.

**Caution:** Setting other global styles in Bricks can cause conflicts with ACSS. Make sure you know exactly what you’re doing if you want to set any other global style defaults in Bricks.

That’s it! Bricks is now setup and ready to work properly with ACSS!

Last updated on **Nov 17, 2025**

[Previous\\
\\
Inverted Radius Framework](https://docs.automaticcss.com/borders-dividers/inverted-radius-framework) [Next\\
\\
ACSS & Gutenberg Setup](https://docs.automaticcss.com/builder-configuration/acss-gutenberg-setup)

- [Step #1: Import Bricks Settings File](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#step-1-import-bricks-settings-file)
- [Step #2: Import Bricks Theme File](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#step-2-import-bricks-theme-file)
- [Step #1: Configure Bricks Settings](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#step-1-configure-bricks-settings)
  - [General](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#general)
  - [Builder Access](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#builder-access)
  - [Templates](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#templates)
  - [Builder](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#builder)
  - [Performance](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#performance)
- [Step #2: Global Theme Styles](https://docs.automaticcss.com/builder-configuration/how-to-setup-acss-with-bricks-builder#step-2-global-theme-styles)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.