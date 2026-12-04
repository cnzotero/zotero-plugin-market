# Zotero Plugin Market — Most Complete Open-Source In-App Market (Zotero 最全插件市场)

[![Zotero 7–10](https://img.shields.io/badge/Zotero-7--10-CC2936?style=flat-square&logo=zotero&logoColor=white)](https://www.zotero.org)
[![Release](https://img.shields.io/github/v/release/cnzotero/zotero-plugin-market?style=flat-square&color=2563eb)](https://github.com/cnzotero/zotero-plugin-market/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-16a34a?style=flat-square)](LICENSE)
[![Catalog](https://img.shields.io/badge/Catalog-zoterocn.org-0f172a?style=flat-square)](https://zoterocn.org/plugins)

**English** | [简体中文](README_CN.md)

## Introduction

An independent MIT open-source Zotero in-app plugin market maintained by **Zotero Chinese Community ([zoterocn.org](https://zoterocn.org), official standalone hub, not a mirror)** for browsing, searching, verifying, installing, and updating **340+ daily-synced active plugins** directly inside [Zotero 7, 8, 9, and 10](https://www.zotero.org).

## Install

1. Download the latest [`zotero-community.xpi`](https://github.com/cnzotero/zotero-plugin-market/releases/latest/download/zotero-community.xpi).
2. Open Zotero → `Tools` → `Plugins` (or `Add-ons`), click the gear icon → `Install Add-on From File…`, and select the downloaded `.xpi` file.

## Usage

After installation, click the **Plugin Market (插件市场)** button next to the search bar in Zotero's main toolbar to browse, filter by compatibility, and install or update plugins in one click.

## Key Features

- **340+ Active Plugins**: Syncs daily with the open catalog at [zoterocn.org/plugins](https://zoterocn.org/plugins). Outdated plugins inactive for over 2 years are automatically delisted with public reasons.
- **Zotero 7–10 Compatibility Filter**: Shows plugins declaring compatibility with your installed Zotero major version by default (`strict_min_version` / `strict_max_version`).
- **Transparent & Verified Installs**: Displays the exact plugin name, version, GitHub repository (`owner/repo`), and direct `.xpi` URL before every installation or update.
- **Strict Security & Zero Telemetry**: Only installs `.xpi` packages directly from each author's own GitHub repository, verifies the add-on ID before installing, and never reads your library or collects personal data.
- **Fair Directory**: Zero paid placements, zero sponsored pins—every plugin uses the same filtering and sorting rules.

## Related Pages & Discussions

- Community Discussions & Q&A: [GitHub Discussions](https://github.com/cnzotero/zotero-plugin-market/discussions)
- Plugin Market Landing Page: [zoterocn.org/plugin](https://zoterocn.org/plugin)
- Online Plugin Directory: [zoterocn.org/plugins](https://zoterocn.org/plugins)
- Zotero 10 Compatibility List: [zoterocn.org/compat/zotero-10](https://zoterocn.org/compat/zotero-10)
- Community Hub & Guides: [cnzotero/zotero-community](https://github.com/cnzotero/zotero-community)

## Development

```bash
npm test       # Run unit & security verification tests
npm run build  # Build reproducible dist/zotero-community.xpi
```

## License

MIT License — see [LICENSE](LICENSE).
