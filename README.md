# oi-upstream: OpenIndiana packages meant for oi-userland and illumos

Packages and fixes I made for OpenIndiana Hipster that are not tied to a
particular machine and that I intend to offer upstream (oi-userland pull
requests, illumos-gate issues). Every piece is an IPS package built from an
**oi-userland component**: the pristine upstream release (pinned by
sha256), a `patches/` directory, a package manifest (`.p5m`) and a license
file. The repository holds no binaries.

The GNOME desktop is in
[GNOME_3_for_OpenIndiana](https://github.com/isoriano1968/GNOME_3_for_OpenIndiana);
the Mac drivers are in `oi-mac`; the AMIX cross development packages in
`oi-amix`.

## What is here

| Area | Packages | Directory |
|---|---|---|
| Editor | `editor/vscodium-server`, `editor/code-oss-server`, `developer/pnpm`; the open-remote-ssh SunOS port | `packages/editor`, `packages/developer/pnpm`, `ports/open-remote-ssh` |
| 3D | `image/editor/blender` 5.2.4 with `library/onetbb`, `library/openimageio`, `library/c++/robin-map` | `packages/image`, `packages/library` |
| Emulation | `emulators/fs-uae`, `emulators/fs-uae-launcher` | `packages/encumbered` |
| Games | `games/ioquake3`, `games/iortcw` (engines only, no game data), `archiver/innoextract` | `packages/games`, `packages/archiver` |
| Music | `audio/pt2-clone`, `media/mikmod` | `packages/multimedia` |
| Sound | `library/audio/pulseaudio` with OSS device, port, card and HDMI/DP name fixes | `packages/desktop/pulseaudio` |
| Removable drives | `system/file-system/fstyp-ntfs`, `system/file-system/ntfsprogs`, `system/hal/probe-storage-gpt`, `system/hal/storage-fuse`, `system/hal/removable-media-policy`; HAL patches for illumos-gate | `packages/sysutils`, `ports/hal-*` |
| Desktop plumbing | `service/gnome/desktop-cache` (schema overrides), `system/vt-hotkeys` (Ctrl-Alt-Fn consoles) | `packages/desktop/desktop-cache`, `packages/system/vt-hotkeys` |
| Graphics tools | `developer/graphics/glslbench` | `packages/developer/glslbench` |

PulseAudio, desktop-cache and the removable-drive packages are also part of
GNOME_3_for_OpenIndiana, where the desktop uses them; they are here as
well because they are useful without GNOME and go to oi-userland on their
own.

`notes/` holds the engineering logs (VS Code/VSCodium on OpenIndiana,
FS-UAE and Mac Sensors oi-userland pull requests, Quake III/RtCW,
pt2-clone, removable media).

## Build

On an OpenIndiana Hipster 2026.10 (or later) build machine:

```bash
pfexec pkg install build-essential
git clone https://github.com/OpenIndiana/oi-userland.git ~/src/oi-userland
pkgrepo create ~/oi-repo && pkgrepo add-publisher -s ~/oi-repo oi-gnome
cp -r packages/<category>/<name> ~/src/oi-userland/components/<category>/
cd ~/src/oi-userland/components/<category>/<name>
gmake env-prep          # build dependencies from openindiana.org
gmake WS_REPO=$HOME/oi-repo PUBLISHER=oi-gnome publish
```

`gmake` downloads each upstream archive and refuses it unless its sha256
matches `COMPONENT_ARCHIVE_HASH`; it builds as an ordinary user. From
another machine, `OI_HOST=user@buildhost tools/oi-pipeline.sh -s build,publish <category/name>`
does the same over ssh. The HAL patches under `ports/hal-*` build
OpenIndiana's `service/hal` from the illumos-gate snapshot their Makefile
names (`gmake publish REPO=$HOME/oi-repo`).

## Install, and how to go back

Install into a new boot environment:

```bash
pfexec pkg set-publisher -g file://$HOME/oi-repo oi-gnome
pfexec beadm create extra && pfexec beadm mount extra /mnt
pfexec pkg -R /mnt install image/editor/blender games/ioquake3
pfexec beadm umount extra && pfexec beadm activate extra
```

Packages that replace an OpenIndiana package locked by the incorporation
(for example `library/audio/pulseaudio`, `system/file-system/ntfsprogs`)
need `pfexec pkg -R /mnt change-facet facet.version-lock.<fmri>=false`
first.

**To go back:** `pfexec beadm activate <previous BE>` and reboot; the old
boot environment is unchanged. Applications without system parts can also
be removed in place with `pfexec pkg uninstall <fmri>`.

## Security

- **The sources can be checked:** pinned archives, readable patches with
  headers that give origin and reason.
- **VSCodium/Code - OSS servers** listen on 127.0.0.1 only and require a
  connection token that only the user can read; reach them from another
  machine through an ssh tunnel.
- **FS-UAE's slirp port forwarding** binds to 127.0.0.1.
- **Removable media:** the D-Bus policy lets group `staff` call HAL's Mount
  and Unmount; HAL still checks the RBAC authorization
  `solaris.device.mount.removable`. NTFS drives mount with `nosuid`.
- **vt-hotkeys** enables text logins on vt2..vt6 (as on a console); leave
  it out if you do not want them.
- **No setuid files and no new users** come from these packages.
- Please report a problem as a GitHub issue; for a security problem, open
  an issue asking for a private contact first.

## Private files

Files whose name contains `.local` (for example `notes/hosts.local.md`)
are private and never published; `.gitignore` excludes them.

## License

Each component is under its upstream license (see its `.license` file);
the build recipes follow oi-userland (CDDL).

Iggi
