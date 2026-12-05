# maze-hardening

Maze Linux's **kernel & network hardening defaults**, extracted from the ISO's
`airootfs` overlay into a pacman package.

The guiding rule: settings must raise the security posture **without breaking
normal desktop use** — including VPNs (WireGuard/Mullvad), Tor and containers.
Anything that would override the user's own network choices is deliberately left
out.

## What's inside

| Path | Contents |
| ---- | -------- |
| `etc/sysctl.d/99-maze-hardening.conf` | Kernel & network hardening sysctls |
| `etc/systemd/resolved.conf.d/zz-maze-privacy.conf` | `MulticastDNS=no`, `LLMNR=no` — no hostname announcements on the LAN |
| `etc/sudoers.d/00-maze-wheel` | `%wheel ALL=(ALL:ALL) ALL` — wheel may use sudo, **with** a password |
| `etc/ssh/sshd_config.d/00-maze-hardening.conf` | sshd defaults (sshd itself is disabled on installed systems) |
| `etc/audit/rules.d/maze.rules` | Baseline auditd rules: identity, sudoers, time, kernel modules, network config — for both the 64- and 32-bit syscall ABI |
| `etc/systemd/zram-generator.conf` | zstd-compressed zram swap, sized 1:1 with RAM |
| `etc/systemd/oomd.conf.d/`, `system/-.slice.d/`, `system/user@.service.d/` | systemd-oomd thresholds: kill the heaviest app instead of freezing |
| `usr/lib/modprobe.d/10-maze-broadcom-wl.conf` + `usr/lib/udev/rules.d/80-maze-broadcom-wl.rules` | Broadcom `wl` is loaded only when a Broadcom network controller exists |
| `usr/lib/systemd/system-preset/80-maze-network.preset` | NetworkManager is the only network manager (systemd-networkd stays off) |

Highlights of the sysctl profile:

- **Kernel:** hide kernel pointers (`kptr_restrict=2`), root-only `dmesg`,
  YAMA `ptrace_scope=1`, disable unprivileged eBPF + harden the JIT, disable
  runtime `kexec`, no unprivileged `perf`, `userfaultfd` or `io_uring`, no
  TIOCSTI, SysRq limited to SAK + sync/remount/reboot (`180`), no TTY
  line-discipline autoload.
- **Filesystem:** no setuid core dumps, hardlink/symlink/FIFO/regular-file
  protections in world-writable dirs.
- **Network:** reverse-path filtering in **loose mode** (anti-spoofing that
  still tolerates VPN/container asymmetric routing), SYN cookies, RFC 1337,
  ignore ICMP redirects, reject source-routed packets, smurf-attack mitigation,
  log martians, IPv6 privacy addresses.

Every file in `/etc` is marked `backup`, so pacman preserves your local edits
across upgrades (new versions land as `.pacnew`).

## Ready out of the box

The `.install` scriptlet, on install and upgrade:

- runs `sysctl --system`, so the profile is live immediately — no reboot;
- masks `passim` and `avahi-daemon` **once** (an admin who unmasks them later
  is left alone): `sudo systemctl unmask avahi-daemon.socket avahi-daemon.service`;
- unloads a stray `wl` module that drives nothing (decided from sysfs; never
  touched while a Broadcom controller is present);
- tightens `/etc/sudoers.d` if it is looser than `0750`;
- reloads the audit rules (`augenrules --load`) when auditd is running, so
  changed rules are active without a reboot (also on removal). If the audit
  system is locked (`-e 2`), it says so and the rules apply at the next boot.

## Trade-offs you may want to change

Put overrides in a file that is read **after** ours for sysctl
(`/etc/sysctl.d/99-zz-*.conf`) and **before** ours for sshd
(`/etc/ssh/sshd_config.d/00-a-*.conf` — sshd keeps the first value it reads).

- **io_uring** is refused for unprivileged programs. Most fall back to normal
  I/O; a few (some QEMU disk setups, io_uring tools) fail. Allow one group with
  `kernel.io_uring_group = <gid>`, or everyone with `kernel.io_uring_disabled = 0`.
