<div align="center">
  <img src="res/moon.png" width="76" alt="luatools-moon">
  <h1>luatools-moon</h1>
  <p>
    <a href="https://github.com/anmol210202/luatools-moon/releases/latest"><img src="https://img.shields.io/github/v/release/anmol210202/luatools-moon?style=flat-square&amp;label=version&amp;color=2563eb" alt="version"></a>
    <a href="https://github.com/anmol210202/luatools-moon/releases/latest"><img src="https://img.shields.io/badge/platform-Linux%20(x86__64)-2ECF5F?style=flat-square&amp;logo=linux&amp;logoColor=white" alt="platform"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-64748b?style=flat-square" alt="license"></a>
  </p>
</div>

Linux port of `ltsteamplugin`, built for [slsteam-moon](https://github.com/anmol210202/slsteam-moon) and [Lumen](https://github.com/anmol210202/lumen). It integrates directly into Steam on Linux to fetch and manage manifest packs natively.

Community-maintained fork of
[swwayps/luatools-moon](https://github.com/swwayps/luatools-moon). It installs a
forked, Dec 2026-compatible slsteam-moon backend, fork Lumen, and a LuaTools
plugin release that self-updates from this fork's GitHub releases.

## Install

Set up the patched slsteam-moon, Lumen, and the LuaTools plugin automatically
with a single command:

```bash
curl -fsSL https://raw.githubusercontent.com/anmol210202/luatools-moon/main/install.sh | bash
```

> **Requirements:** Linux x86_64 and **native Steam** installed from your package manager. Flatpak and Snap Steam are not supported.
>
> **Upstream themes branch:** the upstream
> [`millennium` branch](https://github.com/swwayps/luatools-moon/tree/millennium)
> is not mirrored here.

This fork ships the December 2026 Steam Linux client fixes, including updated
x86_64 pattern locators, runtime StringXref/RTTI resolution, signed
target-only `model-validated` catalog entries, authoritative PICS pair serving,
and the `AppLicensesChanged_t` ownership refresh for added library games. It
also carries upstream v3.2 fixes for the plugin selector, SteamOS/gamemode
launcher detection, sharded appinfo cache live reload, and Lumen/SteamUI
compatibility.

The installer resolves slsteam-moon, LuaTools, and Lumen directly from
`anmol210202`'s GitHub releases without falling back to upstream's jsDelivr
manifest. CloudRedirect remains optional and comes from its upstream
`swwayps/cloudredirect-moon` releases.

## Uninstall

Want to remove everything? Run:

```bash
curl -fsSL https://raw.githubusercontent.com/anmol210202/luatools-moon/main/uninstall.sh | bash
```

## Credits

Upstream:

- [piqseu](https://github.com/piqseu/ltsteamplugin) — the `ltsteamplugin` release line this fork tracks. Originally by [madoiscool](https://github.com/madoiscool/ltsteamplugin).

Reference material:

- [StarWarsK & geovanygrdt](https://github.com/Star123451/LuaToolsLinux) — prior Linux port.
- [Millennium](https://github.com/SteamClientHomebrew/Millennium) — Steam client theming and plugin format reference.
- [CloudRedirect](https://github.com/crghofficial/cloudredirect) by Selectively11 — optional cloud save redirection.

## Support

Open an issue in this fork: https://github.com/anmol210202/luatools-moon/issues

Upstream project: https://github.com/swwayps/luatools-moon
