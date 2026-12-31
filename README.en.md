<div align="center">

<a href="https://github.com/oviron/lumen-webos"><img src="https://raw.githubusercontent.com/oviron/oviron/main/brand/banner-lumen-webos.jpg" alt="Lumen: a calm home screen for rooted LG TVs" width="100%"></a>

[Русский](README.md) · **English**

<p>
  <a href="https://github.com/oviron/lumen-webos/releases/latest"><img src="https://img.shields.io/github/v/release/oviron/lumen-webos?style=flat-square&color=FFB45A" alt="Release"></a>
  <a href="https://github.com/oviron/lumen-webos/actions/workflows/release.yml"><img src="https://img.shields.io/github/actions/workflow/status/oviron/lumen-webos/release.yml?style=flat-square&label=build" alt="Build"></a>
  <img src="https://img.shields.io/badge/webOS_6%2B-root-162B3D?style=flat-square" alt="webOS 6 or newer, root required">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2B6CB0?style=flat-square" alt="License: MIT"></a>
</p>

</div>

# Lumen: Russian build

A fork of [ammar027/lumen-webos](https://github.com/ammar027/lumen-webos), a home screen for rooted LG webOS TVs. Lumen replaces the LG home screen with a dock of apps, inputs, a clock, wallpapers, a control center and screensavers. This build starts in Russian. The other languages of Lumen, English included, stay available in **Settings**.

**Status:** maintained fork. The Russian translation is already merged into the original Lumen. This build also has scrolling long labels and faster remote navigation, which are [proposed upstream](https://github.com/ammar027/lumen-webos/pulls?q=is%3Apr+author%3Aoviron). If you do not need Russian by default, take the [original Lumen](https://github.com/ammar027/lumen-webos/releases/latest).

![Home screen: date and weather top left, a dock of apps at the bottom](docs/screenshots/home.jpg)

The screenshot comes from the original Lumen. The public build has no logos of third-party apps: apps without an icon get a plain tile.

## Requirements

webOS 6 or newer (Chromium 79+), root and the [Homebrew Channel](https://www.webosbrew.org/).

## Install

Add this repository in the settings of the Homebrew Channel, then install Lumen from its app list:

```
https://raw.githubusercontent.com/oviron/lumen-webos/hbc-repo/stable/apps.json
```

Or download the `.ipk` from [Releases](https://github.com/oviron/lumen-webos/releases/latest) and install it with [Dev Manager](https://github.com/webosbrew/dev-manager-desktop) or the webOS CLI:

```sh
ares-install --device lgtv com.ammar027.lumen_*_all.ipk
```

The app ID is the same as in the original Lumen (`com.ammar027.lumen`), so the two builds replace each other. Do not install Developer Mode on a rooted TV. Installing Lumen does not make it the default home screen: see [Native Home selection](docs/native-home.md) and [the redirect method](docs/tv-experience.md).

## Update and uninstall

Install a new version over the old one; settings are kept. If you made Lumen the default home screen, [restore LG Home](docs/native-home.md) before you remove it. If you installed the Home button redirect, delete `/var/lib/webosbrew/init.d/60-homehook` and stop `watch.sh`. Then remove the app on the TV, or run:

```sh
ares-install --device lgtv --remove com.ammar027.lumen
```

## Build

You need Node 22.13+ with npm, Python 3.9+, git, rsync and curl. The steps are in the [Russian README](README.md#сборка-и-перевод) and in [REBUILD.md](REBUILD.md).

## License and credits

[MIT](LICENSE), [third-party notices](THIRD_PARTY_NOTICES.md). Based on [Lumen by ammar027](https://github.com/ammar027/lumen-webos) and [webos-launcher by partridgeworks](https://github.com/partridgeworks/webos-launcher), with ideas and code from [xcv58](https://github.com/xcv58) and [Sam Renfrew](https://github.com/samrenfrew/lumen-webos). Not affiliated with LG, Apple or app developers.
