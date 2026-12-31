<p align="center">
  <img src="profile-assets/tehran.png" width="100%" alt="Pixel art of Tehran at night with a cat beside a terminal and a violet ringed planet above the mountains">
</p>

<h1 align="center">Shervin</h1>

<p align="center">
  I'm a solo developer from Iran working on <a href="https://github.com/Shervin26-null/Novae-Linux"><strong>Novae Linux</strong></a> and other projects.
</p>

<p align="center">
  <a href="https://shervin26-null.github.io/Novae-Website/">Website</a> &nbsp;·&nbsp;
  <a href="https://shervin26-null.github.io/Novae-Website/#features">Desktop tour</a> &nbsp;·&nbsp;
  <a href="https://github.com/Shervin26-null/Novae-Linux/releases">Downloads</a> &nbsp;·&nbsp;
  <a href="https://github.com/Shervin26-null?tab=repositories">Repositories</a>
</p>

## [Novae Linux](https://github.com/Shervin26-null/Novae-Linux)

[![ISO build status](https://github.com/Shervin26-null/Novae-Linux/actions/workflows/build-iso.yml/badge.svg?branch=main)](https://github.com/Shervin26-null/Novae-Linux/actions/workflows/build-iso.yml)
[![Latest Novae release including pre-releases](https://img.shields.io/github/v/release/Shervin26-null/Novae-Linux?include_prereleases=true&label=release&labelColor=241b38&color=c5a4ff)](https://github.com/Shervin26-null/Novae-Linux/releases)
[![Latest Novae Linux commit](https://img.shields.io/github/last-commit/Shervin26-null/Novae-Linux?label=last%20commit&labelColor=241b38&color=89dec9)](https://github.com/Shervin26-null/Novae-Linux/commits/main/)

I develop Novae from my Android phone using Termux. When I push to `main`, GitHub Actions compiles the kernel and builds the bootable ISO.

Novae is a rolling Linux distribution for x86-64 PCs with a custom kernel and KDE Plasma. Calamares installs the same system image you boot from USB, so your desktop themes and terminal settings carry over even offline.

<p align="center">
  <a href="https://shervin26-null.github.io/Novae-Website/#features">
    <img src="profile-assets/terminal.svg" width="100%" alt="Illustrated Novae terminal running fastfetch with linux-novae, KDE Plasma and NovaeDark">
  </a>
</p>

<details>
<summary><strong>Explore the source</strong></summary>

| Component | What I work on |
| --- | --- |
| [Kernel](https://github.com/Shervin26-null/Novae-Linux/tree/main/kernel) | Packaging `linux-novae` with Intel and AMD KVM support, matching headers and firmware |
| [Live ISO](https://github.com/Shervin26-null/Novae-Linux/tree/main/profile) | Archiso profiles, boot presets and the live session |
| [Desktop](https://github.com/Shervin26-null/Novae-Linux/tree/main/themes) | NovaeDark and NovaeLight for Plasma, including panels and window decorations |
| [Terminal](https://github.com/Shervin26-null/Novae-Linux/tree/main/kitty) | Kitty color schemes and a matching [Fastfetch layout](https://github.com/Shervin26-null/Novae-Linux/tree/main/fastfetch) |
| [Build scripts](https://github.com/Shervin26-null/Novae-Linux/tree/main/scripts) | Package checks, compiler caching and ISO assembly |

</details>

<details>
<summary><strong>See the boot menu and desktop wallpaper</strong></summary>

[![Novae Linux GRUB boot menu](https://shervin26-null.github.io/Novae-Website/assets/grub.png)](https://shervin26-null.github.io/Novae-Website/#features)

[![Novae Linux wallpaper with a violet lake and mountains](https://shervin26-null.github.io/Novae-Website/assets/desktop.webp)](https://shervin26-null.github.io/Novae-Website/assets/desktop.webp)

</details>

## [Novae Website](https://github.com/Shervin26-null/Novae-Website)

I built a [desktop preview](https://shervin26-null.github.io/Novae-Website/#features) you can try in your browser. Open **Kitty terminal** and run these commands to see the theme change.

```sh
fastfetch
novae-theme light
novae-theme dark
```

The [download page](https://shervin26-null.github.io/Novae-Website/#download) finds release files on GitHub and checks their SHA-256 hashes locally. Your files stay on your device.

## My toolkit

**Code** &nbsp; `Bash` `Python` `JavaScript` `QML` `HTML` `CSS`

**Linux** &nbsp; `Archiso` `pacman` `mkinitcpio` `GRUB` `Calamares`

**Workflow** &nbsp; `Termux` `Git` `Docker` `GitHub Actions` `ccache`

---

Have an idea for Novae? [Start a discussion](https://github.com/Shervin26-null/Novae-Linux/discussions) or [report a bug](https://github.com/Shervin26-null/Novae-Linux/issues).
