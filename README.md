# 🌕 luatools-moon

Community-maintained fork of
[swwayps/luatools-moon](https://github.com/swwayps/luatools-moon). It installs a
forked, Dec 2026-compatible [slsteam-moon](https://github.com/anmol210202/slsteam-moon)
backend and a LuaTools plugin release that self-updates from this fork's GitHub
releases.

## Install

Set up the patched slsteam-moon, Lumen and the LuaTools plugin automatically
with a single command:

```bash
curl -fsSL https://raw.githubusercontent.com/anmol210202/luatools-moon/main/install.sh | bash
```

> **Requirements:** Linux x86_64 and **native Steam** installed from your package
> manager. Flatpak and Snap Steam are not supported.
>
> **Upstream themes branch:** the upstream
> [`millennium` branch](https://github.com/swwayps/luatools-moon/tree/millennium)
> is not mirrored here.

---

Linux port of the `ltsteamplugin` plugin, built for the slsteam-moon project. It
serves as an integration layer that fetches manifest packs and installs them for
slsteam-moon to consume natively on Linux.

This fork ships the December 2026 Steam Linux client fix: updated x86_64
pattern locators (`CUser::CheckAppOwnership`, `CUser::PostCallback`, plus drifted
optional locators and decoder offsets) and support for signed target-only
`model-validated` catalog entries. The installer resolves the backend and plugin
from `anmol210202`'s GitHub releases directly; Lumen and CloudRedirect continue
to come from upstream `swwayps` repositories.

## Credits

Upstream:

- [piqseu](https://github.com/piqseu/ltsteamplugin) — the `ltsteamplugin`
  release line this fork tracks. Originally by
  [madoiscool](https://github.com/madoiscool/ltsteamplugin).

Reference material:

- [StarWarsK & geovanygrdt](https://github.com/Star123451/LuaToolsLinux) —
  prior Linux port.
- [Millennium](https://github.com/SteamClientHomebrew/Millennium) —
  Steam client modding framework.
- [CloudRedirect](https://github.com/Selectively11/CloudRedirect) by
  Selectively11 — optional cloud saves for unowned games.

## Support

Open an issue in this fork:
https://github.com/anmol210202/luatools-moon/issues

Upstream project: https://github.com/swwayps/luatools-moon

## Uninstall

Want to remove everything? Run:

```bash
curl -fsSL https://raw.githubusercontent.com/anmol210202/luatools-moon/main/uninstall.sh | bash
```
