# Maintainer: Berk Küçük <dev.berkkucukk@gmail.com>
#
# maze-hardening — Maze Linux's kernel & network hardening defaults: a single
# sysctl profile with conservative settings that raise the security posture
# without breaking normal desktop use, VPNs or Tor. Extracted from the ISO's
# airootfs overlay into a pacman package.
#
# The profile lands in /etc and is admin-tunable, so it is marked backup:
# pacman preserves local edits across upgrades (writes new versions as .pacnew).
#
# Also shipped (added in 1.0.0-4, after the eighth audit round found all three
# on a freshly installed machine — see MazeLinux/MD-Files/DENETIM-SEKIZINCI-TUR.md):
#   * usr/lib/modprobe.d/10-maze-broadcom-wl.conf + udev/rules.d/80-maze-broadcom-wl.rules
#     The proprietary Broadcom `wl` module carries a wildcard PCI alias and was
#     being auto-loaded on Intel-WiFi machines, tainting the kernel and
#     disabling the return-thunk mitigation ("Unpatched return thunk in use").
#     It is now blacklisted for alias loading and loaded explicitly by udev only
#     when a Broadcom (14e4) network controller exists.
#   * etc/systemd/resolved.conf.d/zz-maze-privacy.conf — MulticastDNS=no,
#     LLMNR=no. resolved's defaults answered mDNS/LLMNR on every LAN.
#   * The .install scriptlet masks passim.service (fwupd's LAN firmware-cache
#     sharing daemon) and avahi-daemon.{socket,service}, which passim pulls in;
#     together they advertised the machine over mDNS. Masked once, on install
#     and on the first upgrade to >= 1.0.0-4; an admin who unmasks them
#     afterwards is left alone.
#
# The .install scriptlet applies the sysctl profile immediately on a live
# system, so the hardening is effective without a reboot. On removal it first
# leaves the wheel sudo rule behind as an unowned 10-maze-wheel (root is locked
# on Maze — deleting 00-maze-wheel would otherwise end all admin access), then
# undoes the passim/avahi masking.
#
# In-tree package: the payload is the maze-hardening/ directory next to this
# PKGBUILD and is read from ${startdir}. It is not listed in source=() because
# makepkg looks local sources up by basename only, and the payload has nested
# paths with repeated names (two 10-oomd.conf). package() installs every file
# with an explicit mode, so nothing depends on the modes of the checkout.
#
# Deliberately NOT shipped here:
#   * MAC randomisation — owned exclusively by maze-guard (a second
#     NetworkManager-based randomiser here conflicted with it).
#   * A global DNS override — forcing all DNS through Cloudflare via
#     [global-dns-domain-*] overrode VPN/DHCP resolvers (DNS leaks) and broke
#     Tor and split-DNS. DNS is left to the connection / VPN / DHCP.

pkgname=maze-hardening
pkgver=1.1.0
pkgrel=1
pkgdesc="Maze Linux kernel & network hardening defaults (sysctl profile, LAN-silence, Broadcom wl gating)"
arch=('any')
url="https://mazelinux.berkkucukk.com.tr"
license=('GPL-3.0-or-later')
# Used by the .install scriptlet: systemctl (systemd), sysctl (procps-ng),
# modprobe (kmod), visudo (sudo — which also owns /etc/sudoers.d).
depends=('systemd' 'procps-ng' 'kmod' 'sudo')
optdepends=(
  'audit: enforces etc/audit/rules.d/maze.rules'
  'openssh: etc/ssh/sshd_config.d/00-maze-hardening.conf applies to its sshd'
  'zram-generator: creates the zram swap from etc/systemd/zram-generator.conf'
)
# visudo validates the sudoers file in check(); an unvalidated one is never shipped.
makedepends=('sudo')
install="${pkgname}.install"
backup=(
  'etc/sysctl.d/99-maze-hardening.conf'
  'etc/systemd/resolved.conf.d/zz-maze-privacy.conf'
  # ── Adopted from the ISO's airootfs (2026-09) ──────────────────────────────
  # These used to exist only in the live image, so installed machines carried
  # them UNOWNED and no update ever reached them. They are in backup=() so the
  # takeover is silent: pacman does not treat an existing unowned file that the
  # package lists as a backup as a conflict — an identical copy is simply
  # adopted, a locally edited one is kept and the packaged one lands as .pacnew.
  # Without this, `pacman -Syu` on every installed Maze would stop with
  # "exists in filesystem" until the user ran --overwrite by hand.
  'etc/ssh/sshd_config.d/00-maze-hardening.conf'
  'etc/audit/rules.d/maze.rules'
  'etc/systemd/zram-generator.conf'
  'etc/systemd/oomd.conf.d/10-maze.conf'
  'etc/systemd/system/-.slice.d/10-oomd.conf'
  'etc/systemd/system/user@.service.d/10-oomd.conf'
  'etc/sudoers.d/00-maze-wheel'
)
source=()

