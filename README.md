# Vampiric Icons for Blood

[Browse the icons](https://vampiric.dev/icons/) and use the slug without the `vi-` prefix. Includes 15,303 still images and 29 motion variants from Vampiric Icons 1.5.8.

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. The catalog is embedded at build time. There are no assets to copy.

In a generated HTML app with a CLI that lists `icons` in `vamp docs extensions`, run

```sh
vamp add icons
```

This creates an editable helper in `app/pages/vamp_icons.blood`. Use it in a view that returns `html.Html`.

```blood
extension_icon("bat")
extension_icon("night-search", alt: "Search", size: 18)
extension_icon("vampiric-web", alt: "Vampiric Web", motion: true)
```

With an older CLI or a standalone Blood 0.0.24 package, run `blood pkg add github:VampiricHQ/vamp_icons@v0.0.1` and call `vamp_icons.icon("bat")` directly with the same options.

The default is a decorative 24px image. Leave alt empty beside visible text. Give icon-only controls an accessible name. Missing motion falls back to the still image. Unknown slugs return empty HTML.

The compiled app includes the catalog. Each rendered img contains only its selected SVG as a data URL. No network or filesystem capabilities are needed. If you enforce a Content Security Policy, allow `data:` for images. Include [NOTICES.txt](NOTICES.txt) when redistributing the artwork.

## Rebuild the catalog

Extract [the original release](https://github.com/VampiricHQ/vampiric.dev/blob/9e519b61d85d59e55dfb77825a3b23c0a7e01828/brand/library/releases/vampiric-icons-1.5.8.tgz) into `source/` with the top-level package directory stripped. Verify the archive SHA-256 is `1ac5748a7ef2f8dbced058a5cfeccd4bf9450940d687fc51eb4957a33af92115`. Run `blood run` inside `tools/` and copy `source/NOTICES.txt` into the root. Run `blood check`, `blood lint` and `blood test` at the root.
