# Woody's Custom uBlue 🛹🐧💻

**Custom bootc image for my Framework Laptop 13 (AMD Ryzen AI 9 HX 370) — the daily driver's OS.** Based on Bazzite DX (`ghcr.io/ublue-os/bazzite-dx:stable`, KDE Plasma).

![](system_files/usr/share/plymouth/themes/spinner/watermark.png)

![Build Woodys Custom uBlue](https://github.com/B-Woody/woodys-custom-ublue/actions/workflows/build.yml/badge.svg)

Built on the [Universal Blue image template](https://github.com/ublue-os/image-template) tooling; heavily inspired by [Amy OS](https://github.com/astrovm/amyos). Work in progress — I rebase my main system on it to get comfortable with container-focused development and CI/CD.

## Changes (on top of `bazzite-dx`)

* Skateboard Plymouth boot theme
* Extra DNF packages: `tmux` `htop` `netcat` `socat` `radeontop`, `podman-compose`, `cockpit{-system,-machines,-ostree,-podman,-selinux,-networkmanager,-storaged,-composer}`, `@virtualization` (qemu-kvm/libvirt), `ksmtuned`; `node-exporter` installed but deliberately not enabled (a laptop doesn't need scraping)
* Kernel hardening: SecureBlue-derived sysctls + pruned kargs (`system_files/usr/lib/bootc/kargs.d/10-hardening.toml`); TCP SACK/DSACK/timestamps kept enabled to avoid slow high-latency downloads. `io_uring` follows Bazzite’s default.
* **Framework 13 power tuning:** Bazzite CPU power profiles (with a battery-balanced EPP fix), `amdgpu.abmlevel=2`, keyboard and touchpad wakeup suppression, KSM gated to running VMs, hibernation disabled — see below
* Framework 13 internal microphone fix: blacklist the AMD ACP audio modules (`system_files/usr/lib/modprobe.d/fw13-acp-mic-blacklist.conf`) to stop the phantom `acp-pdm-mach` card the BIOS wrongly advertises; see [Framework issue #11](https://github.com/NorrisWu0/dotfile/issues/11) / [FrameworkComputer/SoftwareFirmwareIssueTracker#166](https://github.com/FrameworkComputer/SoftwareFirmwareIssueTracker/issues/166)
* Network: per-connection MAC randomisation, `FedoraServer` as the default firewall zone, and Steam Remote Play in `home` (bind SSIDs: `nmcli connection modify "<ssid>" connection.zone home`). SSH and Cockpit are reachable remotely only over Tailscale; local loopback still works.
* KVM/libvirt enabled; TCP/IP forwarding on
* Framework battery charge limit (80% stop / 70% start) applied at boot
* `vim` as default editor; GNOME extension compatibility check disabled

## Framework 13 power tuning (2026-10)

Battery pass for the AMD Ryzen AI 300 mainboard. Short version — details live in the file headers (`10-hardening.toml`, `99-fw13-wakeup.rules`, the KSM gate units) and in my wiki:

- **CPU/display:** Use Bazzite’s default AMD P-State mode so TuneD can set Energy Performance Preference (EPP). `amdgpu.abmlevel=2` still trims panel backlight on dark content. The `balanced-battery-bazzite` profile is overridden to include TuneD’s `balanced-battery`, so Balanced-on-battery also gets `balance_power` EPP.
- **Wakeup suppression:** the internal keyboard and touchpad no longer wake it — stops spurious bag-wakeups. Opening the lid still resumes it (the lid-switch half of the keyboard rule was dropped in 2026-10; the touchpad rule comes from Bluefin).
- **Charge limit:** a boot service sets the Framework EC limit to 80% and mirrors the 80/70 stop/start thresholds into sysfs.
- **KDE profiles / display refresh:** system PowerDevil defaults set Performance on AC and Power Saver on battery; `/usr/libexec/fw13-display-refresh` (wired into PowerDevil and login autostart) drops the internal panel to 60 Hz on battery, back to 120 Hz on AC, skips when docked, and keeps 120 Hz while Performance is active.
- **KSM:** The gate checks for QEMU guests on boot and every five minutes, and stops both the tuner and the scanner when no guest is running.
- **Hibernation is deliberately disabled** (`sleep.conf.d/10-no-hibernation.conf`): it weakens the Secure Boot anti-tamper posture (unsigned resume image) and could never work here anyway (zram-only swap, no `resume=`). Plain suspend is unaffected.

## Rebase & roll back

```bash
sudo bootc switch ghcr.io/b-woody/woodys-custom-ublue:latest   # rebase to the latest image
sudo bootc rollback                                            # back to the previous deployment
```

## ToDo/Goals/Wishlist

- [X] Rebase to Bazzite DX with KDE
- [X] Hardening
    - [X] Kernel hardening via sysctl
    - [X] Kernel hardening via kargs
    - [X] MAC address randomization (per-connection, per-boot)
- [X] KVM/libvirt
- [X] Cockpit and Cockpit machines etc. out of the box.
- [ ] Install Flatpaks to userspace from list.
    - [X] Add list to git repo
    - [ ] Automate installation (custom ujust)
- [ ] Install Brew packages to userspace from list.
    - [X] Add list to git repo
    - [ ] Automate installation (custom ujust)
- [ ] Install GNOME extensions from list.
    - [ ] Add list to git repo
    - [ ] Automate installation (custom ujust)
- [X] Change `gsettings` defaults:
    - [X] No compatibility check for GNOME extensions (YOLO)
- [X] Cool wallpapers pre-loaded.
- [X] Kernel Same-page Merging (KSM) with ksmtuned
- [X] Framework 13 power tuning: Bazzite CPU profiles, ABM, keyboard + touchpad wakeup suppression, battery EPP fix, KSM gating, hibernation disabled
- [X] Allow TCP/IP forwarding for SSH tunnel foo (`net.ipv4.ip_forward = 1`)
- [X] Cool Plymouth Boot + Dracut
- [X] Configure Firewalld zone for Tailscale
- [ ] ~~Configure `gnome-remote-desktop` (GRD) out of the box.~~ No need for now
- [ ] ~~Set up Nix package manager.~~ Not interest in Nix for now