_payload="${startdir}/maze-hardening"

# Refuse to build a package that could break the machine it lands on.
check() {
  cd "${_payload}"

  # The payload must be plain files and directories only: a symlink would be
  # shipped as-is and could point a root-read config anywhere.
  local odd
  odd=$(find etc usr ! -type f ! -type d)
  if [[ -n ${odd} ]]; then
    error "payload contains entries that are not regular files/directories:"
    printf '%s\n' "${odd}" >&2
    return 1
  fi

  # CRLF breaks sudoers, sshd and systemd parsing alike.
  if grep -rlI $'\r' etc usr; then
    error "payload files above contain CRLF line endings"
    return 1
  fi

  # A sudoers file that does not parse takes sudo down for EVERY rule, and
  # root is locked on Maze — so a typo here would leave an installed machine
  # with no admin access short of a live USB. visudo is mandatory.
  if ! command -v visudo >/dev/null 2>&1; then
    error "visudo not found (install sudo): cannot validate etc/sudoers.d/00-maze-wheel"
    return 1
  fi
  visudo -cf etc/sudoers.d/00-maze-wheel

  # sshd drop-in: full syntax/keyword check against a throwaway host key.
  if command -v sshd >/dev/null 2>&1 && command -v ssh-keygen >/dev/null 2>&1; then
    local t="${srcdir}/sshd-check"
    rm -rf "${t}"; mkdir -p "${t}"
    ssh-keygen -q -t ed25519 -N '' -f "${t}/hostkey"
    printf 'HostKey %s\nInclude %s\n' "${t}/hostkey" \
      "${_payload}/etc/ssh/sshd_config.d/00-maze-hardening.conf" > "${t}/sshd_config"
    sshd -t -f "${t}/sshd_config"
    rm -rf "${t}"
  else
    warning "sshd not available: sshd drop-in not syntax-checked"
  fi

  # auditctl -R stops at the FIRST bad rule, silently dropping every rule
  # after it. Every rule line must have a known shape: control lines, or an
  # exit rule with an explicit arch (-F perm and -S both need one) and a key.
  local rl n=0
  while IFS= read -r rl; do
    n=$((n + 1))
    [[ -z ${rl} || ${rl} = \#* ]] && continue
    [[ ${rl} =~ ^-D$ || ${rl} =~ ^-[bf]\ [0-9]+$ ]] && continue
    if [[ ${rl} =~ ^-a\ always,exit\ -F\ arch=b(32|64)\ (-S\ [a-z0-9_,]+|-F\ (path|dir)=/[^[:space:]]*\ -F\ perm=[rwxa]+)\ -k\ [a-z_-]+$ ]]; then
      continue
    fi
    error "audit rule line ${n} has an unexpected form: ${rl}"
    return 1
  done < etc/audit/rules.d/maze.rules

  # ...and every syscall name must exist for the arch it is used with.
  if command -v ausyscall >/dev/null 2>&1; then
    local line arch sc table
    while IFS= read -r line; do
      [[ ${line} =~ arch=(b32|b64)\ +-S\ +([a-z0-9_,]+) ]] || continue
      arch=${BASH_REMATCH[1]}
      [[ ${arch} = b64 ]] && table=x86_64 || table=i386
      for sc in ${BASH_REMATCH[2]//,/ }; do
        if ! ausyscall "${table}" "${sc}" --exact >/dev/null 2>&1; then
          error "audit rule: syscall '${sc}' unknown for ${arch}"
          return 1
        fi
      done
    done < etc/audit/rules.d/maze.rules
  else
    warning "ausyscall (audit) not available: audit syscall names not checked"
  fi
}

package() {
  [[ -d ${_payload}/etc && -d ${_payload}/usr ]] || {
    error "payload directory missing: ${_payload}"
    return 1
  }
  cd "${_payload}"

  # Explicit modes for every file: never inherit whatever mode the checkout
  # has (an external or non-POSIX filesystem can make everything 0777, and a
  # world-writable root-read config is a privilege escalation).
  local f
  while IFS= read -r -d '' f; do
    install -Dm0644 "${f}" "${pkgdir}/${f}"
  done < <(find etc usr -type f -print0)

  # sudo ignores a sudoers file that is group/world-writable or not owned by
  # root, and the directory itself belongs to the sudo package with 0750.
  chmod 0750 "${pkgdir}/etc/sudoers.d"
  chmod 0440 "${pkgdir}/etc/sudoers.d/00-maze-wheel"
}
