<a href="https://github.com/arcanist-sh/brutalist-blueprint">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.png">
    <img src=".github/assets/banner-light.png" alt="brutalist-blueprint, a Zola theme: technical drawings for developer tools.">
  </picture>
</a>

A [Zola](https://www.getzola.org) theme for developer tools and compilers: technical-drawing
grid lines, hard borders, monospace everywhere, and a slowly turning wireframe in the hero.
It began as the design of the original [bhc](https://arcanist.sh/bhc/) website; the screenshots below are that site.
The repository also holds a demo site for a fictional compiler, [live here](https://arcanist-sh.github.io/brutalist-blueprint/);
run `zola serve` in a clone to see it locally.

![brutalist-blueprint landing page, dark mode](screenshots/home-dark.png)

| Light mode | Content page | Blog post |
|---|---|---|
| ![Landing page in light mode](screenshots/home-light.png) | ![A content page](screenshots/page-dark.png) | ![A blog post](screenshots/post-dark.png) |

## Features

- A product landing page, driven from `config.toml`: a hero with a tabbed install terminal,
  feature grid, tabbed code examples, benchmark stats and an FAQ. Sections you leave empty are
  left out.
- Content pages with a wireframe page header, and code blocks styled as terminal windows
  with a file label and a copy button.
- A blog: a dated index of posts, with optional tags.
- Light and dark modes that follow the system setting, with a toggle that remembers the
  visitor's choice.
- Animated canvas wireframes in the hero, page headers and footer.
- A header with dropdown menus and a mobile menu, and footer link columns.
- Open Graph, Twitter card and JSON-LD metadata, favicons and a web manifest.

## Installation

Add the theme as a git submodule:

```sh
git submodule add https://github.com/arcanist-sh/brutalist-blueprint.git themes/brutalist-blueprint
```

Then enable it in `config.toml`:

```toml
theme = "brutalist-blueprint"
compile_sass = true
```

The landing page uses its own template. Set it on the home section in `content/_index.md`:

```toml
+++
template = "landing.html"
+++
```

Pages use `page.html` by default. Blog posts go in a section that sets
`sort_by = "date"`, `template = "blog-section.html"` and `page_template = "blog-post.html"`.

The theme is built and tested with Zola 0.23. Zola 0.23 changed the template engine, so this
version does not run on Zola 0.22 or older.

## Configuration

Everything is optional. The theme's own defaults live in `theme.toml`, and Zola merges your
`[extra]` tables over them.

### Site

```toml
[extra]
brand_short = "acme"                      # text logo in the header (defaults to the title)
github_repo = "https://github.com/you/acme"
docs_url = "/docs/"                       # target of the hero's "Get Started" button
discussions_url = "https://github.com/you/acme/discussions"
author = "Acme Inc."
programming_language = "Rust"             # JSON-LD programmingLanguage, omitted if unset
keywords = "compiler, toolchain"
twitter_handle = "@acme"

og_image = "img/og-image.png"
og_image_width = 1200
og_image_height = 630
og_image_alt = "Acme: a fast compiler"

favicon = "favicon.ico"
favicon_png = "favicon.png"
favicon_svg = "favicon.svg"
apple_touch_icon = "apple-touch-icon.png"
webmanifest = "site.webmanifest"

[extra.social]
github = "https://github.com/you/acme"
twitter = "https://x.com/acme"
discord = "https://discord.gg/…"
```

### Navigation

```toml
[[extra.nav_links]]
name = "Docs"
url = "/docs/"
icon = """<svg …></svg>"""                # optional, 14×14 works best

[[extra.nav_links]]
name = "Reference"
dropdown = true
[[extra.nav_links.items]]
name = "CLI"
url = "/cli/"
desc = "Every command and flag"
[[extra.nav_links.items]]
name = "Changelog"
url = "https://github.com/you/acme/releases"
external = true
```

### Landing page

```toml
[extra.product]
tagline = "Acme Compiler"
subtitle = "One sentence about what it does."
badge = "beta"                            # small label in the hero's top bar
releases_url = "https://github.com/you/acme/releases"   # where the badge links
docs_button_url = "https://docs.example.com"            # the "Full Documentation" button
features_title = "Features"
features_subtitle = "Why you'd pick it."
footer_tagline = "Fast. Correct. Boring."
footer_note = "© 2026 Acme. MIT License."  # HTML allowed

[[extra.product.install_methods]]
id = "script"
label = "Script"
command = "curl -fsSL https://example.com/install.sh | sh"
default = true                            # the tab shown first
icon = """<svg …></svg>"""                # optional

[[extra.product.features]]
title = "Fast"
description = "Compiles a million lines in a second."
icon = """<svg …></svg>"""

[[extra.product.profiles]]               # tabbed code examples
id = "hello"
name = "Hello"
description = "The smallest program."
example_file = "main.acme"
example_code = """print("hello")"""
usage = "acme run main.acme"
flag = "--release"                        # optional label above the description
language = "rust"                         # optional class for the code block

[[extra.product.faq]]
question = "Is it production-ready?"
answer = "Not yet. HTML is allowed here."

[extra.product.benchmarks]
enabled = true
title = "Benchmarks"
subtitle = "Measured on a 2026 laptop."
cta_text = "Full results"
cta_url = "/benchmarks/"
[[extra.product.benchmarks.stats]]
label = "Cold build"
speedup = "3.1×"
native = "1.2s"
native_label = "acme"
cabal = "3.7s"
baseline_label = "baseline"
hx_percent = 32                           # bar width, in percent of the baseline

[[extra.product.footer_links]]
title = "Docs"
[[extra.product.footer_links.links]]
text = "Get started"
url = "/docs/"
[[extra.product.footer_links.links]]
text = "GitHub"
url = "https://github.com/you/acme"
external = true
```

### Blog posts

A post can set `extra.tag` in its front matter (for example `tag = "release"`). The tag is
shown on the post and in the index.

## Your own logo and content

The theme leaves three partials for you to fill. Create a file with the same name under your
site's `templates/partials/` and Zola uses yours instead.

| Partial | Default | What it's for |
|---|---|---|
| `brand-lockup.html` | `brand_short` as text | The header logo. Give your `<svg>` the class `brand-lockup` and it gets sized to the header. |
| `brand-mark.html` | empty | The large mark on the right of the hero. Hidden when empty. |
| `landing-intro.html` | empty | Anything you want between the hero and the features grid. |

Colors are CSS custom properties defined in `sass/tokens/_colors.scss`. To change them,
create `sass/main.scss` in your site. It replaces the theme's file of the same name, so
import the theme's stylesheet first and redefine the properties after it:

```scss
@import "../themes/brutalist-blueprint/sass/main";

:root {
  --color-accent: #0ea5a4;      // links, buttons, highlights
  --color-brand-mark: #0ea5a4;  // logo and hero mark
}
```

## License

[MIT](LICENSE)
