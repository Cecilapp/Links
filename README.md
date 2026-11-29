_Links_ is an open source Linktree alternative powered by [Cecil](https://cecil.app), [Tailwind CSS](https://tailwindcss.com) and [Font Awesome](https://fontawesome.com).

[![Links website](https://raw.githubusercontent.com/Cecilapp/Links/main/docs/screenshot.png)](https://links.cecil.app)

Demo: <https://cecil-links-demo.netlify.app>

## Install

> [!IMPORTANT]
> PHP 8.3 and [Composer](https://getcomposer.org) are required.

The easiest way to create a new Links project is using Composer:

```bash
composer create-project cecil/links --ask
```

## Usage

### Preview

You can easily preview your site locally with the following command:

```bash
composer serve
```

> [!TIP]
> This is a shortcut for `php cecil.phar serve --open`: the option `--open` automatically opens your site in the default web browser.

### Configuration

Define site configuration and social identities in [`cecil.yml`](cecil.yml):

```yaml
title: <main title>
baseurl: <site URL, with a trailing slash>
baseline: "<short presentation>" # optional, recommended
description: "<SEO description>" # optional, recommended
author: # used by metatags, optional
  name: <author name>
  url: <url>
  email: <email> # used in social identities block, optional
social: # social identities
  <name>: # github, linkedin, instagram, youtube, mastodon, bluesky, threads, twitter or x
    url: <url>
avatar: avatar.png # file in `assets/` (e.g. `assets/avatar.png`)
image: avatar.png # Open Graph image, optional, recommended
pwa:
  manifest:
    background_color: "#EFF6FF" # PWA background color
    theme_color: "#EFF6FF"      # theme color
    theme_color_dark: "#162556" # theme color in dark mode
  serviceworker:
    enabled: false             # turns on PWA
# buttons color
links:
  buttons:
    color: page # page or css ('page' by default)
```

> [!TIP]
> Put your own avatar in `assets/avatar.png`: otherwise the default avatar of the theme is used.
>
> The exhaustive [Cecil](https://cecil.app) documentation is available at [cecil.app](https://cecil.app/documentation/configuration/).

### Manage page

From `pages/index.md` file you can:

1. change page structure with _blocks_ array in _front matter_
2. add links in the `items` of a `links` block
3. add rich content authoring in Markdown in page _body_ (optional)

```yaml
---
blocks:
  - name: content # page content
  - name: links   # links block
    items:
      - title: <title>
        url: <url>
        color: "<#hexa_code>" # hexadecimal color code, optional (e.g. "#1DA1F2")
        icon: <style>:<name>  # Font Awesome icon (https://fontawesome.com/icons), optional (e.g. "brands:github", or "house" for a solid icon)
      - title: <title>
        url: <url>
        fallback: <path or URL> # image used if no image is found on the website, optional
      - title: <title>
        url: <url>
        image: <path or URL> # displays an image instead of a button, optional
      - image: <path or URL>
        alt: <text>          # alternative text, used only if the link has no title
      - title: <title>
        video: <path>        # displays a video instead of a button, optional
  - name: social  # social identities
---
Content here.
```

> [!TIP]
> You can add as many `links` blocks as you want, e.g. to group links by topic:
>
> ```yaml
> blocks:
>   - name: links
>     items:
>       - title: My website
>         url: https://example.com
>   - name: content
>   - name: links
>     items:
>       - title: My blog
>         url: https://example.com/blog/
> ```

Each `links` block is displayed as a separate list of buttons.

> [!NOTE]
> Links defined in the `links` variable of the _front matter_ (previous format) are still supported as a fallback when a `links` block has no `items`.

## Publish

Run the following command:

```bash
composer build
```

Then just deploy the content of the `_site` directory to your web hosting solution.

Ready-to-use configurations are provided for [Netlify](netlify.toml), [Vercel](vercel.json) and [GitHub Pages](.github/workflows/build.yml).

To deploy with GitHub Pages, set _Settings > Pages > Source_ to _GitHub Actions_: the site is then built and deployed on every push to `main` (and only built on pull requests).

> [!NOTE]
> The Cecil version used to build the site is pinned with the `CECIL_VERSION` variable (in `netlify.toml`, `vercel.json` and `.github/workflows/build.yml`): update it to upgrade Cecil.

## Customize

### Buttons color

You can disable page's buttons color and use CSS color instead:

_cecil.yml:_

```yaml
links:
  buttons:
    color: css
```

### CSS theme

You can customize theme through the file `./assets/tailwind.css`, then rebuild CSS:

```bash
composer css:build
```

Use `composer css:watch` to rebuild CSS on every change.

> [!NOTE]
> The [Tailwind CSS](https://tailwindcss.com) standalone binary is automatically downloaded by [`tailwind-builder`](https://github.com/ArnaudLigny/tailwind-builder): Node.js is not required.

## Update

If you want to update the [_links_](https://github.com/Cecilapp/theme-links#readme) theme and _component themes_ (i.e.: [_fontawesome_](https://github.com/Cecilapp/theme-fontawesome#readme), [_pwa_](https://github.com/Cecilapp/theme-pwa#readme), [_redirects_](https://github.com/Cecilapp/theme-redirects#readme) and [_headers_](https://github.com/Cecilapp/theme-headers#readme)) you must run the following command:

```bash
composer update
```

> [!TIP]
> After a themes update, clear the cache to avoid stale templates errors:
>
> ```bash
> php cecil.phar cache:clear
> ```

## License

_Links_ is a free software distributed under the terms of the MIT license.

© [Arnaud Ligny](https://arnaudligny.fr)
