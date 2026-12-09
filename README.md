# Typora Obsidian Callouts

**English** | [简体中文](README_CN_simplised.md)

[![Build and check installers](https://github.com/Ling0727-ai/typora-obsidian-callouts/actions/workflows/build.yml/badge.svg)](https://github.com/Ling0727-ai/typora-obsidian-callouts/actions/workflows/build.yml)
[![npm version](https://img.shields.io/npm/v/%40ling0727-ai%2Ftypora-obsidian-callouts)](https://www.npmjs.com/package/@ling0727-ai/typora-obsidian-callouts)
[![GitHub Release](https://img.shields.io/github/v/release/Ling0727-ai/typora-obsidian-callouts)](https://github.com/Ling0727-ai/typora-obsidian-callouts/releases/latest)

Use Obsidian callouts and image embeds in Typora to migrate existing notes.
Callouts share an academic note style across themes.

```markdown
> [!note] Conditions and units
> Write the note here. The text after [!note] becomes the heading.

> [!theorem] Theorem
> Write the theorem here.
```

This project bundles `obgnail/typora_plugin 1.19.14`, local module patches, custom CSS,
and a cross-platform npm command-line installer. The plugin modules run inside Typora.

## Features

- Transparent callouts with a thin colored border, colored headings, and SVG icons.
- Global CSS through `base.user.css`, plus a dedicated palette for Night.
- Custom titles, academic callout types, and legacy aliases.
- Image embeds such as `![[image.png|C|500]]` and `![[image.svg|500|C]]`.
- Obsidian note links such as `[[Note]]`, `[[folder/Note|display text]]`, and `[[Note#Heading]]`.
- Native Typora Markdown links for newly dropped or pasted images.
- User configuration stored outside the application directory.
- Bundled framework and ZIP dependency, with SHA-256 verification of the framework archive.
- Backups, repeatable installation, uninstall, and repair after Typora updates.
- GitHub Releases containing an npm tarball, platform ZIPs, and checksums.

## Install

### 1. Requirements

Install **Node.js 20+ and npm**, save your notes, and quit Typora.
Run the following commands in a terminal as your normal user.
The npm installer does not require Python.
Windows and Linux use the same commands. macOS is experimental and requires an existing
compatible WKWebView bridge; see [platform notes](#platform-notes-and-custom-paths).

### 2. Install the tool and plugin

```sh
npm install -g @ling0727-ai/typora-obsidian-callouts@latest
typora-obsidian-callouts install
```

The npm command downloads and installs the management tool. The second command installs the
plugin and styles into Typora. The package bundles the framework and extraction dependency,
so writing the plugin files does not need additional downloads.

The public package is hosted on **npmjs.org**. Installing it does not require an npm account,
GitHub token, or registry login. GitHub Packages remains an optional authenticated mirror;
see [mirror details](docs/github-packages.md) (Chinese).

### 3. Restart Typora

Reopen Typora and try the callout or image syntax below. The repository and platform ZIPs
also include [callout examples](examples/callouts.md) and [image examples](examples/images.md).
Continue using your usual GitHub, Newsprint, Night, or other theme.
The styles load globally; there is no separate Obsidian theme to select.
Enable GitHub-style alerts in Typora preferences to use its native alert types.

## Migrate from an older installation

If you previously configured this scope to use GitHub Packages, remove that mapping before
installing from npmjs.org:

```sh
npm config delete @ling0727-ai:registry
```

If you previously installed the unscoped 0.2.2 CLI, remove that CLI before installing the new
scoped package to avoid a command-name conflict:

```sh
npm uninstall -g typora-obsidian-callouts
```

This npm uninstall does not remove the plugin files already installed in Typora.

Then install the scoped package and apply it to your existing Typora installation:

```sh
npm install -g @ling0727-ai/typora-obsidian-callouts@latest
typora-obsidian-callouts update
```

This also applies to installations made with the older PowerShell or shell scripts.
Save your notes and quit Typora before updating, then restart it afterward.

## Other installation options

### Install from a GitHub Release

Install the same package directly from a public GitHub Release; no registry login is needed:

```sh
npm install -g https://github.com/Ling0727-ai/typora-obsidian-callouts/releases/latest/download/typora-obsidian-callouts.tgz
typora-obsidian-callouts install
```

### Development builds and local packages

Every successful `main` build updates the [dev prerelease](https://github.com/Ling0727-ai/typora-obsidian-callouts/releases/tag/dev).
Use this command to try a development build before its next stable release:

```sh
npm install -g https://github.com/Ling0727-ai/typora-obsidian-callouts/releases/download/dev/typora-obsidian-callouts.tgz
typora-obsidian-callouts install
```

You can also download `typora-obsidian-callouts.tgz` and its `.sha256` file from
[Releases](https://github.com/Ling0727-ai/typora-obsidian-callouts/releases), then install the local file:

```sh
npm install -g ./typora-obsidian-callouts.tgz
typora-obsidian-callouts install
```

## Platform notes and custom paths

| Platform | Installation behavior |
| --- | --- |
| Windows | Same npm commands; administrator authorization is requested for protected application files only |
| Linux | Same npm commands; only application-file writes use `sudo` when needed. Run the CLI as your normal user |
| macOS | Experimental; requires an existing compatible WKWebView bridge. Only Callouts are enabled by default |

For a custom installation, specify the Typora directory or the resources directory containing `window.html`:

```sh
typora-obsidian-callouts install --typora-path "D:/Apps/Typora"
typora-obsidian-callouts install --typora-path /opt/typora
```

macOS requires a separately installed compatible bridge; see [platform details](docs/platforms.md)
(Chinese) and the community [Typora-plugin-on-Mac](https://github.com/bfyes/Typora-plugin-on-Mac) project.
Once it is installed:

```sh
typora-obsidian-callouts install --typora-path /Applications/Typora.app
```

Add `--enable-images` to try experimental macOS image support. A passing CI build does not
establish compatibility with the actual macOS Typora application.
AppImage, Flatpak, and Snap installations are not automatically unpacked or modified.

Night has a dedicated dark palette. To use it with another dark theme, supply the theme CSS
filename without `.css`:

```sh
typora-obsidian-callouts install --dark-theme my-dark-theme
```

Keep `ThemeDir` and `DarkTheme` unchanged for an existing installation. Run `uninstall` before
changing these targets. Use `typora-obsidian-callouts --help` to see all options.

## Image migration

```markdown
![[image.png|C|500]]
![[image.svg|500|R]]
![[attachments/image.jpg|L|320]]
```

`C`, `R`, and `L` mean center, right, and left. The number sets the width in pixels;
alignment and width can appear in either order. The adapter preserves the original embed syntax
and looks for images relative to the current note or within the Obsidian vault.

New images dropped or pasted into Typora use its native `![description](path)` workflow.
Configure image copying and relative paths in Typora's image preferences.
See [image migration details](docs/images.md) (Chinese) for lookup rules and limitations.

## Callout types

| Type | Purpose |
| --- | --- |
| `definition` | Definition |
| `theorem` | Theorem |
| `corollary` | Corollary |
| `proof` | Proof |
| `example` | Worked example |
| `method` | Method |
| `note` | Note |
| `info` | Information |
| `tip` | Tip |
| `warning` | Warning |
| `important` | Important point |
| `summary` | Summary |
| `flowchart` | Process explanation |

Legacy aliases `notes`, `importent`, and `definitiion` are supported.
`flowchart` is a semantic callout type; it does not render a diagram.

## Compatibility

- Developed with Windows Typora 1.14.15; other versions require confirmation.
- Known `appsrc/window/frame.js` and older `app/window/frame.js` layouts are supported;
  unknown layouts are rejected. macOS reuses an existing compatible bridge.
- `[!type] Your title` supports custom headings; an omitted heading falls back to the type name.
  Body text keeps its normal weight and color. Editing the first line reveals its Markdown source.
  Inline math heading colors are handled; more complex formatting may need further adaptation.
- `[!type]-` hides content with hover preview; `[!type]+` remains expanded.
  The bundled upstream module does not provide full Obsidian fold-arrow interaction.
- HTML/PDF export uses upstream hooks. Real-document export has not been fully verified;
  `html-plain` is outside the upstream Callouts module's supported export modes.
- Third-party themes may need CSS adjustments. Automatic dark colors are configured for Night.
- CI checks isolated installation, packaging, and Callout DOM rendering. It does not launch actual Typora.

## Update, repair, and uninstall

To update from npmjs.org, fetch the latest tool and apply the new files:

```sh
npm install -g @ling0727-ai/typora-obsidian-callouts@latest
typora-obsidian-callouts update
```

If you installed from a Release tarball, rerun its npm installation command to fetch the new
tool, then run `typora-obsidian-callouts update`.

Existing framework files are reused while this project's modules and styles are updated.

### Restore the plugin after a Typora update

A Typora update can replace application files and remove the plugin loader or `plugin`
directory. If callouts or Obsidian images stop rendering immediately after an update:

1. Save your notes and fully quit Typora.
2. Run the following command as your normal user to restore the loader and module files:

```sh
typora-obsidian-callouts repair
```

3. Reopen Typora and check an existing callout or image embed.

If the plugin still does not load, quit Typora again, fetch the latest installer, and reapply
the plugin, styles, and settings:

```sh
npm install -g @ling0727-ai/typora-obsidian-callouts@latest
typora-obsidian-callouts update
```

Then reopen Typora. Updating the npm package alone does not repair the files inside Typora.
For installations made from a Release tarball, fetch its latest package instead, then run
the same `update` command.

If Typora moved to another directory, pass its current path:

```sh
typora-obsidian-callouts repair --typora-path "D:/Apps/Typora"
```

When running `update`, reuse any original `--theme-dir`, `--user-config-dir`, and
`--dark-theme` options. Windows may request administrator authorization for application
files; on Linux, only that step uses `sudo`. On macOS, restore the compatible WKWebView
bridge first if the Typora update removed it.
If the installer rejects the new application layout, retain the error message and report
your Typora version in a [GitHub issue](https://github.com/Ling0727-ai/typora-obsidian-callouts/issues).

### Uninstall

To remove managed styles and restore module switches when settings are unchanged, then remove the CLI:

```sh
typora-obsidian-callouts uninstall
npm uninstall -g @ling0727-ai/typora-obsidian-callouts
```

Edited plugin settings are retained with instructions for disabling the modules manually.
Shared framework files, module files, assets, and backups remain available for other plugins.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| npm requests GitHub authentication or cannot find the package | If this scope previously used GitHub Packages, run `npm config delete @ling0727-ai:registry` and repeat the npm install command |
| `typora-obsidian-callouts` is not found | Reopen your terminal and make sure npm's global executable directory is on `PATH` |
| npm updated successfully, but Typora still uses the old plugin | Quit Typora, run `typora-obsidian-callouts update`, then reopen Typora |
| The plugin stops working after a Typora update | Quit Typora and run `typora-obsidian-callouts repair`; see [recovery steps](#restore-the-plugin-after-a-typora-update) if it still fails |
| The installer cannot find Typora | Pass the installation directory with `--typora-path`; see the examples above |
| Obsidian is absent from the theme list | Keep your current theme. This project loads through user CSS and plugin modules |

Use `typora-obsidian-callouts --version` to check the installed tool version and
`typora-obsidian-callouts --help` for the available options.

## Configuration

| Platform | Default theme directory |
| --- | --- |
| Windows | `%APPDATA%\Typora\themes` |
| Linux | `${XDG_CONFIG_HOME:-$HOME/.config}/Typora/themes` |
| macOS | `~/Library/Application Support/abnerworks.Typora/themes` |

Styles live in the theme directory's `obsidian-callouts/` folder.
`base.user.css` loads global styles; `night.user.css` loads the Night palette.
On all platforms, settings use `~/.config/typora_plugin/settings.user.toml` and installation
records/backups use `~/.config/typora_plugin/obsidian-callouts/`.

## CI and packaging

[GitHub Actions](https://github.com/Ling0727-ai/typora-obsidian-callouts/actions/workflows/build.yml)
checks installation, packaging, and Callout DOM rendering on Windows, Linux, and macOS.
These checks use isolated files and headless Chromium; they do not launch actual Typora.

| Build source | Published output |
| --- | --- |
| Pull request | CI checks and downloadable Actions artifacts |
| Successful `main` build | Updated `dev` prerelease with the npm tarball, platform ZIPs, and SHA-256 files |
| Matching `v*` version tag | Stable GitHub Release, public npmjs package tagged `latest`, and GitHub Packages mirror |

npm publication uses Trusted Publishing (OIDC) with `id-token: write`; it needs a matching
trusted publisher on npmjs.com and no long-lived npm token.
See [npm publishing setup](docs/npm-publishing.md) (Chinese).
A separate mirror job publishes to GitHub Packages with `GITHUB_TOKEN` and `packages: write`.
After publishing, the npm job waits for registry propagation and checks the public version,
`latest` tag, and tarball integrity. Development builds stay in the `dev` Release.

To build the npm package locally:

```sh
npm ci
npm run pack:release
```

Output: `dist/typora-obsidian-callouts.tgz` and its `.sha256` file.
The older platform packaging scripts remain available for manual installations; see
[platform details](docs/platforms.md) (Chinese).

## License

MIT. See [third-party notices](THIRD_PARTY_NOTICES.md) for upstream attribution and licenses.
