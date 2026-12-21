# Backlink Cache

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/mnaoumov) [![GitHub release](https://img.shields.io/github/v/release/mnaoumov/obsidian-backlink-cache)](https://github.com/mnaoumov/obsidian-backlink-cache/releases) [![Obsidian downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fobsidianmd%2Fobsidian-releases%2Fmaster%2Fcommunity-plugin-stats.json&query=%24%5B%27backlink-cache%27%5D.downloads&label=Obsidian%20downloads)](https://community.obsidian.md/plugins/backlink-cache) [![Minimum Obsidian version](https://img.shields.io/github/manifest-json/minAppVersion/mnaoumov/obsidian-backlink-cache?label=Obsidian)](https://github.com/mnaoumov/obsidian-backlink-cache/blob/main/manifest.json) [![Coverage: 100%](https://img.shields.io/badge/coverage-100%25-brightgreen)](https://github.com/mnaoumov/obsidian-backlink-cache)

Deprecated: install [Advanced Metadata Cache](https://community.obsidian.md/plugins/advanced-metadata-cache) instead. Points to it and does nothing else.

> [!WARNING]
> **`Backlink Cache` no longer does anything but point to its successor.** Install [Advanced Metadata Cache](https://community.obsidian.md/plugins/advanced-metadata-cache) instead: it carries the backlink cache this plugin used to keep, and more. Once it is enabled, uninstall `Backlink Cache`.

This plugin used to keep a backlink index for [Obsidian](https://obsidian.md/), so that `app.metadataCache.getBacklinksForFile()` answered without rescanning the vault. That cache now lives in [Advanced Metadata Cache](https://community.obsidian.md/plugins/advanced-metadata-cache), and since version 3.0.0 every part of it is gone from here.

<!-- markdownlint-disable MD033 -->

<a href="https://github.com/mnaoumov/obsidian-backlink-cache/blob/HEAD/images/screenshots/screenshot-desktop-1.png"><img src="images/screenshots/screenshot-desktop-1.png" alt="Points you to its successor" width="600"></a>

<details>
<summary>More screenshots</summary>

<a href="https://github.com/mnaoumov/obsidian-backlink-cache/blob/HEAD/images/screenshots/screenshot-desktop-2.png"><img src="images/screenshots/screenshot-desktop-2.png" alt="Once the successor is enabled, asks to be removed" width="600"></a>

</details>

<!-- markdownlint-enable MD033 -->

## Demo vault

**The documentation is an interactive demo vault.** Its one feature note explains both notices and lets you bring the suggestion back.

**[Start reading here](<./demo-vault/00 Start.md>)** — it is plain markdown, so it works on `GitHub` with nothing installed.

A copy of the vault ships with every release. You can access it via any of the following:

1. Downloading `backlink-cache-demo-vault.zip` from the [Releases](https://github.com/mnaoumov/obsidian-backlink-cache/releases). It unzips into a single `backlink-cache-demo-vault-<version>` folder.
2. Browsing its source in [`demo-vault/`](./demo-vault/README.md) in this repository.

## What it does

- **It suggests installing `Advanced Metadata Cache`** while that plugin is not enabled, with a notice on load and a banner in its settings. [01 Successor suggestion](<./demo-vault/01 Successor suggestion.md>)
- **It asks to be removed** once `Advanced Metadata Cache` is enabled, with one button: uninstall `Backlink Cache`. [01 Successor suggestion](<./demo-vault/01 Successor suggestion.md>)

Nothing else. It no longer patches `getBacklinksForFile()`, indexes canvases, or registers any command.

## See also

[My other Obsidian resources](https://mnaoumov.dev/obsidian/)

| Plugin | Features | How `Backlink Cache` differs |
| --- | --- | --- |
| [`Advanced Metadata Cache`](https://community.obsidian.md/plugins/advanced-metadata-cache) (my plugin) | Backlink index; names, titles, headings, properties, unlinked mentions and more | Superseded by `Advanced Metadata Cache`: its backlink index moved there; only suggests installing it and removing this plugin |

Last searched for similar plugins on 2026-11-27.

## Installation

Do not install this plugin: install [Advanced Metadata Cache](https://community.obsidian.md/plugins/advanced-metadata-cache) from the official Community Plugins repository instead.

## Debugging

By default, debug messages for this plugin (id: `backlink-cache`) are hidden.

If you need to enable them, refer to the [documentation](https://mnaoumov.dev/obsidian-lib/guides/debugging/).

## Changelog

All notable changes to this project will be documented in the [CHANGELOG](./CHANGELOG.md).

## Contributing

Contributions are welcome — see [CONTRIBUTING](./CONTRIBUTING.md) to get set up.

## Support

<!-- markdownlint-disable MD033 -->

<a href="https://www.buymeacoffee.com/mnaoumov" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="60" width="217"></a>

<!-- markdownlint-enable MD033 -->

### Filing an issue (for AI agents and humans)

Open issues through the [issue forms](https://github.com/mnaoumov/obsidian-backlink-cache/issues/new/choose), not as blank issues.

Filing from the CLI or the API (`gh issue create --body`, or an AI agent filing for you) skips the form, and `gh issue create --template` cannot load an issue form. In that case, open the matching form in [`.github/ISSUE_TEMPLATE/`](https://github.com/mnaoumov/obsidian-backlink-cache/tree/HEAD/.github/ISSUE_TEMPLATE), copy every field as a `### <label>` heading in the form's order, and fill in each one. Always state the plugin version, the Obsidian version and your operating system.

## License

© [Michael Naumov](https://github.com/mnaoumov/)