- **One-way at runtime:** `kernel.kexec_load_disabled` and
  `kernel.unprivileged_bpf_disabled` cannot be switched back until a reboot,
  even after removing the package. kexec off also means no kdump.
- **sshd:** password login stays on; root login, agent and TCP forwarding are
  off and `MaxSessions` is 2 — this also blocks VS Code Remote-SSH. Allow it with
  `printf 'AllowTcpForwarding yes\nMaxSessions 10\n' | sudo tee /etc/ssh/sshd_config.d/00-a-forwarding.conf`.
- **LAN discovery** (printers, `.local` names): prefer NetworkManager's
  per-connection `connection.mdns` / `connection.llmnr` over editing the global file.

## Not shipped here (on purpose)

- **MAC randomisation** — owned exclusively by **maze-guard**, whose privileged
  helper randomises the MAC. A second NetworkManager-based randomiser here
  conflicted with it and made maze-guard's MAC feature fail.
- **DNS override** — an earlier version forced all DNS through Cloudflare via
  NetworkManager's `[global-dns-domain-*]`. That overrode VPN- and DHCP-provided
  resolvers (causing DNS leaks) and broke Tor and split-DNS, so it was removed.
  DNS is left to the active connection / VPN / DHCP.

## Installation

> **Part of Maze Linux.** Every Maze Linux system already has it (pulled in by `maze-meta`). It is built around Maze's own system layout, so installing it on another distribution is not supported.

### From the Maze repository

**On Maze Linux** the repository is already configured:

```bash
sudo pacman -S maze-hardening
```

**On Arch Linux and Arch-based distributions**, add the repository once:

1. Import and trust the Maze signing key:

   ```bash
   curl -O https://mazerepo.berkkucukk.com.tr/packages/mazelinux.gpg
   gpg --show-keys --with-fingerprint mazelinux.gpg
   sudo pacman-key --add mazelinux.gpg
   sudo pacman-key --lsign-key 7C4D515A6B930CB04794CEF6147C8159B3E2EE5F
   ```

   The fingerprint `gpg` prints must be `7C4D 515A 6B93 0CB0 4794  CEF6 147C 8159 B3E2 EE5F`.

2. Add the repository to the end of `/etc/pacman.conf`:

   ```ini
   [mazelinux]
   SigLevel = Required DatabaseOptional
   Server = https://mazerepo.berkkucukk.com.tr/packages
   ```

3. Sync and install:

   ```bash
   sudo pacman -Syu maze-hardening
   ```

Optionally install `mazelinux-keyring` as well; it keeps the signing key up to date through pacman.

### Removing

`maze-meta` depends on this package, so it can only be removed together with
`maze-meta` (`sudo pacman -Rns maze-meta maze-hardening`). Removal is safe for
admin access: root is locked on Maze, so before `00-maze-wheel` is deleted the
scriptlet keeps the wheel rule as an unowned `/etc/sudoers.d/10-maze-wheel`
(reinstalling tidies it away again). It also unmasks `passim`/`avahi-daemon`
(without starting them). The running kernel keeps the hardened sysctl values
until the next reboot.

### Build from source

```bash
sudo pacman -S --needed base-devel git
git clone https://github.com/berk-kucuk/maze-hardening.git
cd maze-hardening
makepkg -si
```

## Layout & building

```
maze-hardening/
├── PKGBUILD  build.sh  README.md  maze-hardening.install
└── maze-hardening/   # payload — mirror of the target filesystem
    ├── etc/...
    └── usr/...
```

```sh
./build.sh
./build.sh --repo ../MazeLinux/localrepo
```

`check()` refuses to build a package whose sudoers file does not pass
`visudo -c` (needs `sudo`), whose sshd drop-in fails `sshd -t`, whose audit
rules have an unexpected form or name a syscall unknown to `ausyscall`, or whose payload has CRLF line
endings or anything other than plain files. `package()` installs every file
with an explicit mode, independent of the checkout's file modes.

## License

Copyright © 2026 Berk Küçük

Released under the GNU General Public License v3.0 — see [LICENSE](LICENSE).
