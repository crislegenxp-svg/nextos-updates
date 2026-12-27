# NextOS updates

Signed packages that NextOS installs by itself. You do not need to download anything here.

- `1.0/x86_64/` is the package index, signed with the key in `RPM-GPG-KEY-nextos`.
- The packages are in [Releases](../../releases). Those named `nextos-*` and `nexty*` are MIT licensed;
  the source of the compiled ones is in the release with the same number in [nextos-sources](https://github.com/crislegenxp-svg/nextos-sources/releases). `serpantinum` is a modified build of
  [Serpantinum](https://github.com/ilyamiro/serpantinum) (AGPL-3.0-or-later); its complete source, with the changes of
  NextOS as a patch, is the `.src.rpm` in the same release.
`nextos-kernel` is the Linux kernel of Ubuntu 26.04 LTS (GPL-2.0), its binaries unmodified. `niri` (GPL-3.0-or-later) and `quickshell` (LGPL-3.0) are modified builds. The source of these three is in the release
with the same number, or the one before it, in [nextos-sources](https://github.com/crislegenxp-svg/nextos-sources/releases).

NextOS is made by Criscode, Cris01 (CrislegenX) and VirtualVentures. It is not affiliated with Fedora or Ubuntu.
