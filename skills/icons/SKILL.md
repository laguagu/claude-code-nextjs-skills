---
name: icons
description: Sources icons, country flags, file-type marks, brand logos (also AI models, coding agents, MCP and sports leagues), websites' own site icons, team crests and coats of arms that fit the app's existing visual language. Use when adding an icon, finding an official logo such as Claude, Copilot, Gemini, MCP or UFC, a news site's or source's icon, a crest or coat of arms, building a language switcher, or the project's icon library has no match. Covers Iconify, svgl, LobeHub and Wikidata with Wikimedia Commons; use frontend-design for overall visual direction and shadcn for general component installation.
license: MIT
---

# Source icons that fit

Reuse the project's icon family for ordinary UI glyphs. Choose a different source
when the mark represents a brand, country or file type, then check it in context.

## Where to look

| Need | Starting point |
|---|---|
| UI glyph | The project's existing library |
| Country flag | Iconify: `circle-flags`, `flag`, `flagpack`; `tabler-flags` is keyed by English country name (`tabler-flags:finland`) |
| Flag or coat of arms of a municipality, region or state | Wikidata `P41` (flag image) and `P94` (coat of arms image), which name the Wikimedia Commons file |
| Sports league or organization (UFC, NHL, Premier League) | Iconify: `thesvg-color`, `simple-icons` |
| Sports club crest | The club's own files, or a set the project already holds; no open catalogue covers clubs |
| Colour file-type mark | Iconify: `vscode-icons`, `catppuccin`, `material-icon-theme` |
| AI model, coding agent or MCP mark (Claude, Claude Code, Codex, Copilot, Gemini, Antigravity, Cursor, MCP) | [LobeHub icons](#ai-models-and-agents); svgl's `AI` category for light/dark variants |
| Colour brand logo or wordmark | svgl, including its light/dark variants; then Iconify `thesvg-color` |
| Monochrome brand logo | Iconify: `simple-icons`, `thesvg` |
| Tech or infrastructure logo | Iconify: `logos`, `devicon`, `skill-icons` |
| A mark absent from catalogs | The organization's official brand assets |
| A website's own square mark (a news medium in a source list, a citation chip) | The site's touch or manifest icon, after its robots.txt (see [Site icons](#site-icons)) |
| Custom glyph or spot illustration no catalog has | Generate it with an image model, through a media-generation skill when one is installed (SVG output where the model offers it) |

These are search starting points, not guaranteed coverage or blanket licences.
Check the selected set's licence in its own repository, not only in Iconify's
metadata, and check the brand's usage requirements. Do not invent a logo for a real
organization when an official asset is unavailable, and never generate one.
A generated SVG is a draft, and can come back as a filled shape when a line icon was
asked for: set its `viewBox`, stroke and `currentColor` to the family's grid and compare
it beside a catalog icon at 16–24 px before use.

## Iconify

Search at [Iconify's catalog](https://icon-sets.iconify.design/) or through its
[search API](https://iconify.design/docs/api/search.html). Results use
`prefix:name` identifiers; `prefixes` limits a query to selected sets. Fetch
individual SVGs through `https://api.iconify.design/{prefix}/{name}.svg` (the
identifier remains `prefix:name`).
The public API needs no key; `https://api.iconify.design/collections?prefixes=<sets>`
returns metadata and licences for comma-separated sets.

The public API rate-limits bursts of requests, so for more than a handful of
icons fetch per set, not per icon:
`https://api.iconify.design/<prefix>.json?icons=a,b` returns the named icons' SVG
bodies in one response (a requested alias comes back under `aliases` with its
`parent`, whose body is in `icons`), and
`https://cdn.jsdelivr.net/npm/@iconify-json/<prefix>/icons.json` is the whole set
from another host. A body is the inside of the element: wrap it in `<svg xmlns="http://www.w3.org/2000/svg" viewBox="{left} {top} {width} {height}">`,
each value from the icon when it has one, else from the set, else 0, 0, 16, 16.

The SVG flag sets `circle-flags`, `flagpack` and `flag` use lowercase ISO 3166-1
alpha-2 codes, and a country-name search does not find them (`finland` finds the
name-keyed `tabler-flags:finland` and emoji sets), so build the id
directly: `circle-flags:fi`, `flagpack:fi`; `flag` needs a ratio suffix (`flag:fi-4x3`, `flag:fi-1x1`), and
bare `flag:fi` is a 404. Use SVG flags rather than emoji: Windows' emoji font
has no flag glyphs and shows the letters (`FI`). For a language selector,
language names usually communicate the choice better than national flags.

Use local SVGs or build-time icon data by default. A string identifier passed to
`@iconify/react` can load missing data from the public API at runtime; merely
installing an icon-data package does not make that rendering offline. Pass or
register the data explicitly. See [React usage](https://iconify.design/docs/icon-components/react/)
for the project's chosen integration.

## svgl

Use [svgl's API docs](https://svgl.app/docs/api) to find exact titles, categories
and asset routes. The API base is `https://api.svgl.app` (no key). Its docs ask callers
to cache, and the API answers more than five requests in ten seconds from one IP with
a 429 and a three-minute lockout: the bare base returns the whole catalogue in one
response, which serves many lookups better than one search per logo. It
primarily holds software and brand marks, with some file marks such as `PDF`; use Iconify for flag families and consistent file-type sets.
`?search=` matches titles; a missing title returns "SVG not found". Browse
categories through `/categories` and use each name exactly as listed there
(`/category/AI`; `ai` is not found). Registry names are currently slugified
titles, not asset filenames (`Hugging Face` → `hugging-face`, `Next.js` → `nextjs`,
`shadcn/ui` → `shadcnui`); confirm with `https://svgl.app/r/<name>.json`
before adding. Entries may carry light/dark routes and a separate wordmark.

For a shadcn project, its
[registry guide](https://svgl.app/docs/shadcn-ui) defines the `@svgl` namespace
at `https://svgl.app/r/{name}.json`. Follow the project's package manager and
existing registry configuration. If shadcn is absent, use the raw asset rather
than initializing a component system just to add a logo.

## AI models and agents

LobeHub's `@lobehub/icons-static-svg` (MIT package; the marks stay their owners' trademarks)
holds about 360 AI providers, models, agents and tools, each in up to three files: `<name>.svg`
(`currentColor`), `<name>-color.svg` (not every mark has one) and `<name>-text.svg` (wordmark).
Fetch `https://unpkg.com/@lobehub/icons-static-svg@latest/icons/<name>.svg`; the file names are
listed at `.../icons/?meta`. Names run together: `claudecode`, `geminicli`, `githubcopilot`
(GitHub's) and `copilot` (Microsoft's). Save the file into the project rather than linking
the CDN.

## Crests, coats of arms and many flags

Club crests are trademarks, and no open catalogue holds them: Iconify
and svgl have few or none. Leagues and organizations are another matter (see the table). Take the file from the club's or league's own press or
brand material, or reuse a set the project already holds, and note where each
file came from. Show a crest unaltered and only to identify its team, and bring
its terms to the project's owner before a public release. A missing crest is left
out, never drawn.

For a place's arms or flag, Wikidata is the index and Wikimedia Commons the store:

- Take the list of places from an authority, not from a category page. Statistics
  Finland's classification API lists the current Finnish municipalities:
  `https://data.stat.fi/api/classifications/v2/classifications/kunta_1_<year>0101/classificationItems?content=data&meta=max&lang=fi&format=json`.
- Resolve each place to its Wikidata item through its Wikipedia article
  (`action=query&prop=pageprops&ppprop=wikibase_item`) or `wbsearchentities`, and
  check `P31` (instance of), so that a village, a former municipality or a
  namesake abroad is not taken for the place meant.
- Read `P94` or `P41` from `wbgetentities` (`props=claims`) and skip deprecated
  values. Do not build Commons file names from a pattern such as
  `<Name>.vaakuna.svg`: it misses some places and gives a merged municipality the
  arms it had before the merger.
- Commons `action=query&prop=imageinfo&iiprop=url|extmetadata&iiurlwidth=<px>`
  returns a ready-made thumbnail (`thumburl`) and the file's licence
  (`extmetadata.LicenseShortName`). Check the licence of each file: arms confirmed
  by a public decision are usually public domain, but a redrawn file can be
  CC BY-SA, which needs attribution or leaving out.
- A city's marketing logo is a trademark and no substitute for its arms.

Wikimedia throttles anonymous scripts: send the descriptive `User-Agent` its
[policy](https://foundation.wikimedia.org/wiki/Policy:Wikimedia_Foundation_User-Agent_Policy)
asks for, put up to 50 titles or ids in one request, pause a few seconds between
requests and back off on a 429.

For a table from country names to flags, take the whole flag set in one file (see
Iconify above) and the names from CLDR instead of typing them:
`new Intl.DisplayNames(["fi"], { type: "region" }).of("SE")` gives `Ruotsi`, and
Python's `babel` holds the same data.

When data supplies the names (a team, a place), give a mark only to a name on a
fixed list and only as the kind of thing the data calls it: a short name such as
`Inter` is several clubs, and a wrong crest is worse than none.

## Site icons

A source list or a citation chip shows a website by the icon the site serves browsers.

- Ask the host's robots.txt for your own user agent first (`urllib.robotparser`). When it
  disallows you, fetch nothing from that host, neither directly nor through a favicon
  service or a proxy, which is the same file by another road. Ask the person instead: they
  save the icon in their browser, or tell you to save it in theirs.
- Take the URL the front page names in `<link rel="apple-touch-icon">` (about 180 px) or in
  its web app manifest's `icons` (192–512 px). The bare `/apple-touch-icon.png` is often a
  404, and `/favicon.ico` is 16–32 px and blurs. Some browser extensions rewrite a page's
  icon links (Claude in Chrome marks the tab it drives with its own), so in a browser read
  them from `fetch(location.href)` or the manifest, not from the live DOM.
- Saving in a browser: on the site's own page, draw the icon onto a canvas at the stored
  size and download `canvas.toDataURL("image/webp")`; a cross-origin image needs
  `crossOrigin = "anonymous"` and CORS from its host, or the canvas is tainted. Chrome lets
  a tab start one download by itself and holds later ones for a permission an agent does not
  see, so use a fresh tab per file.
- Wikidata's logo property (`P154`) usually holds a wide wordmark that does not read in a
  small square, so it does not replace the site icon.
- Scale only, keep the content, and note where each file came from. A site icon is a
  trademark: show it only to name the site.

## Without network

Iconify and svgl are online services. Offline, search the installed icon
library (for example `node_modules/lucide-react/dist/esm/icons/`) or any
installed `@iconify-json/<prefix>/icons.json`, and reuse assets already in the
repo. For a missing brand mark, ask for the official file or use a neutral
placeholder; do not draw one.

## Integration gotchas

- Match stroke/fill, optical size and alignment to surrounding UI. Lucide uses
  a 24 px grid and 2 px stroke; Tabler and Hugeicons sit close, Material and
  Carbon read thinner. Colour file-type marks carry their own padding and often
  need one size step up. Mix by role when needed: one family for controls, one
  set for flags, one for file types. Preserve brand colours where appropriate
  rather than tinting every mark.
- Choose the variant for its actual background. Check dark and light surfaces
  if both are supported.
- Inline SVG masks, gradients and clip paths need IDs unique per rendered
  instance, with every reference updated. A brand-name suffix still collides
  when the same logo appears twice.
- Iconify's `simple-icons` set keeps marks whose owners asked for removal as
  `hidden: true` in its set JSON (LinkedIn, for example): they still download but are
  missing from search. Take those from svgl or the brand's own assets.
- An SVG from an open wiki or an unknown site can carry script. Show it through
  `<img>` or rasterise it; inline it only after reading it. Hundreds of small
  colour marks shown at one size are also lighter as rasters at two to three
  times that size (WebP) than as SVGs.
- Put an accessible name on icon-only controls; hide decorative SVGs next to
  equivalent text. A missing icon downloads as `Not found` text (Iconify) or
  an HTML page (svgl), so check that each saved file starts with `<svg`, and
  view the control at its displayed size.
