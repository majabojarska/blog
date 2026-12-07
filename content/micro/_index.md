+++
title= "Microblog"
sort_by = "date"
template = "microblog.html"
insert_anchor_links = "heading"

[extra]
comment = true
+++

## 2026-12-07

TIL Linux interface names can be at most 15 bytes (not to be confused with characters) \[[1](https://github.com/torvalds/linux/blob/master/include/uapi/linux/if.h#L33), [2](https://github.com/torvalds/linux/blob/13781efe819fdb9a5f5b786f7711214566dde6f0/net/core/dev.c#L1385-L1401)\]. I've realized today was the first time I even wondered about the limit.

---

## 2026-12-05

Last week brought an endless stream of rumors claiming breakage of common RSA and ECC algorithms \[[1](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), [2](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities?ref=hackernoon.com), [3](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography?ref=hackernoon.com)\]. There's yet to be any proof of a fast factorization algorithm, so it might as well be a bunch of FUD. Anyway, I figured there's no harm in better understanding the commonly used cryptographic algorithms, and exploring post-quantum PKI now. Here's some resources I found useful:

- [Hands-on: X25519 Key Exchange](https://x25519.xargs.org/)
- TIL about [jtesta/ssh-audit](https://github.com/jtesta/ssh-audit), a tool for SSH server & client security auditing (includes PQ KEX readiness)
- [Traefik - Key Exchange and Post-Quantum Cryptography](https://doc.traefik.io/traefik/security/tls-algorithms/#key-exchange-and-post-quantum-cryptography).
- Check your TLS PQ-readiness at [gotpqc.com](https://www.gotpqc.com/).
- Age 1.5.0+ (and by proxy, agenix), will drop support for encrypting secrets with SSH keys \[[1](https://github.com/ryantm/agenix/issues/466), [2](https://age-encryption.org/pq-warning)\]. 
  > Encrypting to SSH keys was always a hack, because SSH keys are authentication keys, not encryption keys. With RSA and ECC, there was a way to use an authentication key pair to encrypt. With post-quantum algorithms, there is not.
  > 
  > Encrypting to SSH keys is over.

---


## 2026-11-29

TIL about [Dutchman Convert](https://dutchmancad.xyz/), a tool for migrating (mostly) your CAD projects to [SolidCraft](https://github.com/tangency-labs/solidcraft).

---

## 2026-11-28

TIL about [Vocalinux](https://github.com/VocaHQ/vocalinux), the FOSS, 100% offline voice dictation for Linux. It's built around OpenAI's (_sigh_) [Whisper](https://github.com/openai/whisper).

---

## 2026-11-26

TIL about [SolidCraft](https://github.com/tangency-labs/solidcraft), the OSS parametric 3D CAD software. It's a clean-room rewrite imitating [Fusion360](https://www.autodesk.com/products/fusion-360/overview). I've tried it out quickly, and in my opinion it already provides better UI/UX than [FreeCAD](https://github.com/FreeCAD/FreeCAD). The workflow is close to what [OnShape](https://www.onshape.com/en/) offers, which I'm used to and really like. 

Right now, my go-to CAD software is OnShape. It does the job, but for me it has several pain points. Those are web-only operation, a closed toolchain, and in the free tier, public-only projects. Project visibilty control is a valid selling point for paid tiers, but from a privacy perspective it doesn't sit right with me. You also cannot run it locally, and neither you can migrate your projects out of it (vendor lock), unless you want just the exports (STEP, DXF, 3MF, etc.).

To be perfectly transparent, SolidCraft _is_ vibe-coded, towards which I have mixed feelings. However, from a purely functional perspective, it already runs natively on multiple platforms, provides a degree of data processing freedom akin to FreeCAD, and it's on a good trajectory to rival the biggest web CAD platforms on the market. 

I'd like to explore SolidCraft further, I'll use the next time I need to 3D some 3D sketching.

---

## 2026-11-22

TIL you can perform a TCP healthcheck with just `bash`. Use it only as an in-container check though (unshared network namespace), due to risks of TCP redirection.

```sh
$ bash -c 'exec 3<>/dev/tcp/127.0.0.1/8000'
$ echo $?
0
$ bash -c 'exec 3<>/dev/tcp/127.0.0.1/8001'
bash: connect: Connection refused
bash: line 1: /dev/tcp/127.0.0.1/8001: Connection refused
$ echo $?
1
```

---

## 2026-10-18

TIL about [spuder/10-Inch-Rack-OpenSCAD](https://github.com/spuder/10-Inch-Rack-OpenSCAD), awesome tool for generating 10" rack mounts!

---

## 2026-10-16

{{ image(src="img/micro/2026-10-16-flight.webp")}}

Goodbye Amsterdam 🌷!

---

## 2026-10-15

{{ image(src="img/micro/2026-10-15-talk-closeup.webp")}}
{{ image(src="img/micro/2026-10-15-talk.webp")}}

Gave a talk at [TalosCon 2026](https://www.taloscon.com/) about _Talos Containers_. It's a feature set I've designed and have been developing since August.

The recordings should become available on YouTube in ~2 weeks. Until then, check out the [API docs](https://docs.siderolabs.com/talos/v1.15/reference/configuration/container/containerconfig#containerconfig)!

Update: [Here's the talk](https://www.youtube.com/watch?v=IgZC92uJwuY)

---

## 2026-10-13

{{ image(src="img/micro/2026-10-13-flight.webp")}}

Flying to TalosCon 2026 ✈️

---

## 2026-10-11

{{ image(src="img/micro/2026-10-11-gp-180.webp")}}

Peeking at the internals of the [Valeton GP-180](https://www.valeton.net/product/gp-180/). I'm trying to figure out a way to safely backup the entire EEPROM (including the bootloader), in case I brick the device through experimentation with homebrew client software.

This device features an [i.MX RT1046](https://www.nxp.com/part/MIMXRT1046DFQ6B) MCU, and a [W25Q128JVSIM](https://www.digikey.com/en/products/detail/winbond-electronics/W25Q128JVSIM/6819721) flash chip, which I believe stores the bootloader, firmware, presets, and possibly SnapTone/NAM models.

---

## 2026-08-30

Learned about and deployed [StemDeck](https://github.com/stemdeckapp/stemdeck) to my infra. This is a game changer for music covers, just extract stems and reassemble into a backing track.

{{ image(src="img/micro/2026-08-30-stemdeck.webp") }}

---

Made huge progress in reverse engineering the communication protocols and data formats of the Valeton GP-180. This required me a metric crap-ton of USB captures via [Wireshark](https://www.wireshark.org/) (with [USBPcap](https://desowin.org/usbpcap/)), each covering a very precisely executed set of operations, annotated for further analysis. To be exact, at the time of writing I have 219 captures, some of which have been quite demanding and complex.

On the upside, these captures enabled the cracking of:

- The `.prst` data format.
- The _SnapTone_ data format, NAM uploads (as _SnapTone_), and the corresponding VSTI conversion algorithm.
- Complete map of the signal chain, effects, their variants, and all of their parameters, including the ranges and other misc. constraints.
- IR WAV file uploads.
- The MIDI SysEx write protocol, including CRCs, _magic_ bits, and ordinal tracking. This might require a bit more exploration, by I'm getting there.
- Partially solved NAM A2 lite -> BMAN conversion.
- Partially solved firmware update process.

This is FUN! I can't wait to build a fully open, extensible, and platform-agnostic Valeton management utility :grin:.

You can find the up-to-date results at [majabojarska/Valeton-GP180-Rev-Eng](https://github.com/majabojarska/Valeton-GP180-Rev-Eng).

---

## 2026-08-29

Thrilled by [NAM A2](https://www.tone3000.com/guides/nam-a2-the-complete-guide), I've recently purchased the [Valeton GP-180](https://www.valeton.net/product/gp-180/), capable of loading NAM A2 lite models. I was aware of the fact that the PC-side software supported only Windows and Mac - a typical case for music hardware. I was hoping that I'd manage to make the Windows app work through [Bottles](https://usebottles.com/), at which I've succeeded only partially. Preset and settings management worked fine, but NAM/IR loading and firmware updates were completely broken. My hunch is that these operations involve more complex MIDI handling, requiring the device to reconfigure, tripping up Wine MIDI I/O in the process. This is supported by the fact that the USB device "flickers" when these operations are attempted.

I've really wanted to load a couple NAM models, so I've resorted to creating a Windows 10 VM via [virt-manager](https://virt-manager.org/), and USB passthrough of the Valeton device. It worked, but I gotta say that I hate this solution. Moreover, for some reason the Valeton Suite is chugging CPU like crazy, even when seemingly idle.

Starting today, I will be reverse engineering the MIDI SysEx protocol of the GP180 unit, with the end goal of building a complete, platform-agnostic alternative to the Valeton Suite. You can follow my journey at [majabojarska/Valeton-GP180-Rev-Eng](github.com/majabojarska/Valeton-GP180-Rev-Eng).

{{ image(src="img/micro/2026-08-29-valeton-rev-eng.webp") }}

Long term, I'd love to add support to the entire late-2025 lineup of Valeton multi-effects - GP-5, GP-50, GP-150, GP-180.

---

## 2026-08-20

Deployed [DumbPad](https://github.com/DumbWareio/DumbPad), a minimalist, collaborative text editor.

---

## 2026-08-19

TIL that [Bluetooth Low Energy (BLE) supports MIDI](https://midi.org/midi-over-bluetooth-low-energy-ble-midi)! This is great for wireless audio controllers, although I'd prefer not to use it in a live gig scenario, as interference on the 2.4GHz band can become an issue, especially in crowded metropolitan areas.

On a different note, remember Winamp? Here's a [Winamp Skin Museum](https://skins.webamp.org/) - the previews are functional!

{{ image(src="img/micro/2026-08-19-winamp-skins-museum.webp")}}

---

## 2026-08-11

TIL about [lazyjournal](https://github.com/Lifailon/lazyjournal), a log browsing TUI for journalctl, systemd, docker and more.

---

## 2026-08-07

TIL about [usbtree](https://github.com/gnomeria/usbtree), a live USB device tree TUI.

{{image(src="img/micro/2026-08-07-usbtree.webp")}}

---

## 2026-08-06

TIL [systemd-tmpfiles](https://www.man7.org/linux/man-pages/man8/systemd-tmpfiles.8.html) can create, delete and clean up files and directories, based on the provided configuration. You can use this to pre-provision directories for services, alongside their ownership (user, group, chmod). The exact format is outlined in [tmpfiles.d](https://www.man7.org/linux/man-pages/man5/tmpfiles.d.5.html), but here's a simple example:

```sh
d /storage/ntfy/ 0700 ntfy-sh ntfy-sh -
```

This configuration will run automatically on the next boot, but it can also be executed immediately with (requires superuser privileges):

```sh
systemd-tmpfiles --create
```

Here's a matching NixOS [configuration example](https://mynixos.com/nixpkgs/option/systemd.tmpfiles.rules):

```nix
systemd.tmpfiles.rules = [
  "d /storage/ntfy/ 0700 ntfy-sh ntfy-sh -"
];
```

Creates the `/storage/ntfy` directory (`d`), with chmod `0700`, owned by the `ntfy-sh` user, and the `ntfy-sh` group. The dash at the and defines the cleanup age threshold, `-` meaning no cleanup ever, but this could be for example `10d` (10 days). After that period passes, the next `systemd-tmpfiles` clean timer will sweep the defined directory/file.

---

## 2026-08-02

Deployed [Ollama](https://ollama.com/) with some lightweight models. It will power digital document analysis for my [Paperless-ngx](https://docs.paperless-ngx.com/) instance, and playlist generation through [Audiomuse-AI](https://github.com/NeptuneHub/AudioMuse-AI).

---

## 2026-08-01

Migrated [Renovate](https://docs.renovatebot.com/) from Kubernetes, to NixOS ([src](https://github.com/majabojarska/infra/compare/7259f84777c46048ceb4812f6f63bb36e6f2b27c...66967cd0400deb1d48ec46732902511bc7ca2bec)). I'm thinking of ditching K3s altogether from my homelab. Just 4 relatively simple services remain, and my fleet is now predominantly NixOS-based, so unifying the toolchain only makes sense.

TIL Immich has a [cursed knowledge blog](https://immich.app/cursed-knowledge). Here are my favorites :grin::

> The bcrypt implementation only uses the first 72 bytes of a string. Any characters after that are ignored.

> The dimensions in EXIF metadata can be different from the actual dimensions of the image, causing issues with cropping and resizing.

---

## 2026-07-29

TIL:

- [Una project](https://unawatch.com/products/una-watch), the repairable GPS watch. It's a promising concept, but the product seems to be _very_ new, with [<1K units shipped just recently](https://www.kickstarter.com/projects/unawatch/meet-una-the-modular-gps-sports-watch/writing). At this time I have all the watches I need (one :grin:), but I'll be following this development closely.
- [Cooking For Engineers®](https://www.cookingforengineers.com/), the recipe site for analytical minds. No ads, no life stories to scroll through, clear ingredient lists and pictures.

---

## 2026-07-28

Finally fronted all of my public-facing services with [Anubis](https://anubis.techaro.lol/). You'd be surprised how much of the traffic is just bots.

---

## 2026-07-21

TIL external display settings can be controlled via [DDC/CI](https://en.wikipedia.org/wiki/Display_Data_Channel). I use the [gddccontrol](https://github.com/ddccontrol/ddccontrol) graphical client to interface with these settings from Linux.

{{ image(src="img/micro/2026-07-21-gddccontrol.webp") }}

---

## 2026-07-18

Working with a friend on a highly-available power supply prototype, based on the HPE common slot standard. The goal is to effectively emulate a server backplane, allowing us to hot-swap any of the two PSUs at any given time. This also implies resiliency to a single supply fault.

{{ image(src="img/micro/2026-07-18-psu.webp") }}

Once we figure out proper load sharing, instead of the current A/B failover mode, we'll design a proper PCB. The goal is to have the supplies side by side in a 10" rack-mount enclosure.

---

## 2026-07-16

Made a whole lot of fixes and improvements to my [infra](github.com/majabojarska/infra) repo:

- Fixed some annoying domain resolution issues through my colo's `dnsmasq`.
- Hooked up [Borgmatic](https://torsion.org/borgmatic/) to my [ntfy](https://docs.ntfy.sh/) instance. Now I'll get notifications for any failed backup attempt. For successful ones too, but with lower severity.
- Configured [logrotate](https://www.man7.org/linux/man-pages/man8/logrotate.8.html) on all my NixOS hosts. Logs won't gobble up my precious disk space ever again!
- Finally, and completely, ditched Ansible for my NixOS host deployment process. It's all pure Nix now, I can build from anywhere, and deploy to anywhere:

  ```sh
  nixos-rebuild build \
    --flake ./nix#sp6cat-vm-01 \
    --build-host <user>@<host-or-ip> \
    --target-host <user>@<host-or-ip> \
    --sudo
  ```

---

## 2026-07-15

TIL

- [natefinch/lumberjack](https://github.com/natefinch/lumberjack), a log rolling package for Go.
- [serokell/deploy-rs](https://github.com/serokell/deploy-rs), a simple multi-profile Nix-flake deploy tool.

---

## 2026-07-12

TIL curl has built-in retry via `--retry` [(docs)](https://everything.curl.dev/usingcurl/downloads/retry.html). The retry behavior can be futher tweaked with:

- `--retry-delay` – interval between attempts;
- `--retry-max-time` – max total time allowed for retries;
- `--retry-connrefused` – consider only `ECONNREFUSED` as a reason for retry. Any other failure mode is treated as non-retryable. This is perfect for checking that a server started listening, when the actual HTTP response is irrelevant.
- `--retry-all-errors` – pretty self-explanatory :) .

The default retry intervals follow an exponential backoff (unless modified through `--retry-delay`). The first retry is done after 1 second, the next one after 2 seconds, then 4, 8, and so on until it reaches 10 minutes in total (or `--retry-max-time` if specified).

---

## 2026-07-11

{{ image(src="img/micro/2026-07-11-node-exporter.webp")}}

Performing major homelab maintenance:

- New o11y, more Prometheus instances, Grafana datasources & dashboards.
- General upgrades.
- Setting up alerting through [ntfy](https://ntfy.sh/).

---

## 2026-07-10

{{ image(src="img/micro/2026-07-10-archer-c6v2.webp")}}

Unbricked my [TP-Link Archer C6 v2](https://openwrt.org/toh/tp-link/archer_c6_v2?s[]=op&s[]=fi), after accidentally overwriting the bootloader with the system firmware. This was a fun fix! Definitely something to write about in detail, with a step-by-step guide.

---

## 2026-07-09

Today's finds:

- [A Roomba recorded a woman on the toilet. How did screenshots end up on Facebook?](https://www.technologyreview.com/2022/12/19/1065306/roomba-irobot-robot-vacuums-artificial-intelligence-training-data-privacy/) – yet another case of "the S in IoT stands for security", or why you shouldn't connect vision-capable devices to _the cloud_. Consider looking into [Valetudo](https://valetudo.cloud/) as a cloud-free alternative for robot vacuums.
- [TabFont](https://philatype.com/tabfont/) – a font that renders chords into vectorized guitar tabs, cool huh?
- [learngenomics.dev](https://learngenomics.dev/docs/biological-foundations/cells-genomes-dna-chromosomes/) – an open genomics course for computer scientists and engineers.

In other news, I'd like to build a game with [Godot](https://godotengine.org/), just to learn something new and build something fun. I don't have any ideas at the moment, but I might just start with a general introductory course and continue from there.

---

## 2026-07-08

TIL journalctl can show log disk usage:

```sh
$ journalctl --disk-usage
Archived and active journals take up 128M in the file system.
```

In case these take up too much space, you can easily clean them up by time, or by size.

```sh
# Keep latest 2 weeks of logs
journalctl --vacuum-time=2weeks

# By size, keep latest 500M
journalctl --vacuum-size=500M
```

---

## 2026-07-04

Deployed [ntfy](https://github.com/binwiederhier/ntfy) to my homelab.

---

## 2026-07-02

Deployed Uptime Kuma at [uptime.cloud.majabojarska.dev](https://uptime.cloud.majabojarska.dev)

---

## 2026-07-01

I've recently switched to [Zed](https://zed.dev/) and I quite like it. It's snappy, pretty light on resources, and mostly in line with my preferences. The Git integration is a bit lacking at the moment, so I just use [lazygit](https://github.com/jesseduffield/lazygit) instead. I'm sure Git support will be improved down the road, so I'll just check on it every couple of updates. [Here's my config](https://github.com/majabojarska/zed-config) if you're interested ⚙️.

---

## 2026-06-29

Learned about and applied [NixOS preSwitchChecks](@/writing/nixos-preswitchchecks.md) to some of my infra.

---

## 2026-06-28

Deployed Redlib at [redlib.cloud.majabojarska.dev](https://redlib.cloud.majabojarska.dev/)

TIL there's `systemctl cat`.

```sh
[maja@hostname:~]$ systemctl cat redlib
# /etc/systemd/system/redlib.service -> /nix/store/bv1f4npzhehehehedxkvr9qdyyi2fj-redlib-0.36.0-unstable-2026-04-24-vendor/lib/systemd/system/redlib.service
[Unit]
Description=redlib daemon
After=network.service

[Service]
DynamicUser=yes
# ...
```

---

## 2026-06-27

TIL about systemd unit [RequiresMountsFor=](https://www.man7.org/linux/man-pages/man5/systemd.unit.5.html#:~:text=RequiresMountsFor).
It's a convenient equivalent for setting `Requires=` for the relevant `.mount` units.

---

## 2026-06-19

Integrated my hypervisors into Home Assistant via the [Proxmox VE integration](https://www.home-assistant.io/integrations/proxmoxve/).

{{ image(src="img/micro/2026-06-19-hass.webp")}}

---

## 2026-06-18

- Refactoring nix-managed age secrets for my infra.
- Tidying up SSH keys.

---

## 2026-06-07

Working on a DC SATA PSU. Started a GitHub repo at [majabojarska/sata-psu](https://github.com/majabojarska/sata-psu).

---

## 2026-06-06

Setting up [remote disk unlocking](https://nixos.wiki/wiki/Remote_disk_unlocking) on my remote NixOS machine.

---

## 2026-06-05

TIL about [SPOIWO](https://spoiwo.tech/), or in English, the _Alliance of Friends of Open and Free Software_.

Designing a circuit for powering SATA HDDs off of a Lenovo slim-tip PSU. The goal is to have a single power supply for the entire 10" rack mounted setup, consisting of a Lenovo Tiny and 2x 3.5" HDDs.

---

## 2026-06-04

Deployed [Vikunja](https://vikunja.io/), the self-hosted task manager.

---

## 2026-06-01

Rebuilding the `pve-02` hypervisor (Proxmox VE). I'll need to recreate the NixOS-based NAS VM. However, this time around I want to build a fully ready [qcow2 disk image](https://github.com/NixOS/nixpkgs/blob/master/nixos/lib/make-disk-image.nix).

---

## 2026-05-31

Found out about [these structures that shrink when pulled](https://amolf.nl/news/these-structures-shrink-when-pulled). I'd love to apply this concept to a future 3D-printed design.

---

## 2026-05-27

- Automated Nix flake updates for my infra ([src](https://github.com/majabojarska/infra/blob/d27e7f429441086c0bdc60ff4b2f37666c6c08e3/.github/workflows/deps.yaml)).
- First attempts at ditching Ansible for remote NixOS deployment.

---

## 2026-05-26

This is appropriate commentary for how some orgs started operating with the rise of vibe coding:

[Approve merge requests with your eyes closed](https://blog.jse.li/writing/approval/)

---

## 2026-05-24

Making progress on building a 10" rack in a 19" rack.

{{ image(src="img/micro/2026-05-24-rackception.webp")}}

---

## 2026-05-21

Published the [AJ-27-4L enclosure design on Printables](https://www.printables.com/model/1728316-aj-27-4l-usb-charger-board-enclosure).

---

## 2026-05-18

TIL about [multitail](https://linux.die.net/man/1/multitail)

---

## 2026-05-17

Finally refactored my NixOS sources into a single flake [(diff)](https://github.com/majabojarska/infra/commit/d628c2fc2b531dcebdb3fc82baaacbaa71472b32).

The next step is to drop Ansible from the NixOS deploy path, and possibly setup a [remote builder](https://nix.dev/tutorials/nixos/distributed-builds-setup.html).

---

## 2026-05-16

Working on a pretty cool rack project, more to come!

{{ image(src="img/micro/2026-05-16-rack-rails.webp") }}

---

## 2026-05-15

Printed and assembled the enclosure for the AJ-27-4L USB charger module.

I'll share the design files next week.

{{ image(src="img/micro/2026-05-15-enclosure.webp") }}

---

## 2026-05-14

TIL about the [Oxide 3D explorer](https://explorer.oxide.computer/), how cool is that!?

---

## 2026-05-13

Designed an enclosure for the AJ-27-4L USB charger module.

{{ image(src="img/micro/2026-05-13-cad.webp")}}

---

## 2026-05-10

Deployed [anubis](https://github.com/TecharoHQ/anubis) onto my public-facing infra. You're now likely to see the following check when opening my blog:

{{ image(src="img/micro/2026-05-10-anubis.webp")}}

---

## 2026-05-09

- Migrating my home Wi-Fi from the beat-up [Archer C6 V2](https://openwrt.org/toh/tp-link/archer_c6_v2) to the [Unifi U6+](https://openwrt.org/toh/ubiquiti/unifi_6_plus) (also modded with OpenWRT 🐱).
- Configured a cross-site link to a friend's homelab.
- TIL about:
  - [Anubis](https://github.com/TecharoHQ/anubis), a web challenge utility aiming to keep scrapers away.
  - [Iocaine](https://iocaine.madhouse-project.org/), a dataset poisoning tool for web crawlers.

---

## 2026-05-08

Migrated my online services from [Linode](https://www.linode.com/) to a community-maintained colo. You've loaded the site from it 😎.

---

## 2026-05-07

The air fryer is now completely functional 🍟!

{{ image(src="img/micro/2026-05-07-air-fryer-fixed.webp")}}

---

## 2026-05-06

Repairing this [Mi Smart 3.5L Air Fryer](https://www.mi.com/global/product/mi-smart-air-fryer-3.5l/). It has a severe case of encoder twitchiness, but it was free and I have the skillz 🧑‍🏭. I'll post a brief guide once I figure it out.

{{ image(src="img/micro/2026-05-06-air-fryer.webp")}}

---

## 2026-05-03

[Protect Your Shed](https://dylanbutler.dev/blog/protect-your-shed/), by Dylan Butler.

This article struck a chord with me, especially after experiencing burnout from my last full-time project. A friend shared it at just the right moment, as I'm about to start a new role after around two and a half weeks of vacation.

---

Did some cable management with these nifty 3D prints:

{{ image(src="img/micro/2026-05-03-cable-mgmt.webp")}}

Here are the designs:

- [Skadis cable channel (horizontal)](https://www.printables.com/model/631869-skadis-cable-channel)
- [Skadis cable channel (vertical)](https://www.printables.com/model/1134783-skadis-cable-channel-vertical)
- [Lenovo ThinkPad Thunderbolt 4 Dock Mount](https://www.printables.com/model/1555200-lenovo-thinkpad-thunderbolt-4-dock-mount-ikea-skad)

By the way transparent PETG is really growing on me, as a neutral-looking material for functional prints!

---

## 2026-05-01

TIL about [ESP-FLY](https://www.cnx-software.com/2026/05/01/esp-fly-diy-kit-tiny-esp32-s3-based-diy-micro-drone-kit/), a DIY micro drone kit based on the ESP32-S3.

Also, flashing OpenWRT on my [Unifi U6+](https://techspecs.ui.com/unifi/wifi/u6-plus). During this process, I've learned that OpenSSH started defaulting to SFTP just a couple years ago, in 2022, [with the 9.0 release](https://www.openssh.org/txt/release-9.0). Before that, [rcp](https://en.wikipedia.org/wiki/Berkeley_r-commands) (remote copy) was the default underlying transport protocol. The SFTP binary is understandably unavailable on the U6+, as these embedded systems are typically limited in storage, and thus the developers aim for lightweight builds by cutting out anything non-essential. I've stumbled upon this when attempting to transfer some eMMC partition backups from the device, to my local machine:

```sh
scp ubnt@192.168.1.20:~/bak_mmcblk0p3 .
ubnt@192.168.1.20's password:
ash: /usr/libexec/sftp-server: not found
scp: Connection closed
```

The same release also introduces the `-O` flag (like Oscar, not the zero digit), which forces the `scp` client to use the legacy scp/rcp protocol. This is a workaround for the lacking SFTP server on the remote side:

```sh
scp -O ubnt@192.168.1.20:~/bak_mmcblk0p3 .
ubnt@192.168.1.20's password:
bak_mmcblk0p3
```

---

## 2026-04-30

TIL about the [OpenWRT firmware selector](https://firmware-selector.openwrt.org/). It's a much nicer way to navigate builds for several different devices, than through the corresponding wiki pages.

{{ image(src="img/micro/2026-04-30-openwrt-fw-selector.webp")}}

Needed to pull approx. 250GiB of data from my Linode VPS, consisting of nested directory structures on an [ext4](https://www.kernel.org/doc/html/latest/admin-guide/ext4.html) FS. I needed to retain file ownership and permissions, in order to reinstate the data on a different host later on. [rsync](https://linux.die.net/man/1/rsync) meets these criteria, but it executes a single sequential transfer, which turned out to be a bad approach to keep the network link saturated. With some prompting, I've worked out the following:

```sh
ssh user@remote 'cd /remote/src && find . -mindepth 1 -maxdepth 4' | \
  parallel --delay 0.2 -j 40 \
  rsync -ravz user@remote:/remote/src/{} ./{}
```

- `-j 40` caps the number of active transfers to 40.
- `--delay 0.2` reduces the risk of hitting rate limits for starting new SSH sessions.

This approach helped me achieve a steady rate of ~40MiB/s (not to be confused with _Mb/s_), instead of ~3MiB/s with plain `rsync`.

{{image(src="img/micro/2026-04-30-rsync-parallel.webp")}}

---

## 2026-04-29

Tinkering with the control and speed readouts of [4-wire PWM controlled fans](https://web.archive.org/web/20260309025446/https://www.konilabs.net/docs/standards/fan/intel_4wire_pwm_fans_specs_rev1_2.pdf).

{{image(src="img/micro/2026-04-29-4pin-fan-control.webp")}}

---

## 2026-04-26

Planning a completely new logic board for the Petlibro PLAF101 feeder, after the original board got zapped.

{{image(src="img/micro/2026-04-26-planning-feeder-mobo.webp")}}

---

## 2026-04-23

TIL about:

- [blink(1)](https://blink1.thingm.com/),
- [OwnTone](https://github.com/owntone) — an open audio server

---

## 2026-04-22

Preparing my new AP, the [Unifi U6+](https://techspecs.ui.com/unifi/wifi/u6-plus), for flashing with [OpenWRT](https://openwrt.org/toh/ubiquiti/unifi_6_plus). Gathering info about the current configuration, reading the OpenWRT flash process docs.

{{ image(src="img/micro/2026-04-22-unifi.webp")}}

Working on a complete rework of the logic board for my (my cat's 🤔?) automatic feeder. The original one uhh, experienced a _Ceritified BRRRT Moment™_, killing the onboard ESP chip in the process. I've realized that at it's core, this device is simply:

- a brushed motor,
- an endstop,
- a button (feed),
- a couple LEDs,
- and the controls exposed via an API to Home Assistant.

It will be far easier to solder a new custom board with a single logic-level N-MOSFET, than attempt to fix the original board. Luckily, I've stocked up on [IRL540Ns](https://www.infineon.com/part/IRL540N), which will be perfect for this project.

{{ image(src="img/micro/2026-04-22-esp32c3.webp")}}

The USB charger that caused/experienced the zap goes in the electrical waste bin.

---

## 2026-04-21

Designed and printed a [replacement crank handle holder](https://www.printables.com/model/1696846-ikea-skarsta-crank-holder) for my Ikea SKARSTA desk.

{{ image(src="img/micro/2026-04-21-skarsta-crank-handle-holder.webp")}}

Finished repairing the Laney TF200-II:

- Replaced the input jack with a fresh one.
- Reflowed a couple potentiometers.
- Treated all switches and potentiometers with an anti-oxidizing and lubricating solution.
- Glued several loosely attached through-hole components with hot glue, as stress relief, to increase the board's longevity.

Look at this pretty vacuum tube (it's actually backlit by a red LED lol)!

{{ image(src="img/micro/2026-04-21-laney-tf200-tube.webp")}}

---

## 2026-04-20

New dev machine arrived, the [Framework 13](https://frame.work/pl/en/laptop13). Assembling it 👩‍💻.

{{ image(src="img/micro/2026-04-20-framework-assembly.webp")}}

---

## 2026-04-19

Fixing the lidar assembly for my Roborock S7 Max. Actually, by now I've ordered a complete assembly replacement for ~22 USD, and started looking inside the broken module out of sheer curiosity. There's a geared DC motor that rotates the laser/radar assembly, which was failing to start.

I suspected the motor driver might've burnt out, but it was feeding voltage to the motor exactly when necessary, at 4,8V. So, I tried powering the motor directly from a bench PSU, while observing the current consumption. The motor twitched a bit at 2W, but it could not start (the energy was converted into heat). The issue was hence clearly rooted in the motor. Upon disassembling the enclosure further, I've noticed there was axle was tangled with heavily compressed cat hair.

That was it! The cat hair was imposing enough friction to prevent motor startup. After just two minutes of picking at it with fine tweezers, loosened the shaft enough for the motor to start again. I've since returned the replacement to the seller, saving a bit of money in the process :grin:.

Excuse the dusty modules, it is a vacuum after all.

{{ image(src="img/micro/2026-04-19-roborock-lidar.webp") }}

---

## 2026-04-18

Modding this Philips Hue ambient light bar. It's equipped with a peculiar 6.5x2.5mm DC plug (on the sink side!). Turns out Philips Hue power sources are equipped with sockets, which is a departure from the "plug is source" convention.

I've powered the bar with a generic 24V switching PSU for LEDs, and installed it on the back of my display via [this VESA adapter](https://www.printables.com/make/3375121).

{{ image(src="img/micro/2026-04-18-philips-hue.webp") }}

---

## 2026-04-17

Printed [this 2x3.5 HDD Mount](https://www.printables.com/model/1320021-10-inch-rack-1u-2x-35-hdd-mount) in preparation for off-site server colocation.

{{ image(src="img/micro/2026-04-17-2xhdd-mount.webp")}}

---

## 2026-04-16

TIL about these cool TUIs:

- [pomo](https://github.com/Bahaaio/pomo), a Pomodoro timer.
- [ctop](https://github.com/bcicen/ctop), a [_top_](https://www.man7.org/linux/man-pages/man1/top.1.html)-like interface for container metrics.

---

## 2026-04-15

TIL that an [IPv8 draft](https://www.ietf.org/archive/id/draft-thain-ipv8-00.html) exists.

Printing this [air duct window vent](https://www.printables.com/model/1347394-air-duct-window-vent-r4) for my soldering fume extraction rig.

{{ image(src="img/micro/2026-04-15-fume-extraction-vent.webp")}}

---

## 2026-04-14

Finished designing the BMW replacement part.

{{ image(src="img/micro/2026-04-14-bmw-series-7-final.webp")}}

This was fun! The thread is a wonky M7x1, with the outer diameter measuring at 6.7mm. It's slightly scaled down, clocking at ~95% in the radial directions, but retaining the original 1mm pitch. This could've been done to accommodate injection molding production tolerances, as well as allowing easier movement of a matching, internally threaded element.

Here's a close-up comparison of the threads on a FFF mockup, printed at 0.1mm layer height, oriented with the axis of rotation parallel to the printer's Z axis — optimizing for thread profile resolution.

{{ image(src="img/micro/2026-04-14-thread-comparison.webp")}}

This design will be later printed on a [SLA](https://en.wikipedia.org/wiki/Stereolithography) printer, capable of a Z step size as small as 10µm (0.01mm), vastly reducing rasterization artifacts.

---

## 2026-04-13

Started a [page for documenting useful CAD and 3D printing resources](@/writing/cad-design.md).

Designing a replacement for this green BMW 7-Series part.

{{ image(src="img/micro/2026-04-13-part-mesasurement.webp")}}

- Green is the damaged, injection molded original that I received.
- Yellow is an early [FFF](https://en.wikipedia.org/wiki/Fused_filament_fabrication) prototype of mine. Still need to improve the thread parameters and I've yet to incorporate modification requests.

{{ image(src="img/micro/2026-04-13-prototype-v3.webp")}}

---

## 2026-04-12

Setting up a colocated lab setup at the [local Hackerspace](https://hswro.org/), in preparation for migrating off of [Linode](https://www.linode.com/).

It's a bit janky (the ThinkCentre), but it gets the job done for now. It'll be hosting backups, this blog, and running some ephemeral jobs. Hoping to upgrade it to a mirrored ZFS pool in the future, once SSD prices get more reasonable.

{{ image(src="img/micro/2026-04-12-colo-hswro.webp")}}

---

## 2026-04-06

Started renovating my [Laney TF200-II](https://www.ultimate-guitar.com/reviews/guitar_amplifiers/laney/tf200-ii/) guitar amplifier in preparation for auctioning it off. Ordered a new input jack, printed some replacement nuts for other jack sockets, treated potentiometer oxidation and crackling with [Kontakt PR](https://termopasty.com/produkty/kontakt-pr/).

Pausing this until the replacement socket arrives.

{{ image(src="img/micro/2026-04-06-amp-maintenance.webp")}}

---

## 2026-04-04

Life has been super busy for me recently (in a good way). Finally catching up with the devlog.

---

## 2026-03-28

Printing a couple under-desk cable management items:

- [Rigol DHO800/900 PSU mount](https://www.printables.com/make/3344725)
- [Under Desk Cable Management Hook](https://www.printables.com/make/3331490)
- [Dell 130w Laptop PSU mount](https://www.printables.com/make/3331485)

{{ image(src="img/micro/2026-03-29-cable-mgmt-print.webp")}}

---

## 2026-03-26

Last day of KubeCon, no booth duty today! Finally had more time to talk with some CNCF project maintainers, competitors, fish a bit for feedback, network with people, and grab tons of merch :grin:.

Got a latest-gen sample of ASML's wafers:

{{ image(src="img/micro/2026-03-27-asml-stroopwafel.webp")}}

Goodbye Amsterdam :airplane:!

{{ image(src="img/micro/2026-03-26-flight-back-home.webp")}}

---

## 2026-03-25

KubeCon booth duty, day two. Demos, talks, hands-on labs. Lost my voice 😅.

{{ image(src="img/micro/2026-03-25-kubecon-lke-demo.webp" )}}

Prusa made a collab with Grafana, demoing a MK4 printer with the [Prusa Prometheus exporter](https://github.com/pubeldev/prusa_exporter).

{{ image(src="img/micro/2026-03-25-prusa-grafana.webp")}}

Also visited a cheese shop near the [_RAI exhibition centre_](https://www.rai.nl/en), called [_Zuivelhoeve by Kaashuis Tromp_](https://www.openstreetmap.org/node/2818007183#map=16/52.34709/4.89599). Left with ~2.5kg of 5 fancy cheeses 🤤.

{{ image(src="img/micro/2026-03-25-cheese-shop.webp")}}

---

## 2026-03-24

Working the booth at KubeCon, doing live demos, discussing the customers' needs and use cases.

This is equally fun and demanding. I'd totally do it again on a future conference, but I'll try to go easier on my voice.

{{ image(src="img/micro/2026-03-24-kubecon-akamai-booth.webp")}}

Also met my future team in person, hehe 😸. Not spoiling my destination just yet 🤫.

---

## 2026-03-23

First day of KubeCon! Today it's all talks, the expo starts tomorrow.

{{ image(src="img/micro/2026-03-23-kubecon-lightning-talks.webp")}}

Met the [Prusa Research](https://github.com/prusa3d) platform dev team over lunch!

---

## 2026-03-22

Flying to Amsterdam for KubeCon Europe 2026 :airplane:!

{{ image(src="img/micro/2026-03-22-flying-to-kubecon.webp") }}

{{ image(src="img/micro/2026-03-22-amsterdam-rai-kubecon.webp" ) }}

---

## 2026-03-11

Ran the first several-hour print on the Prusa MK4. The Prusa finished it not only quicker than the older Ender 3 (5,5 hours instead of 16 hours), it also executed the job at a higher resolution — 0.2mm layers with a 0.4mm nozzle, instead of 0.28mm layers with a 0.6mm nozzle. There are some [VFAs](https://web.archive.org/web/20260404143308/https://www.wevolver.com/article/3d-printing-vfa-vertical-fine-artifacts-and-how-to-control-them), which I couldn't care less about.

{{ image(src="img/micro/2026-03-11-lenovo-tiny-rackmount-print.webp" )}}

---

## 2026-03-08

Got a Prusa MK4, with the MK4S upgrade kit and a [Sovol SH02](https://www.sovol3d.com/products/sovol-sh02-3d-printing-filament-dryer-box) filament dryer.

{{ image(src="img/micro/2026-03-08-prusa-mk4-luna.webp")}}

The UX is genuinely amazing in comparison to the Ender 3, especially with built-in network connectivity and [PrusaLink](https://help.prusa3d.com/article/prusa-connect-and-prusalink-explained_302608).

{{ image(src="img/micro/2026-03-08-prusa-mk4-printing.webp")}}

If you're in the world of 3D printing, you might be wondering why I didn't get a [Bambu Lab](https://bambulab.com/en) unit. I've considered that option, but Bambu Lab is missing or actively opposing several core qualities that Prusa _does_ have:

- open by design;
- manufactured, owned, and maintained in Europe (Czechia);
- easily repairable, down to individual parts, instead of assemblies.

I will support repairability and openness any day, over the anti-consumer practices \[[1](https://web.archive.org/web/20260207171422/https://itsfoss.com/news/bambu-lab-fiasco/)\] and closedness of Bambu's ecosystem.

---

## 2026-03-07

ESP32-CAM arrived, but unfortunately the camera module is dead on arrival. The experience with ESP32-CAM overall is quite finicky, requires a bit of effort. To be honest, for future projects I might just spend a bit more money, but get a working LAN-only camera right away.

{{ image(src="img/micro/2026-03-07-esp32cam.webp")}}

In other news, my Ender 3 messed up yet another 16h print towards the end of it 🫠. The Ender 3 had a good run since 2018, but upgrading it is just not-viable, and would require replacing most of the printer. Looking at used Prusa printers locally.

---

## 2026-03-06

TIL [sbrin/lopaka](https://github.com/sbrin/lopaka) - a FOSS graphics editor for embedded devices.

Finally got a working 32GB DDR4 SODIMM stick of RAM!

{{ image(src="img/micro/2026-03-06-ram-good.webp")}}

The `pve-01` hypervisor is now maxed out on RAM.

{{ image(src="img/micro/2026-03-06-pve-01-maxed-out.webp") }}

---

## 2026-03-05

Testing yet another set of used 32GB DDR4 SODIMM sticks. One is borked, one is fine. Sending one back.

{{ image(src="img/micro/2026-03-05-memtest.webp") }}

Looking forward to the end of the rampocalypse.

---

## 2026-03-04

Deployed to my homelab:

- [node-feature-discovery](https://github.com/kubernetes-sigs/node-feature-discovery)
- [intel-device-plugins-operator](https://www.intel.com/content/www/us/en/developer/articles/technical/device-plugins-operator.html)

---

## 2026-03-03

TIL about [pv](https://codeberg.org/ivarch/pv), a terminal-based tool for monitoring the progress of data through a pipe. Can do rate limiting as well!

For example, limit the rate of reading `/dev/urandom`:

```sh
# TCP listener
sudo nc -l 9999 | pv --rate >  /dev/null
[90,7KiB/s]

# TCP sender
cat /dev/urandom | pv --rate-limit 100k | nc localhost 9999
4,20MiB 0:00:43 [ 100KiB/s] [
```

Also, got a used stick of RAM for my hypervisor and it has bad regions :cry:. Luckily the sender agreed to take it back.

{{ image(src="/img/micro/2026-03-03-memtest.webp")}}

---

## 2026-03-02

TIL curl can do client-side rate limiting.

```sh
curl --limit-rate 10k https://majabojarska.dev/micro/
```

---

## 2026-03-01

- TIL [lnxd/github-backup](https://hub.docker.com/r/lnxd/github-backup).
- Configured the [Proxmox VE integration for Home Assistant](https://www.home-assistant.io/integrations/proxmoxve/).

---

## 2026-02-28

Continued development of [fibo](https://github.com/majabojarska/fibo) — a showcase, Golang REST API project.

---

## 2026-02-25

TIL [go-size-analyzer](https://github.com/Zxilly/go-size-analyzer)

---

## 2026-02-24

- Refreshing the concepts of Kubernetes networking with [this KubeCon 2024 webinar](https://www.youtube.com/watch?v=Mj04QOqAaJ8)
- Now that [nixpkgs #490142](https://github.com/NixOS/nixpkgs/pull/490142) is merged, I can revisit [upgrading K3s](https://github.com/NixOS/nixpkgs/pull/490914#issuecomment-3910941557).
- TIL [cruster-api](https://github.com/rudoi/cruster-api) (lol).

---

## 2026-02-23

Watching [this webinar about Talos Linux security](https://opensourcesecurity.io/2025/2025-09-talos-andrey-smirnov).

---

## 2026-02-22

- Designing a magnetic mount for the ZG-101ZS ZigBee scene switch.
  - Basing the OpenSCAD design on [model/1057464](https://www.printables.com/model/1057464-openscad-zg-101zs-wall-mount-frame-with-magnets).
- Reading:
  - [kexec — wiki.archlinu.org](https://wiki.archlinux.org/title/Kexec)
  - [NixOS Series 4: "Stateless" Operating System — lantian.pub](https://lantian.pub/en/article/modify-computer/nixos-impermanence.lantian/)
- Fiddling with [Omni](https://github.com/siderolabs/omni).
- Deployed [copyparty](https://github.com/9001/copyparty) to my VPS.

---

## 2026-02-21

- Playing around with [Talos](https://github.com/siderolabs/talos).
- Migrated ESPHome (web) from K8s to HAOS, in order to consolidate all smart home management services into one VM.
- Reading:
  - [Turn Dependabot Off — words.filippo.io](https://words.filippo.io/dependabot/)
  - [Approaches to writing two-sentence journal entries — alexanderbjoy.com](https://alexanderbjoy.com/two-sentence-journal-approaches/)
  - [We Need To Rewild The Internet — noemamag.com](https://www.noemamag.com/we-need-to-rewild-the-internet/)

---

## 2026-02-20

- TIL about [Retrosizer](https://retrosizer.com/?rg-35xx-h:0,0&credit-card:147,2) — a web reference for true retro handheld console sizes.
- The [Anbernic RG35XX series](https://anbernic.com/products/rg35xx-h) has 1GB of RAM and a quad-core 1.5GHz ARM CPU. I think I could squeeze a K3s kubelet into it 🤔. Also, I totally dig transparent cases exposing the internal circuitry. I mean, just look at [this](https://anbernic.com/products/rg35xx-h):
  {{ image(src="/img/micro/2026-02-20-anbernic-rg35xx-h.webp")}}
- TIL there's an active homebrew GBA development community — [gbadev.net](https://gbadev.net/getting-started.html).

---

## 2026-02-19

Assembled the [Sensorbox v2](https://www.printables.com/model/1079858-3d-printer-emission-sensor-array-sensorbox-v2).

{{ image(src="img/micro/2026-02-19-sensorbox-front.webp")}}
{{ image(src="img/micro/2026-02-19-sensorbox-inside.webp")}}

---

## 2026-02-18

- Printing [this Sensorbox internal carrier remix](https://www.printables.com/model/1198155-sensorbox-v2-serial-carrier-remix/files#preview.file.PsYSg). The [original one](https://www.printables.com/model/1079858-3d-printer-emission-sensor-array-sensorbox-v2#preview.file.opLGv) couldn't accomodate the [SCD40](https://sensirion.com/products/catalog/SCD40) CO₂ sensor.
- Reading about the inner workings of the [QEMU Guest Agent](https://wiki.qemu.org/Features/GuestAgent).

---

## 2026-02-17

Reading about the [RED method](https://grafana.com/blog/the-red-method-how-to-instrument-your-services/) to service instrumentation.

Also, an evening with [Leprous](https://leprous.net/) 🤟:fire:

{{ image(src="/img/micro/2026-02-17-leprous.webp")}}

---

## 2026-02-16

- Enabled change grouping for Renovate PRs ([example](https://github.com/majabojarska/infra/pull/29)). The individual click-ops was getting a bit too much.
- Researching PCIe disk controllers for my M920q machine. Found this [LSI Host Bus Adapter (HBA) Power Consumption Comparison](https://www.servethehome.com/lsi-host-bus-adapter-hba-power-consumption-comparison/) from ServeTheHome.
- Re-enabled [kube-prometheus-stack](https://artifacthub.io/packages/helm/prometheus-community/kube-prometheus-stack) in my homelab K3s cluster.
- Choosing the appropriate ESP32-CAM kit for my cat monitoring needs. Planning to print [this antenna case](https://www.printables.com/model/860533-esp32-camera-case), based on [this design](https://www.printables.com/model/801363-esp32-camera-case). I'll have to modify the lens opening to accommodate the 160° lens, which has a 10.1mm diameter.
  {{ image(src="img/micro/2026-02-16-ov2640-160.webp" )}}

---

## 2026-02-15

Published:

- [majabojarska/infra](https://github.com/majabojarska/infra)
- [majabojarska/blog](https://github.com/majabojarska/blog)

---

## 2026-02-14

TIL about the following K9s plugins:

- [KEDA ScaledObject toggle](https://github.com/derailed/k9s/blob/79135a08f8e24e485f68a001feb68e0c879491d6/plugins/keda-toggle.yaml)
- [Flux](https://github.com/derailed/k9s/blob/79135a08f8e24e485f68a001feb68e0c879491d6/plugins/flux.yaml)
- [OpenSSL](https://github.com/derailed/k9s/blob/79135a08f8e24e485f68a001feb68e0c879491d6/plugins/openssl.yaml)

---

## 2026-02-15

Seriously considering building these hot-swap disk bays with Dell Poweredge drive caddies:

- [10" 2x 3.5" HDD](https://makerworld.com/en/models/1400538-10-inch-rack-1u-2-x-3-5-inch-hdd-hot-swap#profileId-2243810)
- [10" 4x 2.5" HDD/SSD](https://makerworld.com/en/models/1648104-10-inch-rack-1u-4x-2-5-inch-hdd-ssd-hot-swap#profileId-1742141)

---

## 2026-02-12

K3s shipped out patch release candidates for the excessive CPU utilization bug on first embedded ETCD cluster ([#13574](https://github.com/k3s-io/k3s/issues/13574)) --- v1.34.4-rc1+k3s1.

---

## 2026-02-11

- Finished updating my resume (find it [here](https://github.com/majabojarska/Resume/blob/main/Maja_Bojarska_CV.pdf)).
- Expanding my [homelab notes](@/writing/homelab-notes.md).

---

## 2026-02-10

Learned about [Typst](https://typst.app/) — a new, markup-based typesetting system. My first impression is the far better UX from the [LaTeX](https://www.latex-project.org/) the academic standard.

---

## 2026-02-09

Updating my resume.

Also, CAT8 cable:

{{ image(src="img/micro/2026-02-09-cat8-cable.webp") }}

---

## 2026-02-04

Upgrading local-path-provisioner in my lab from [v0.0.32](https://github.com/rancher/local-path-provisioner/releases/tag/v0.0.32) to [v0.0.34](https://github.com/rancher/local-path-provisioner/releases/tag/v0.0.34).

[v0.0.33](https://github.com/rancher/local-path-provisioner/releases/tag/v0.0.33) broke compatibility for the `StorageClass.parameters.pathPattern` through [#542](https://github.com/rancher/local-path-provisioner/pull/542), which was later remediated and worked around through [#547](https://github.com/rancher/local-path-provisioner/pull/547/changes#diff-f50d5f4e509fee9b204e5176dc444b2a532be073e11508c45930c71ee7cdf48f) and [#548](https://github.com/rancher/local-path-provisioner/pull/548).

My original `pathPattern` was `{{ .PVC.Namespace }}/{{ .PVC.Name }}`, which is already compliant with the newly proposed safe prefix of `{{ .PVC.Namespace }}/{{ .PVC.Name }}/` — mine was just missing the trailing slash. Even if the internal path-joining implementation has changed, it was safe for me to switch to using the safe prefix as my new, complete `pathPattern`. This however posed two challenges:

- `StorageClass.parameters` are immutable after creation.
- A `StorageClass` cannot be deleted until all of the corresponding PVs are deleted, and so deletion and recreation was out of the picture.

Given the path compatibility, I've decided to add the trailing slash to the `pathPattern` manifest, and just:

```sh
kubectl replace --force --filename storage-class-local-path.yaml
```

Then I committed, confirmed new volumes are being provisioned correctly and called it a day.

---

## 2026-02-03

Deployed [Booklore](https://github.com/booklore-app/booklore) onto my homelab.

---

## 2026-02-01

Accidentally dropped an [Amidon FT140-43](https://amidoncorp.com/ft-140-43/) when taking it off a high shelf. It broke in 4 pieces. I followed [this thread from the EEVblog forum](https://www.eevblog.com/forum/repair/how-to-fix-a-broken-ferrite-core/) and glued it back together with a very thin CA glue. Wrapped in some electrical tape for added stiffness.

I'll admit, it's not the cleanest job, but it's better than nothing. Planning to build a 49:1 unun with two of these.

{{ image(src="img/micro/2026-02-01-ferrite-core.webp") }}

---

## 2026-01-28

Setting up [Renovate](https://github.com/renovatebot/renovate) for my homelab.

- Guide for [setting up a fine-grained token for repo maintenance](https://docs.renovatebot.com/modules/platform/github/#running-using-a-fine-grained-token).

---

## 2026-01-24

- TIL about this [great guide on designing for 3D-Printing – blog.rahix.de](https://blog.rahix.de/design-for-3d-printing/).
- Added new blog sections:
  - [/about](/about)
  - [/cat](/cat)
- Wrote a post on [clock-safe reboots in OpenWRT](@/writing/openwrt-clock-safe-reboot.md)

---

## 2026-01-22

Here's a picture of Luna

{{ image(src="img/micro/2026-01-22-luna.webp" )}}

## 2026-01-20

Second attempt at QSO on the shortwave bands, with an abandoned shipping container's wall used as the antenna. My Xiegu G90's tuner managed to tune the entire 40m amateur band to a SWR < 1.3 (pretty crazy huh). Didn't make a contact this time, presumably due to the waning propagation conditions in the region and lots of active high-power stations.

{{ image(src="img/micro/2026-01-20-40m-xiegu.webp" )}}

Tried to spot the northern aurora borealis caused by the [G4 geomagnetic storm](https://www.swpc.noaa.gov/news/g4-severe-geomagnetic-storm-levels-reached-19-jan-2026). Couldn't see any with the naked eye, saw something resembling the phenomenon through a long-exposure photo taken through my phone's tiny sensor.

{{ image(src="img/micro/2026-01-20-aurora.webp" )}}

---

## 2026-01-19

- A weird SSL cert rotation issue caused one of my PVE nodes to become inaccessible via the web ui. [This PVE forum response](https://forum.proxmox.com/threads/added-ssl-certs-now-cannot-access-web-gui.126208/post-663885) helped me reset to self-signed certs and retry from there. Here's what I did:

  ```sh
  pvenode cert set  /etc/pve/local/pve-ssl.pem  /etc/pve/local/pve-ssl.key -f
  systemctl restart pveproxy
  ```

- TIL ImageMagick can generate photo collages. Here's a 3x3 grid:
  ```sh
  montage 1.png 2.png 3.png 4.png 5.png 6.png 7.png 8.png 9.png \
    -tile 3x3 \
    -geometry +1+1 \
    output.png
  ```
  More details on [_montage_](https://imagemagick.org/script/montage.php).

---

## 2026-01-17

Finished and installed my DIY Kallax-style cabinet. Finally have a place to keep my lab gear neat and tidy.

{{ image(src="img/micro/2026-01-17-cabinet.webp")}}

Lots of love to my friends, who helped and advised me throughout the project :heart:.

---

## 2026-01-11

- Printing the [H1 case](https://www.printables.com/model/1325938-h1-case-for-larger-antennas) for the [Heltec V3](https://heltec.org/project/wifi-lora-32-v3/).
- TIL the `#` character is called an _octothorpe_.

---

## 2026-01-08

Got my own ultrasonic cleaner, to which I have several comments:

- Does a great job at cleaning fine particulates from sanded 3D prints. Plain water worked fine, but I'll have to try adding a surfactant on the next occasion. TL;DR they facilitate cavitation by reducing surface tension, and thus helping water penetrate deeper into cavities.
- EXCRUCIATING NOISES.
- The cat hates it, but tolerates it if I place it behind a closed door in another room.
- The noise is fairly high-pitched (duh), hence easy to further suppress with a blanket stuffed into the remaining gap under the door.

---

## 2026-01-07

Calibrating the [smart-cat-litter-box](https://github.com/majabojarska/smart-cat-litter-box).

{{ image(src="img/micro/2026-01-07-calibrating-cat-litter-box.webp")}}

The above is a time series of my cat doing her business in the litter box. The load cell array detects as low as a ~20g weight difference, which provides enough resolution to detect very minute movement. In the above picture:

1. front paws go in,
2. rear paws go in,
3. turning, digging, searching for a good spot™,
4. _business_,
5. paws burying the _artifact_,
6. cat jumps out, all paws at once.

If only I knew how to build a statistical model to analyze different aspects of these data. Perhaps it's a good reason to study some machine learning and data analysis.

---

## 2026-01-06

Finished printing rack mounts for my friend's homelab. These are the first prints I did on a PEI powder sheet. I'm very happy with how the bottom layers turned out.

{{ image(src="img/micro/2026-01-06-rackmount-prints.webp")}}

---

## 2026-01-04

Testing how far I can go with overhangs at 0.3mm layer height, with a 0.6mm nozzle, before I start a 16 hour print. Skipping supports at 60° would cut down to ~3 hours of print time, not to mention the filament that will otherwise go to waste.

I know, the print is not looking perfect around the digits, but I'm mostly printing functional objects. First and foremost they're supposed to be durable and print reasonably fast. Aesthetics are nice to have, but not really a priority.

{{ image(src="img/micro/2026-01-04-overhang-test.webp")}}

---

## 2026-01-03

- Charging my LiFePO4 battery for the first time. I've built a custom XT60M to banana plug adapter, in order to charge it from my bench PSU.
  Disclaimers:
  1. Generally, XT60F plugs are used for power sources (like a bench PSU, or battery). Conversely, XT60M plugs are used for power sinks (end devices). That is because it's far more difficult to accidentally short an XT60F. However, charging a battery is an acceptable exception to this rule.
  2. LiFePO4 batteries must be first charged with a constant-current (CC) source, until they reach 3,6V per cell. The current must be chosen appropriately to the battery's capacity, best not to exceed 1C. Then, the battery should be topped up with a constant-voltage (CV) source. Sources vary on how long this should take. My battery's BMS takes care of balancing and CV cut-off at the end. RTFM before attempting this on your own!
     {{ image(src="img/micro/2026-01-03-xt60m-bananam-adapter.webp")}}
     {{ image(src="img/micro/2026-01-03-charging-lifepo4.webp")}}
- Trying out a new PEI powder sheet for the print bed.
  {{ image(src="img/micro/2026-01-03-pei-sheet-print.webp")}}
- Working on my home office/workshop cabinet. First time I'm fitting hinges onto a cabinet door.
  {{ image(src="img/micro/2026-01-03-cabinet-hinges.webp")}}
- TIL about [this KORAD lab PSU mod](https://github.com/profi-max/Modern_KORAD) adding networking and far better control features to the _KA3005_ PSUs.

---

## 2025-01-02

- Used an abandoned shipping container on a hill as a makeshift shortwave antenna. Xiegu G90 managed to tune it to SWR < 1.2 across the 40m band. The weather was cold and damp, so I didn't stick around long, by managed to make a QSO with [SN3WWA](https://www.qrz.com/db/SN3WWA).

  {{ image(src="img/micro/2026-01-02-shipping-container-antenna.webp") }}

- Printed some [plastic feet paddings](https://www.printables.com/model/1126958-just-another-50kg-load-cell-holderadapter-with-rub/comments) for the load cells in my [smart-cat-litter-box](https://github.com/majabojarska/smart-cat-litter-box) project. The metal feet were quite noisy at could potentially scratch my floors. Added some felt later on.

  {{ image(src="img/micro/2026-01-02-cat-litter-box-load-cell.webp") }}

---

## 2026-01-01

- Used my balcony's railing as an antenna for shortwave radio reception, on the 80m band. Listened some Polish hams making contacts at night.

  {{ image(src="img/micro/2026-01-01-xiegu.webp" )}}

---

## 2025-12-31

Happy new year :fireworks:!

Participated in the [SP6ZHP](https://www.qrz.com/db/SP6ZHP) SSTV mission. Received a fair amount of the images encoded in [Scottie 1](https://radio.clubs.etsit.upm.es/blog/2019-08-10-sstv-scottie1-encoder/).

The radiosonde reached an altitude of 16km and speeds of over 120km/h – and it's just a hot air balloon! It also got very cold, measuring under -80°C 🥶. It (crash) landed somewhere in Czechia.

{{ image(src="img/micro/2025-12-31-sstv-setup.webp")}}

{{ image(src="img/micro/2025-12-31-sstv-sp6zhp.webp")}}

{{ image(src="img/micro/2025-12-31-radio-sonde-map.webp")}}

---

## 2025-12-27

Reflashing my Tasmota smart plugs with ESPHome. Working out the power measurement quirks.

{{ image(src="img/micro/2025-12-27-bl0937.webp", alt="", position="center") }}

---

## 2025-12-24

Got the scanner up and running. Replaced the funky power connector with a common one with the same PCB footprint, installed the [drivers](https://wiki.archlinux.org/title/SANE/Scanner-specific_problems#Epson_Perfection_1670/2480/2580/3490/3590) ([sane-epson-perfection-firmware](https://aur.archlinux.org/packages/sane-epson-perfection-firmware)), and scanned some objects successfully.

{{ image(src="img/micro/2025-12-24-scanner.webp", alt="", position="center") }}

---

## 2025-12-23

Building a new, Kallax-like cabinet for my office/lab. Same length as a 4x1 Kallax, but downsized in depth and height. Also, much better looking, as it's solid wood 😎.

Shout out to my friend – who shall remain anonymous – for helping me cut the raw materials on a miter saw.

{{ image(src="img/micro/2025-12-23-cabinet-wip.webp", alt="", position="center") }}

---

## 2025-12-22

Got a free document/photo scanner from e-waste – [Epson Perfection 3490 Photo](https://epson.com/Support/Scanners/Perfection-Series/Epson-Perfection-3490-Photo/s/SPT_B11B177011). Disassembling and performing an initial diagnosis.

{{ image(src="img/micro/2025-12-22-scanner-mainboard.webp", alt="", position="center") }}

---

## 2025-12-21

- [smart-cat-litter-box](https://github.com/majabojarska/smart-cat-litter-box)
  - Reworking the ESPHome config to achieve both level-driven and periodic state publishing.
  - Adjusting the OpenSCAD enclosure design.

---

## 2025-12-20

- Starting out with building a custom shelf unit for my home office.

---

## 2025-12-19

- Adopting [SOPS based on age](https://fluxcd.io/flux/guides/mozilla-sops/#encrypting-secrets-using-age) for a narrow part of my Kubernetes GitOps delivery model. The goal here is to try out both [SOPS](https://github.com/getsops/sops) and [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets), and then decide on one. Facilitates dropping [ESO](https://external-secrets.io/), which is great by itself but is not the best solution for my needs at the moment.

---

## 2025-12-17

TIL [molly-guard](https://manpages.ubuntu.com/manpages/focal/man8/molly-guard.8.html) – protects machines from accidental shutdowns/reboots.

> Originally a Plexiglas cover improvised for the Big Red Switch on an IBM 4341 mainframe after a programmer's toddler daughter (named Molly) tripped it twice in one day. Later generalised to covers over stop/reset switches on disk drives and networking equipment. [[1](https://en.wiktionary.org/wiki/molly-guard)]

---

## 2025-12-16

- Deployed [InfluxDB 2](https://github.com/influxdata/helm-charts/tree/master/charts/influxdb2) in my homelab. Hooked up Home Assistant as a data source via the [InfluxDB integration](https://www.home-assistant.io/integrations/influxdb/).
- Deployed the [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) operator in my homelab. This is a potential alternative to using Bitwarden as my secret store, via [ESO](https://external-secrets.io/).
- Printed and installed the mainboard enclosure for the [smart-cat-litter-box](https://github.com/majabojarska/smart-cat-litter-box) project

  {{ image(src="img/micro/2025-12-16-enclosure.webp", alt="", position="center") }}

---

## 2025-12-15

Finished designing the enclosure for my [Smart Cat Litter Box](https://github.com/majabojarska/smart-cat-litter-box) project.

{{ image(src="img/micro/2025-12-15-3d-enclosure.webp", alt="", position="center") }}

---

## 2025-12-14

Wrote a [guide for the ESP-02S/TYWE2S programming jig](https://forum.hswro.org/t/adapter-do-flashowania-modulow-esp-02s-tywe2s/631) that I've built last month ([2025-11-22](#2025-11-22)).

---

## 2025-12-13

Printed some [silica gel containers](https://www.printables.com/model/65922-silica-gel-spool-container/) for drying filament.

{{ image(src="img/micro/2025-12-14-silica-gel-containers.webp", alt="", position="center") }}

Tried using my balcony's railing as an improvised shortwave antenna. It appears it tunes quite nicely on the lower end of the 40m band. I've actually managed to receive an [FT8](https://en.wikipedia.org/wiki/FT8) transmission at around 7.077 MHz.

{{ image(src="img/micro/2025-12-13-balcony-railing-as-antenna.webp", alt="", position="center") }}

---

## 2025-12-10

- Had trouble with word movements in [Kitty](https://github.com/kovidgoyal/kitty) on OSX, found [this fix](https://github.com/kovidgoyal/kitty/issues/838#issuecomment-417455803).
- TIL about [YAPP_Box](https://github.com/mrWheel/YAPP_Box), a parametric, OpenSCAD project box framework.
- Designing an enclosure for the mainboard of my [smart-cat-litter-box](https://github.com/majabojarska/smart-cat-litter-box).

{{ image(src="img/micro/2025-12-10-yapp-enclosure-design.webp", alt="", position="center") }}

---

## 2025-12-09

- Building a [Smart Cat Litter Box](https://github.com/majabojarska/smart-cat-litter-box):
  - Printing [load cell holders](https://www.printables.com/model/157473-load-cell-holder) in order to attach load cells underneath my cat's litterbox :cat:.
  - Assembling the platform.
  - Developing the ESPHome-based firmware.

{{ image(src="img/micro/2025-12-09-load-cell-holder-prints.webp", alt="", position="center") }}
{{ image(src="img/micro/2025-12-09-cat-litter-box-platform-underside.webp", alt="", position="center") }}

---

## 2025-12-08

Finished modding the Xiaomi 3H purifier. Reassembled, added to Home Assistant, works like a charm. I took plenty of notes and will do a write-up about this process.

{{ image(src="img/micro/2025-12-08-esphome-hass-purifier.webp", alt="", position="center") }}

---

## 2025-12-07

Flashing the Xiaomi 3H purifier mainboard with [esphome-miot](https://github.com/dhewg/esphome-miot)

{{ image(src="img/micro/2025-12-07-esphome-purifier.webp", alt="", position="center") }}

---

## 2025-12-05

Volunteered as an instructor at a soldering workshop for children. Taught basic soldering techniques and safety practices to 4 kids, while assembling a blinking PCB bear. I truly hope it piqued their interest in STEM ✨.

{{ image(src="img/micro/2025-12-05-lutowanie.webp", alt="", position="center") }}

---

## 2025-12-01

Gave a guest lecture at Politechnika Wrocławska, on the topics of development environments, CI/CD, containerization and application security.

---

## 2025-11-30

Finished disassembling my [Xiaomi Mi Air Purifier 3H](https://www.mi.com/global/support/article/KA-04677/). I'll probably flash it sometime next weekend.

{{ image(src="img/micro/2025-11-30-xiaomi-3h-purifier-mainboard.webp", alt="", position="center") }}

---

## 2025-11-28

- Migrating my [Tasmota](https://tasmota.github.io/docs/) smart plugs to [ESPHome](https://tasmota.github.io/docs/).
- Made my first QSOs as SP6CAT on the 80m band.

---

## 2025-11-27

Deploying [KEDA](https://keda.sh/) on my homelab cluster. I'll use it with the [Cron scaler](https://keda.sh/docs/2.18/scalers/cron/), in order to scale most of my workloads down to zero replicas during nighttime. The goal here is to reduce power consumption and slightly cut back on the energy bill throughout the year.

TIL that while [CNPG](https://cloudnative-pg.io/documentation/current/) does not support scaling a PostgreSQL cluster to 0 replicas, there is a way to stop the DB's operation safely. It can be done through [declarative hiberation](https://cloudnative-pg.io/documentation/current/declarative_hibernation/). The DB's operation can then be resumed through rehydration (stopping hibernation).

---

## 2025-11-26

- Finally got Zigbee2MQTT working. Still need to finish the Mosquitto deployment for Z2M to not exit on the first failed connection attempt.
- Cleared and flashed my ZigBee dongle with fresh firmware install. Zigbee2MQTT was having issues before that, and now it just works.
  - This will be a cool writeup, adding to my list.

---

## 2025-11-25

- Deploying [Zigbee2MQTT](https://www.zigbee2mqtt.io/) and [Mosquitto](https://mosquitto.org/).
- TIL:
  - [rss-bridge](https://github.com/RSS-Bridge/rss-bridge) – _The RSS feed for websites missing it_.
  - Borgmatic supports intermittently available servers and removable devices by design – [docs link](https://torsion.org/borgmatic/how-to/backup-to-a-removable-drive-or-an-intermittent-server/).

---

## 2025-11-24

Received my first batch of ZigBee devices for home automation. Yet to setup [Zigbee2MQTT](https://www.zigbee2mqtt.io/) and the [Mosquitto](https://mosquitto.org/) broker.

{{ image(src="img/micro/2025-11-24-env-sensor.webp", alt="", position="center") }}

---

## 2025-11-23

Jailbroke [TYWE2S](https://developer.tuya.com/en/docs/iot/wifie2smodule?id=K9605u79tgxug)-based, Tuya-only smart plugs into local-only, ESP-based ([ESP8285](https://documentation.espressif.com/0a-esp8285_datasheet_en.html)), Tasmota smart plugs. I will be migrating these to [ESPHome](https://esphome.io/) later on, as that's my preferred ecosystem. Tasmota was just the first thing I happened to flash successfully on the day before :grin:.

{{ image(src="img/micro/2025-11-23-esp02s-plug-soldering.webp", alt="", position="center") }}
{{ image(src="img/micro/2025-11-23-tasmota-web-ui.webp", alt="", position="center") }}

---

Disassembling my [Xiaomi Mi Air Purifier 3H](https://www.mi.com/global/support/article/KA-04677/) in order to jailbreak the device and allow LAN-only operation via [esphome-miot](https://github.com/dhewg/esphome-miot/wiki/Xiaomi-Mi-Air-Purifier-3H).

This [disassembly video on YouTube](https://www.youtube.com/watch?v=_rC2a6l0M2k) helps a lot, but I got stuck on prying open some of the deeper-seated tabs. Ordered some metal spudgers to get this done in a few weeks time.

---

## 2025-11-22

Building a custom [ESP-02S](https://templates.blakadder.com/ESP-02S.html)/[TYWE2S](https://developer.tuya.com/en/docs/iot/wifie2smodule?id=K9605u79tgxug) flashing adapter. The device is based on [Odani's design](https://www.thingiverse.com/thing:5679533), but I couldn't get the pogo pin housing to print accurrately enough on a 0.4mm nozzle, for the pogo pins to fit properly. Despite many attempts to tweak the model, the resulting holes were either ill-fitting, or not durable enough. The pins would eventually work their way out as the material gradually fatigued, causing the pins to lose contact with the PCB.

Luckily a friend from the [Hackerspace](https://hswro.org/) – who's a CNC machinist – saved the day by machining a fitting equivalent from a harder material.

This was my first hands-on encounter with [pogo pins](https://en.wikipedia.org/wiki/Pogo_pin). They're great, but also quite delicate. Just holding them with pliers, while attempting to press-fit into a housing, can block the movement of the sprint-loaded mechanism, or at least cause it to not glide as smoothly. I'll definitely be getting some of these for my electronics lab.

{{ image(src="img/micro/2025-11-22-esp02s-adapter.webp", alt="", position="center") }}

I will be making an in-depth post about this, once I take better pictures of the setup.

---

## 2025-11-21

- Figuring out how to flash an [ESP-02S](https://templates.blakadder.com/ESP-02S.html), the same form factor, electrically compatible replacement (for the most part), for a [TYWE2S](https://tasmota.github.io/docs/Pinouts/#tywe2s).
  - This [programming jig by Odani](https://www.thingiverse.com/thing:5679533) seems promising.
- Playing around with [agenix](https://github.com/ryantm/agenix) and [Tailscale](nixos.wiki/wiki/Tailscale) configuration on a NixOS node.

---

## 2025-11-20

- Upgraded Immich to 2.3.1, as 2.2.3 happened to have a regression which cause the browser tab to become unresponsive.
- Configured iGPU PCIe passthrough into my Kubernetes VM, and configured HW acceleration on Jellyfin.

---

## 2025-11-19

I'm now officially a licenced ham radio amateur!

{{ image(src="img/micro/2025-11-19-callsign-sp6cat.webp", alt="", position="center") }}

Looking forward to making my first QSO 🥳.

---

## 2025-11-15

- Upgraded Immich to 2.2.3, hit issues with startup, reporting errors relating to the pgvecto.rs to VectorChord migration. Followed the [TrueCharts migration guide](https://trueforge.org/truetech/truecharts/charts/stable/immich/migrate-to-vectorchord/) to resolve this issue.
- Wrote down some [notes on ZFS](@/writing/zfs-notes.md)

---

## 2025-11-13

Deployed [stakater/Reloader](https://github.com/stakater/Reloader) to my K3s cluster.

Fixed the network switch sag:

{{ image(src="img/micro/2025-11-13-network-switch-sag-pre-fix.webp", alt="", position="center") }}
{{ image(src="img/micro/2025-11-13-network-switch-sag-post-fix.webp", alt="", position="center") }}

---

## 2025-11-12

I've completed my main server's disk pool rework. Ended up doing a ZFS mirror (2 disks) for critical data, and then simple ext4 for data I can afford to lose — re-download or re-rip from CDs. Learned many lessons along the way, most notably:

- ZFS RAID-Z is as slow as a single disk for both reading and writing, as no two disks contain the same data (stripes, parity). Reportedly it can also butcher disks pretty fast.
- [`rclone copy`](https://rclone.org/commands/rclone_copy/) does _not_ persist file permissions and ownership metadata, even if `--metadata` is used (that persists modification times), and even if both the source and target filesystems are the same kind. Use `rsync` when in need of preserving original file ownership and permissions. Had to restore my offsite backup to get the original metadata back.
- PSU issues can manifest as slower disk speeds (slower response times) and intermittent, but recoverable dropouts. Switching from a 65W, to a 135W PSU miraculously solved what I initially suspected to be disk/controller issues. Turns out adding the 3rd disk pushed the smaller PSU right at around its limit.

---

## 2025-11-11

My network switch rackmount is sagging a bit, presumably due to the extended low heat coming off of the machine right below it.
I've desiged a simple frame that wedges right into the existing mount, straightening the whole assembly back up.

{{ image(src="img/micro/2025-11-11-slicer-preview.webp", alt="", position="center") }}

---

## 2025-11-10

Got a ZigBee coordinator dongle for free (antenna too)!

Need to order some sensors now :grin:.

{{ image(src="img/micro/2025-11-10-zigbee-coordinator.webp", alt="", position="center") }}

---

## 2025-11-09

- Re-provisioning my main hypervisor's storage to have a PVE-managed zpool.
  - PVE has really nice [documentation](https://pve.proxmox.com/wiki/Performance_Tweaks) on storage performance tweaks.
  - Saving this [ZFS tuning cheat sheet by JRS Systems](https://jrs-s.net/2018/08/17/zfs-tuning-cheat-sheet/) so I can find it more easily in the future.
- TIL about [esphome-miot](https://github.com/dhewg/esphome-miot), I'll be jailbreaking my purifier soon.

---

## 2025-11-08

Backing up my whole `storage` ZFS pool from `kube-01` to the `nas` host, in preparation for a switch from a ZFS mirror (2x1TB) to RAID-Z (3x1TB striped).
The `kube-01` host is a guest on the `pve-01` hypervisor, and was originally created via a lift-n-shift (sort of) from a bare metal installation, and it still manages its own zpool, with the disks mounted via QEMU device passthrough.
I want to move away from this architecture, as it's very limiting:

- The zpool is locked and available to a single host only.
- The guest VM crashes and or/cannot start if a disk goes down. This is sort of good, as no further wear is put on the pool, but I do frequent backups need my service dang it!

So the general idea is to have all zpools in my lab managed by the hypervisor, and expose the datasets as emulated storage devices, managed by Proxmox. The VM only sees a SCSI/SATA interface.

---

## 2025-11-02

- Learning Rust
- Researching o11y options for my Netgear [GS308Ev4](https://www.netgear.com/business/wired/switches/plus/gs308e/) switch:
  - [ha-netgear-plus](https://github.com/ckarrie/ha-netgear-plus) – HomeAssistant integration
  - [py-netgear-plus](https://github.com/foxey/py-netgear-plus) – Python library
  - [netgear-gs308e-exporter](https://github.com/AmoVanB/netgear-gs308e-exporter) – Prometheus exporter
    - Scrapes the web UI, which isn't great, given [NSDP](https://en.wikipedia.org/wiki/Netgear_Switch_Discovery_Protocol) is well-documented by now, and has good library support ([go-nsdp](https://en.wikipedia.org/wiki/Netgear_Switch_Discovery_Protocol)).
  - [prosafe_exporter](https://en.wikipedia.org/wiki/Netgear_Switch_Discovery_Protocol) – actively maintained, written in Rust :crab:

---

## 2025-11-01

TIL:

- About the Linux [SysRq module](https://www.kernel.org/doc/html/latest/admin-guide/sysrq.html).
- Zola supports [Markdown footnotes](https://www.markdownguide.org/extended-syntax/#footnotes).

I'm thinking it would be nice to have calendar-like means of navigation for the devlog. Perhaps something like a GitHub commit graph or a view of the month, with colored blocks on days with a devlog entry, and hyperlinks to the corresponding section on each of the blocks.

---

## 2025-10-31

🕯️👻🕸️🎃🧛

---

## 2025-10-30

Upgraded the firmware on my Netgear GS308Ev4 switch (v1.0.1.3 → v1.0.1.9).

---

## 2025-10-29

TIL about Python [MappingProxyType](https://docs.python.org/3/library/types.html#types.MappingProxyType), as a way to make tidy, actually read-only, dict-like objects.

Wrote a post about it – [Read-only dictionaries with MappingProxyType](@/writing/mapping-proxy-type.md).

---

## 2025-10-26

- Working (pro-bono) on documenting the server infrastructure of [Hackerspace Wrocław](https://hswro.org/).
- Printing yet another [Asometech PD PSU rack mount](https://www.printables.com/model/1301563-asometech-140w-pd-psu-10-rack-mount) for my friend.
- Reading [OPNsense CARP configuration docs](https://docs.opnsense.org/manual/how-tos/carp.html). I'm coming to the conclusion this is too much of a hassle for my homelabbing needs. I'll just stick with keeping backups on a secondary hypervisor, should my main hypervisor fail, bringing the OPNsense guest VM down with it.
- Deployed [n8n](https://n8n.io/) to my homelab.

Here's a cat picture:

{{ image(src="img/micro/2025-10-26-lunlun.webp", alt="", position="center") }}

---

## 2025-10-25

- TIL [foundObjects/pve-nag-buster](https://github.com/foundObjects/pve-nag-buster/)
- TIL The US military used turd-shaped seismic intrusion detectors, equipped with VHF and/or UHF transmitters [1](https://radiomuseum.org/r/military_seismic_intrusion_detector_sid_radio_transmitter.html).

---

## 2025-10-24

- Bootstrapped my Rust REST API project.
- Watching [Rust Talks by No Boilerplate](https://www.youtube.com/playlist?list=PLZaoyhMXgBzoM9bfb5pyUOT3zjnaDdSEP).

---

## 2025-10-23

Researching Rust web frameworks for a simple backend project. Figured I'd use this as an opportunity to learn some Rust. [tokio-rs/axum](https://github.com/tokio-rs/axum) and [tamasfe/aide](https://github.com/tamasfe/aide) look promising.

---

Deployed [ArchiveBox](https://github.com/ArchiveBox/ArchiveBox) onto my homelab and then removed it after I saw how half-baked this software is.
Great idea, but the implementation needs more work, and the project seems to be barely maintained at this point.

---

## 2025-10-22

TIL OPNsense can not only work in [HA mode](https://docs.opnsense.org/manual/hacarp.html) (fail-over) via [CARP](https://en.wikipedia.org/wiki/Common_Address_Redundancy_Protocol), but it also ensures there's only one [PPP](https://en.wikipedia.org/wiki/Point-to-Point_Protocol) interface actively connected at any given time (the master). I happen to be authenticating into my ISP's uplink via [PPPoE](https://en.wikipedia.org/wiki/Point-to-Point_Protocol_over_Ethernet), which qualifies as a derivative of PPP.

The way I'm currently prepared for a fail-over, is by having a relatively recent clone of my main OPNsense VM on a second hypervisor, sitting offline. It's ready to power up within a couple minutes, in case the current one fails. Reworking this to a setup base on the native HA capabilities will definitely save me some work.

---

Shout out to [stakater/Reloader](https://github.com/stakater/Reloader), which triggers automatic K8s workload rollouts, whenever any of the referenced `Secrets` or `ConfigMaps` are updated.

Per the docs, you just need to add this annotation to your workload (not to be confused with the Pod template):

```yaml
kind: Deployment
metadata:
  name: my-app
  annotations:
    reloader.stakater.com/auto: "true"
```

Supports more granular triggers if needed (kind, name).

## 2025-10-21

TIL about [The Human Only Public License](https://frederic.vanderessen.com/writing/hopl/).

---

TIL about [topolvm](https://github.com/topolvm/topolvm), a persistent local storage CSI plugin, backed by LVM.

- Could be considered an alternative to [rancher/local-path-provisioner](https://github.com/rancher/local-path-provisioner) (LPP).
- It's capacity aware, while LPP is not.
- (Un)fortunately I run ZFS, and don't intend to switch, while topolvm requires LVM2 on top of ext4, xfs, or btrfs.

---

Found this amazing collection of die shot photos over at [happytrees.org](https://happytrees.org/dieshots/). Here's an Intel Xeon MP Gallatin A0 (130nm) ✨:

{{ image(src="img/micro/2025-10-21-die-shot-happytrees-org.webp", alt="", href="https://happytrees.org/dieshots/File:Intel_Xeon_MP_(Gallatin_A0_130nm)2.jpg", position="center") }}

---

## 2025-10-20

- Deploying [Renovate](https://docs.renovatebot.com/) onto my homelab.

---

## 2025-10-19

- Working on the Helm chart for Bitwarden CLI – [majabojarska/bitwarden-cli-helm](https://github.com/majabojarska/bitwarden-cli-helm).

---

## 2025-10-18

- TIL about [glow](https://github.com/charmbracelet/glow), the CLI Markdown renderer.
- Learned about [this magnificent application of modern technology](https://meow.camera) (_meow_).
- Attended [_End of 10_](https://mobilizon.pl/events/75d89fcd-0af5-4028-a921-0b9cac70468c) at the [Wrocław Hackerspace](https://hswro.org/).
  Helped a stranger continue using their Win 10 laptop by migrating it to Linux. They opted for [Fedora Gnome edition](https://fedoraproject.org/workstation/) (nice choice!).

{{ image(src="img/micro/2025-10-18-hs-wro.webp", alt="", position="center") }}

---

## 2025-10-17

- **The first release of [bitwarden-cli-docker](https://github.com/majabojarska/bitwarden-cli-docker) is out 🎉!**
- TIL about [asciiflow](asciiflow.com), the ASCII diagramming software.

---

I've been setting up a couple new repos recently, and the UX around adding a GH workflow to required status checks **makes me wanna bite the designer's ankles.**

- The "Add checks" search doesn't list any known (and already executed) GH workflows.
- You need to search for the job's name for it to appear on the list.
- Searching for the workflow's name does NOT work. Meaning, I need to match the exact **job name** starting characters in my search query, in order for the job to appear on the list to select from.

{{ image(src="img/micro/2025-10-17-spongebob-screaming-inside.webp", alt="", position="center") }}

---

## 2025-10-16

Kicked off work on my [Bitwarden CLI Docker image](https://github.com/majabojarska/bitwarden-cli-docker). A [Helm chart](https://github.com/majabojarska/bitwarden-cli-helm) will follow up.

---

## 2025-10-15

Upgraded to [Immich major version 2](https://github.com/immich-app/immich/releases/tag/v2.0.1).

---

## 2025-10-14

- Upgraded my PVE 8.4 nodes [to major version 9](pve.proxmox.com/wiki/Upgrade_from_8_to_9).
- TIL about [deb822](https://manpages.debian.org/trixie/dpkg-dev/deb822.5.en.html).

---

## 2025-10-12

Recently I've upgraded to [Gnome](https://www.gnome.org/) 49 and one my extensions stopped working. However, it looks like it's working just fine once the extension version validation is disabled. Here's how you can change the config:

```sh
# Read current
dconf write /org/gnome/shell/disable-extension-version-validation

# Disable extension version validation
dconf write /org/gnome/shell/disable-extension-version-validation true
```

---

## 2025-10-09

Went to [KCD Warsaw 2025](https://community.cncf.io/events/details/cncf-kcd-warsaw-presents-kcd-warsaw-2025/).

I can recommend the [KubeEdge](https://kubeedge.io/) presentation (once the recording comes out). I still have some reservations in regard to the suitability of using first-class Kubernetes objects for implementing edge device management (think IoT sensors). However, I'll need to educate myself better on the problem domain, before I'm able to form an opinion. Regardless, it was a good presentation!

{{ image(src="img/micro/2025-10-09-kcd-warsaw-2025-kubeedge.webp", alt="", position="center") }}

Another talk I found interesting was about [driving a major shift in OpenTelemetry Logs](https://github.com/pellared/otel-logs-talk) by [pellared](https://github.com/pellared). Also TIL about [Slidev](https://sli.dev/) – a markdown-based slide renderer.

{{ image(src="img/micro/2025-10-09-otel-logs-talk.webp", alt="", position="center") }}

Here's my swag haul 😎

{{ image(src="img/micro/2025-10-09-kcd-warsaw-2025-swag.webp", alt="", position="center") }}

---

## 2025-10-07

Printed and assembled another one [Asometech PD PSU rack mount](https://www.printables.com/model/1301563-asometech-140w-pd-psu-10-rack-mount) for my friend.

{{ image(src="img/micro/2025-10-07-print-1.webp", alt="3D printed rack mount for PSU", position="center") }}

---

## 2025-10-01

TIL `git log` supports limiting by date, e.g.:

```sh
git log --since 'Dec 31 2024' --until '2025-05-01'
```

See [commit limiting](https://git-scm.com/docs/git-log#_commit_limiting) docs for more details!

---

## 2025-09-30

Passed my ham radio exam 🎉! The privileges of my license will be the equivalent of the [USA FCC General class](https://www.fcc.gov/wireless/bureau-divisions/mobility-division/amateur-radio-service).

Thinking about callsigns now.

---

## 2025-09-21

Finished my cable hanger. Finally got an easily-accessible place to store cables without tangling them together!

Kudos to _b2vn_ for the [OpenSCAD parametric model](https://www.thingiverse.com/thing:4089728).

{{ image(src="img/micro/2025-09-21-cable-holder.webp", alt="Cable hanger.", position="center") }}

---

## 2025-09-20

Printing [elements](https://www.thingiverse.com/thing:4089728) for my wall-mounted cable hanger.

---

## 2025-09-18

TIL you can calibrate your oven by using the melting point of sucrose as a temperature reference [[1](https://www.cookingforgeeks.com/blog/writing/the-sweet-way-to-calibrate-your-oven/)].

---

## 2025-09-17

Noticed my Immich instance pulls the smart search ML model sometime after every restart of the ML service Pod. To be precise, the download totals to ~700MB, and is pulled upon receiving the first smart search query, which understandably, requires the ML model to perform the inferencing.

Turns out that the [chart's default](https://github.com/trueforge-org/truecharts/blob/9ee3083da1c07e3b8048e41fc3dcfe78c8b30057/charts/stable/immich/values.yaml#L73) was to mount the ML cache in an [emptyDir](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir) volume, which is fresh (and clean) for every new Pod. I've since replaced it with a proper SSD-backed PVC. Now smart search kicks in way faster after an Immich rollout.

While searching about the ML cache, I found Immich's [recommendations for running as a non-root user](https://immich.app/docs/FAQ/#how-can-i-run-immich-as-a-non-root-user). In my case, matplotlib was defaulting to caching its config to `/tmp/...`, since it couldn't write to `/.config`.

```sh
[09/18/25 21:58:46] WARNING  mkdir -p failed for path /.config/matplotlib:
                             [Errno 13[] Permission denied: '/.config'
[09/18/25 21:58:46] WARNING  Matplotlib created a temporary cache directory at
                             /tmp/matplotlib-urrteabo because there was an issue
                             with the default path (/.config/matplotlib); it is
                             highly recommended to set the MPLCONFIGDIR
                             environment variable to a writable directory, in
                             particular to speed up the import of Matplotlib and
                             to better support multiprocessing.
```

I've got no more startup warnings after applying the recommendations.

```sh
[09/18/25 20:57:53] INFO     Starting gunicorn 23.0.0
[09/18/25 20:57:53] INFO     Listening at: http://[::[]:10003 (8)
[09/18/25 20:57:53] INFO     Using worker: immich_ml.config.CustomUvicornWorker
[09/18/25 20:57:53] INFO     Booting worker with pid: 9
[09/18/25 20:57:58] INFO     Started server process [9[]
[09/18/25 20:57:58] INFO     Waiting for application startup.
[09/18/25 20:57:58] INFO     Created in-memory cache with unloading after 300s
                             of inactivity.
[09/18/25 20:57:58] INFO     Initialized request thread pool with 5 threads.
[09/18/25 20:57:58] INFO     Application startup complete.
```

---

## 2025-09-15

The Tailscale/NixOS issue from [2025-09-07](#2025-09-07) has been [fixed upstream](https://github.com/tailscale/tailscale/issues/16966#issuecomment-3291890894), applied the fix on my infra successfully.

---

## 2025-09-14

Fixing the stuck lidar drive in my robot vacuum. I'll make a short post out of this.

{{ image(src="img/micro/2025-09-14-lidar.webp", alt="Lidar unit in Roborock Q7 Max.", position="center") }}

---

## 2025-09-11

- Improving my [Homepage](https://gethomepage.dev/) dashboard.
- Studying for the ham radio exam.
- Should I try switching to Neovim 🤔?

---

## 2025-09-10

- Quick homelab maintenance, updates.

---

## 2025-09-09

- Studying for my ham radio exam. It's just a couple weeks away!
- TIL the `CIVIL` mnemonic for phase differences between current and voltage, in capacitive and inductive resonant circuits. See [this video (16:55)](https://youtu.be/yEG6pKUdIlg?si=2DZxEu1hNm9Ih3CV&t=1015) from EEVblog Dave. TL;DR:
  - In capacitive (`C`) resonant circuits (`I`), current leads voltage (`V`).
  - Voltage (`V`) leads current (`I`) in inductive (`L`) resonant circuits.

---

## 2025-09-08

- Read this publication: [Federated Systems – Jeremy Rubin (2015)](https://www.mit.edu/~jlrubin/public/pdfs/federation.pdf). Here are my key takeaways:
  - Federated systems are fully recursive. Each federated system can contain (be composed of) other federated systems.
  - Composability is king. Aiming to solve a single problem helps make the system composable. See DNS, HTTP, SMTP, XMPP.
  - Solve large-scale problems centrally, and federate the small-scale ones.
  - Customizability is desirable, but can break compatibility. If needed, seek to make it composable, and constrain the system to prevent strong divergence between clients.
  - Interoperability is key, but it's possible to overdo it (_Friendica_ vs _diaspora\*_).
  - Don't rely on the users' generosity to keep the system afloat, because it can abruptly run short. Have a business model for providers.
  - McDonald's is actually a federated system (lol).

---

## 2025-09-07

Wee infra maintenance. Pulled in the in-flight patch for current Tailscale kernel regression issues in NixOS – [#16966](https://github.com/tailscale/tailscale/issues/16966#issuecomment-3239543750):

```nix
  nixpkgs.overlays = [(_: prev: {
    tailscale = prev.tailscale.overrideAttrs (old: {
      checkFlags =
        builtins.map (
          flag:
            if prev.lib.hasPrefix "-skip=" flag
            then flag + "|^TestGetList$|^TestIgnoreLocallyBoundPorts$|^TestPoller$"
            else flag
        )
        old.checkFlags;
    });
  })];
```

---

## 2025-09-06

- Troubleshooting homepage service/widget state issues. Turns out there's a known limitation in regard to service/group name uniqueness – [discussion #5756](https://github.com/gethomepage/homepage/discussions/5756).
- [TIL](https://dynomight.net/links-3/#:~:text=%286%29%20Text%20fragment%20links) you can link to _any_ text on _any_ page, and (most) modern browsers support it! This is a web feature called ["Text fragments"](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Fragment/Text_fragments). You can even define a suffix/prefix to constrain the query with 🤯!
- > [Optimize for thinking](https://dynomight.net/paper/#:~:text=Optimize%20for%20thinking)

---

## 2025-09-05

Performed stress testing of my [ham radio PSU](@/writing/ham-radio-psu.md) under thermal vision. Used a 50Ω dummy load to sink the transceiver's antenna output.

{{ image(src="img/micro/2025-09-05-thermal-dummy-load.webp", alt="Thermal vision view of dummy antenna load.", position="center") }}

The PSU performed well under a continuous ~6A load. Funnily enough, the bright spot on the photo below is a 510Ω resistor, dropping the voltage for the standby status LED. It drops ~10V at 20mA, resulting in 0,2W of total power dissipated as heat. Since it's a 1/4W resistor, it's operating within spec, and the temperature eventually stabilizes around 54°C in room temperature conditions, which is totally safe.

{{ image(src="img/micro/2025-09-05-thermal-psu.webp", alt="Thermal vision view of my diy ham radio PSU.", position="center") }}

---

## 2025-09-04

- Rolled out [FreshRSS](https://www.freshrss.org/) and [Miniflux](https://miniflux.app/) to my homelab. I'll be trying both out and will choose the one I like better by next Sunday.
- Creating graphics for my hackerspace's next SSTV radiosonde event. This one will be themed around the beloved cat that hangs around the workshop, named Komódka (after Commodore 64). Learned a lot of Inkscape today, it'sw pretty neat!
- Trying to figure out why my Calibre-web instance sometimes just fails to ingest a book.

{{ image(src="img/micro/2025-09-04-komodka-sstv.webp", alt="Komódka SSTV image.", position="center") }}

---

## 2025-09-03

Trying out the [Nagoya UT-108UV](https://www.nagoya.com.tw/en/product-384544/UT-108UV.html) antenna on 2m and 70cm bands.

---

## 2025-09-02

Working on the [ham radio PSU post](@/writing/ham-radio-psu.md).

---

## 2025-08-31

Playing around with [SSTV](https://en.wikipedia.org/wiki/Slow-scan_television). Only at the audio level for now, yet to transmit the first Luna (the cat) on the amateur bands.

{{ image(src="img/micro/2025-08-31-luna-sstv-android.webp", alt="Luna pondering upon the network cable tester.", position="center") }}

---

## 2025-08-30

- Doing a bunch of homelab maintenance tasks – checks, backups, upgrades.
- Upgrading OpenWRT on my [TP-Link Archer C6 v2](https://openwrt.org/toh/tp-link/archer_c6_v2), from old stable [23.05](https://openwrt.org/releases/23.05/start) to [24.10](https://openwrt.org/releases/24.10/start). Reportedly, the 5GHz radio issues are fixed with [24.10.2](https://openwrt.org/releases/24.10/notes-24.10.2).
- Hit this [tailscale issue (#16966)](https://github.com/tailscale/tailscale/issues/16966) on my NixOS setup. Kudos to [@tetov](https://github.com/tetov) for providing [a workaround](https://github.com/tailscale/tailscale/issues/16966#issuecomment-3239543750).

{{ image(src="img/micro/2025-08-30-rj45-cable-tester.webp", alt="Luna pondering upon the network cable tester.", position="center") }}

---

## 2025-08-29

Spent the day operating the [HF0CEBULA](https://www.qrz.com/db/HF0CEBULA) special event ham radio station, which was active for the duration of [Cebula Camp 2025](https://cebula.camp/en). I've made approx. 20 QSOs on the 2m band, which I'm quite proud of – the station made even more QSOs in total that day. Ironically, I think there was more interest in the station's operation (and ham radio in general) on-site from the attendees, than remotely, over the ham frequencies. Good times!

{{ image(src="img/micro/2025-08-29-cebulacamp.webp", alt="HF0CEBULA special event station.", position="center") }}

---

## 2025-08-27

- Reading about the music analysis and clustering algorithms in [AudioMuse-AI](https://github.com/NeptuneHub/AudioMuse-AI).
- Connecting my cloud VPS to the homelab via Tailscale.
- Deploying a fresh instance of Prometheus and Grafana in the cloud. Used to have these on my K3s cluster, but it's not the best design in case of K3s issues.

## 2025-08-26

Spent the afternoon on 20/40M bands at the SP6PWT radio club. Operated the [Yaesu FT-710](https://www.yaesu.com/product-detail.aspx?Model=FT-710&CatName=HF%20Transceivers/Amplifiers). Made a couple successful QSOs: `IU1RVT`, `SO8DON`, `ED5FS8`, `IT9DOR`.

{{ image(src="img/micro/2025-08-26-sp6pwt.webp", alt="Making shortwave contacts at the SP6PWT radio club.", position="center") }}

## 2025-08-24

Today it's just logs, without the dev.

{{ image(src="img/micro/2025-08-24-forest-logs.webp", alt="Wooden logs in the mountains.", position="center") }}

## 2025-08-23

- TIL about [exportify](https://github.com/watsonbox/exportify), an export/backup tool for Spotify playlists.
- Troubleshooting invalid behavior of the [Tailscale widget](https://gethomepage.dev/widgets/services/tailscale/), when multiple instances are spawned in the same group.
- Filed an issue with the Homepage project, regarding documentation site breakage – [discussions/5707](https://github.com/gethomepage/homepage/discussions/5707).

---

## 2025-08-21

Playing around with [Homepage](https://github.com/gethomepage/homepage) sources. Experimenting with feature enhancements for the [Tailscale widget](https://gethomepage.dev/widgets/services/tailscale/).

---

## 2025-08-20

- Made a small docs contrib to the Truecharts Homepage Helm chart — [#38666](https://github.com/trueforge-org/truecharts/pull/38666)
- Adding even more pretty lil' widgets to my Homepage instance.

In case you wondered, here's how you can escape environment variable interpolation in [Homepage configs](https://gethomepage.dev/installation/docker/#using-environment-secrets), within Helm manifests:

```yaml
              - Immich:
                  icon: immich.svg
                  href: {{`"{{HOMEPAGE_VAR_IMMICH_URL}}"`}}
                  widget:
                    type: immich
                    url: {{`"{{HOMEPAGE_VAR_IMMICH_URL}}"`}}
                    key: {{`"{{HOMEPAGE_VAR_IMMICH_API_TOKEN}}"`}}
                    version: 2
```

---

## 2025-08-19

- Reworking my [NixOS](https://nixos.wiki/) [iptable](https://linux.die.net/man/8/iptables) firewall rules to accomodate my Kubernetes [metrics-server](https://github.com/kubernetes-sigs/metrics-server) with [Flannel](https://github.com/flannel-io/flannel), on top of [K3s](https://k3s.io/), without the built-in, [kube-router](https://www.kube-router.io/) based [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) handling.

---

## 2025-08-18

- Adding pretty lil' widgets to my [Homepage](https://gethomepage.dev/) instance.
- Learned about this cool dot matrix printer font, the [EPSON MX-80](https://mw.rat.bz/MX-80/) — courtesy of Michael Walden.
- Learned about ESO, the project which I've recently deployed to my homelab, is experiencing serious [team capacity issues](https://github.com/external-secrets/external-secrets/issues/5084). I'm seriously considering signing up as a maintainer, but still need to weigh my priorities.

---

## 2025-08-17

- Figured out why my K8s metrics server workload started failing recently — this will be a nice short post.
- Deploying [Homepage](https://gethomepage.dev/).
- Deploying Grafana, Prometheus and Node Exporter to my VPS (on [NixOS](https://nixos.org/)). Kudos to [Xe Iaso](https://xeiaso.net/blog/prometheus-grafana-loki-nixos-2020-11-20/) for this guide!

---

## 2025-08-16

- Migrated my Kubernetes secrets to [ExternalSecrets](https://external-secrets.io/latest/api/externalsecret/) (tokens, passwords, logins, etc.).
- Added the [Flannel CNI](https://github.com/flannel-io/flannel) to my Kubernetes cluster.
- Figuring out a better approach to homelab monitoring.
  - I'll probably migrate Prometheus and Grafana off of the homelab, onto the cloud VPS. That's where I plan to host my alerting system, so it makes sense to keep things close.
  - [metrics-server](https://github.com/kubernetes-sigs/metrics-server) is acting up on my cluster, looking into it.
- Added some nicer CSS transitions to the blog.

---

## 2025-08-15

Finished deploying [ESO](https://external-secrets.io/latest/) with [Bitwarden integrations](https://external-secrets.io/latest/examples/bitwarden/). That Bitwarden guide is severely outdated, so I'm already planning to improve it.

After some initial `NetworkPolicy` shenanigans, I got my first `ExternalSecret` provisioned successfully, from the now Kube-connected Bitwarden Vault. I'm gradually migrating homelab secrets over there.

{{ image(src="img/micro/2025-08-16-eso-css.webp", alt="ClusterSecretStore K8s resource list", position="center") }}

I'll probably also roll my own Docker image sources (and builds) for the Bitwarden CLI. Currently I've manually built a custom image, based off of [charlesthomas/bitwarden-cli](https://github.com/charlesthomas/bitwarden-cli). I've submitted some improvements to it in the past, but the maintainer generally isn't very responsive. Once I create my own sources from scratch, the image will be exactly how I need it. Can't promise I'll respond quicker, but I'll definitely make time to intake repo activities once or twice per week. Fingers crossed, hehe 🤞.

And finally, since Bitwarden has access to sensitive data, it'd be nice to have the images signed. That's a good opportunity for hands-on experience with [sigstore/cosign](https://github.com/sigstore/cosign).

---

## 2025-08-12

Deploying [External Secrets Operator](https://external-secrets.io/latest/).

---

## 2025-08-11

Deploying the [Arr stack](https://wiki.servarr.com/).

---

## 2025-08-10

Visited [SP6PWT](https://www.qrz.com/db/SP6PWT), the Student Radio Club of the [Wroclaw University of Science and Technology](https://pwr.edu.pl/en/).

{{ image(src="img/micro/2025-08-10-sp6pwt.webp", alt="SP6PWT radioamateur club", position="center") }}
{{ image(src="img/micro/2025-08-10-sp6pwr-antennas.webp", alt="SP6PWT radioamateur club — part of the antenna system", position="center") }}

---

## 2025-08-07

Learning about [PostGIS](https://postgis.net/) and [Leaflet](https://leafletjs.com/).

---

## 2025-08-05

Figuring out Intel iGPU passthrough for QEMU VM on PVE, to facilitate hardware video acceleration for my workloads dealing with video processing.

---

## 2025-08-04

For years I've used Spotify, but I'm unhappy about where it's headed as a service. I've decided to explore alternative, networked music player alternatives. This obviously poses a big challenge in terms of the library and content curation. Regardless, I'm going to start purchasing physical CDs from artists that I value, and then rip and ingest into my homelab. As a test run, today I've deployed [Jellyfin](https://jellyfin.org/).

---

## 2025-08-03

Finished building my ham radio power supply, everything is working as intended ♥️.

{{ image(src="img/micro/2025-08-03-server-psu-test-run.webp", alt="Testing my radio power supply", position="center") }}

I'd still like to do some load testing, to ensure the connectors and wiring are solid, when conducting higher, sustained currents.

---

## 2025-08-02

Went to the local hackerspace to get some change of scenery at the end of the week. Intended to blog a bit while there, but got [nerd-sniped](https://xkcd.com/356/) by someone else's issues with a Wordpress plugin post-migration. While I was troubleshooting, they made a laser-cut depiction of my cat, Luna.

Shout out to [_wowkdigital_](https://www.instagram.com/wowkdigital/)!

{{ image(src="img/micro/2025-08-02-laser-cut-cats.webp", alt="Laser cut Luna and some other kitty", position="center") }}

---

## 2025-08-01

Printed the enclosure for my ham radio power supply, wiring is in progress.

{{ image(src="img/micro/2025-08-01-server-psu-wip.webp", alt="Work in progress on wiring my custom ham radio power supply", position="center") }}

---

## 2025-07-31

Xiegu G90 comes with a single-fuse power supply cable (positive rail). That's nice of the manufacturer to do, but it's not enough to protect from certain failure modes. To alleviate this risk, I've added another ([littel](https://www.littelfuse.com/))fuse, to the ground wire. Don't be fooled by the red insulation – the fuse socket came pre-wired and sealed, so I had to cut a piece of the original black cable out 😉.

{{ image(src="img/micro/2025-07-31-littelfuse-radio-cable.webp", alt="Added a second fuse to my Xiegu G90 power supply cable", position="center") }}

K0NR shared a [nice write-up](https://www.k0nr.com/wordpress/2020/03/one-fuse-or-two/) on when and why you might wanna have two fuses (one on each lead), instead of one.

---

## 2025-07-30

Writing a post on my homelab rack display (continued).

---

## 2025-07-29

Finished rewiring and mapped out the hardware on my modded Petlibro PLAF101.
Luna (the kitty) provided valuable feedback throughout the process.

{{ image(src="img/micro/2025-07-29-plaf101.webp", alt="Modded Petlibro PLAF101 internals", position="center") }}

---

## 2025-07-28

Figuring out how to properly drive the motor and detect axis rotation increments. Will need to add more modwires, since the motor was definitely connected to the underside pins of the [WBR3](https://developer.tuya.com/en/docs/iot/wbr3-module-datasheet?id=K9dujs2k5nriy), which the [ESP-12E](https://www.snapeda.com/parts/ESP8266-12E/ESP-12E/AI-Thinker/datasheet/) does not have.

{{ image(src="img/micro/2025-07-28-plaf101-motor-driver.webp", alt="ESPHome logs screenshot depicting button binary sensor events", position="center") }}

---

## 2025-07-27

Flashed ESPHome onto the modded Petlibro PLAF101 board. Configured the basics, mapped out buttons and LEDs.

{{ image(src="img/micro/2025-07-27-mapping-esphome.webp", alt="ESPHome logs screenshot depicting button binary sensor events", position="center") }}

---

## 2025-07-26

Built a custom [ISP](https://en.wikipedia.org/wiki/In-system_programming) harness for the Petlibro PLAF101 motherboard. Soldered an [ESP-12E](https://www.snapeda.com/parts/ESP8266-12E/ESP-12E/AI-Thinker/datasheet/) module in place of the original [WBR3](https://developer.tuya.com/en/docs/iot/wbr3-module-datasheet?id=K9dujs2k5nriy).

{{ image(src="img/micro/2025-07-26-plaf101-isp-harness.webp", alt="Custom ISP harness for Petlibro PLAF101 with ESP-12E", position="center") }}

---

## 2025-07-24

Writing a post on how I built my homelab rack display.

---

## 2025-07-22

Finally repaired my ZFS storage pool. Turns out the USB3/SATA adapter was acting up, leading to random IO issues, and the disk eventually going offline.

Replacing the adapter solved the issue. This result is in line with the lack of [SMART](https://en.wikipedia.org/wiki/Self-Monitoring%2C_Analysis_and_Reporting_Technology) errors and no bad blocks detected during full-surface read testing without the adapter. If it was the disk at fault, the failures would have occurred in both environments (regardless of the adapter).

{{ image(src="img/micro/2025-07-22-usb-sata-controller-chip.webp", alt="USB3/SATA controller chip – JMS578", position="center") }}

The original adapter board has a JMicron [JMS578](https://www.jmicron.com/file/download/1013/JMS578_Product+Brief.pdf). Initial analysis shows that adapters using this chip tend to be flaky in terms of power management, disk enumeration, and SMART support. This can be improved by flashing alternative firmware [[1](https://ralimtek.com/writing/2021/jms578/)]. It's certainly an interesting avenue, but it's not a priority to me at the moment.

**Questions:**

- If it _was_ the JMS578 firmware at fault, why didn't this fail earlier?
- I've seen the same behavior with a different unit of the same exact adapter model, how likely is it that both are defective and exhibiting the same behavior?
- I've had this hardware setup for almost a year now. Perhaps a recent hypervisor's kernel update caused an interoperability regression?

---

## 2025-07-21

- Studying for my ham radio exam.
- Ordered replacement parts for my main virt server:
  - new SSD for the ZFS storage pool,
  - new external 2.5" USB3 disk enclosure.
- Tweaked blog Zola macros to sort recent posts by update date, instead of creation date.

---

## 2025-07-20

- Learning shortwave propagation theory.
- Investigating IO instability issues with one ZFS storage pool disk on my main hypervisor.

---

## 2025-07-19

### Modding the server PSU

Designing a front enclosure for my HSTNS PL-28 server PSU.

{{ image(src="img/micro/2025-07-19-psu-enclosure.webp", alt="Server PSU enclosure design", position="center") }}

---

## 2025-07-17

Attending an antenna theory workshop at my local radio club ([SP6HACK](https://www.qrz.com/db/SP6HACK)).

---

## 2025-07-16

## Finished the lil' dashboard display

Next up:

- dedicated Grafana dashboard and possibly a [playlist](https://grafana.com/docs/grafana/latest/dashboards/create-manage-playlists/);
- [Fully Kiosk](https://www.fully-kiosk.com/) browser screen dimming and motion detection configuration.

I'll do a full writeup once I complete this project.

{{ image(src="img/micro/2025-07-16-nokia-g22-on-rack.webp", alt="Nokia G22 modded to a dashboard display, installed on a small 10″ server rack", position="center") }}

---

## 2025-07-15

## Designing a surface mounted holder for the modded phone

I've decided to surface mount this phone to the glass door of my homelab's rack. Working on a design to enclose the whole device (with the mods).

{{ image(src="img/micro/2025-07-15-nokia-g22-mount.webp", alt="Nokia G22 mount design in progress", position="center") }}

---

## 2025-07-13

## Modding Nokia G22 to operate without a battery

I wanted a compact homelab dashboard, but didn't want to implement a custom embedded solution from scratch. I'm modding an old, defective smartphone to operate solely on external power.

{{ image(src="img/micro/2025-07-13-modding-nokia-g22.webp", alt="Nokia G22 mount design in progress", position="center") }}

---

## 2025-07-12

### Planning the jailbreak strategy for my Petlibro PLAF101 pet feeder

At first glance, the on-board WBR3 module seems electrically compatible with an ESP8266. I'll pursue this avenue, since it would enable the usage of [ESPHome](https://esphome.io/). Looks like people have [done it before with other devices](https://www.youtube.com/watch?v=d_HpkIiWC3Y)!

{{ image(src="img/micro/2025-07-12-petlibro-pcb.webp", alt="Xiegu G90 HF transceiver in operation", position="center") }}

### VLC playback issues on Arch Linux

Encountered x264 playback issues in VLC after upgrading on Arch Linux. It appears the [vlc](https://archlinux.org/packages/extra/x86_64/vlc/) package [moved plugins into optional packages](https://bbs.archlinux.org/viewtopic.php?pid=2250756), which were not explicitly required on my system. Namely the ffmpeg backend plugin, which facilitates x264 decoding.

- Minimum viable remediation: `pacman -S vlc-plugin-ffmpeg`.
- All-in-one fix for other plugins: `pacman -S vlc-plugins-all`.

### Xiegu G90 stand

Printed [this stand](https://www.printables.com/make/2730465) for my Xiegu G90:

{{ image(src="img/micro/2025-07-12-xiegu-g90-stand.webp", alt="Xiegu G90 HF transceiver in operation", position="center") }}

---

## 2025-07-11

### Xiegu G90 Speaker Deflector

Printed a [speaker deflector](https://www.printables.com/model/1064012-xiegu-g90-speaker-deflector) for my Xiegu G90.
{{ image(src="img/micro/2025-07-11-xiegu-g90-speaker-redirector.webp", alt="Xiegu G90 speaker deflector", position="center") }}

### HF rig planning

Planning the at-home power supply for my HF station.

- During initial tests, the observed current draw at full TX power didn't exceed 4,5A at 13,8V.
- The unit's manual recommends a supply of at least 8A.
- I hoped to use my bench PSU, but I misremembered it having a current capacity of 10A, while it's actually 5A. This technically might be enough, given the measurements, but a 4,5A load is awfully close to the limit, and I'd rather not run the PSU that hot on a regular basis.
- As a long term solution, I've ordered a used 460W server PSU. These are built like tanks and are _very_ cheap – I got mine for just $10. I'm planning to modify it into a 13,8V supply, since HF radios typically operate optimally at that voltage. I'll do a separate write-up on this project once it's finished.

---

## 2025-07-10

Got my first HF transceiver! I'm learning to operate it at my local radioamateur club, since I don't have an antenna rig at home (yet).

{{ image(src="img/micro/2025-07-11_xiegu_g90_first_run.webp", alt="Xiegu G90 HF transceiver in operation", position="center") }}

---

## 2025-07-08

Reworking my off-site backup strategy for Kubernetes PVCs.

---

## 2025-07-07

~Slamming my head against a wall~ Setting up Nvidia drivers on Arch Linux ([btw](https://knowyourmeme.com/memes/btw-i-use-arch)) for Nvidia RTX4070.

- Turns out my only HDMI output just refuses to work with the [proprietary drivers](https://archlinux.org/packages/extra/x86_64/nvidia/) (`575.64.03-2`), whereas the DisplayPort outputs work just fine.
- Followed the official [Arch Linux guide for Nvidia](https://wiki.archlinux.org/title/NVIDIA), and installed `nvidia`, `nvidia-settings`, `nvidia-utils`.
- Running kernel `linux-lts`, which at the time of writing is `6.15.5-arch1-1`.
- I doubt the HDMI issue is rooted in hardware, since it works just fine in BIOS and when booted with [nouveau](https://nouveau.freedesktop.org/).

---

## 2025-07-06

Observed an issue with my Tailscale setup on OPNsense, where it kept losing its Tailnet connection shortly after startup. No clear indication of failure in the logs. I've been previously using the [FreeBSD ports](https://docs.freebsd.org/en/books/handbook/ports/) implementation and later switched to the recently added, [official OPNsense Tailscale plugin](https://forum.opnsense.org/index.php?topic=44693.0). It's possible that any combination of the following would've sufficed, but here's what I did to remediate:

- ensured the old install is removed from the system and does not attempt to start alongside (possibly conflicting with) the new plugin (like a system service);
- deleted `/var/db/tailscale`;
- reconfigured the Tailscale plugin with a fresh auth key.

---

## 2025-07-05

Fixing/improving the [Apollo](https://github.com/not-matthias/apollo) theme for Zola: [1](https://github.com/not-matthias/apollo/pull/135), [2](https://github.com/not-matthias/apollo/pull/133), [3](https://github.com/not-matthias/apollo/pull/132).

---

## 2025-07-04

Made my first international shortwave radio contact (20m band) 🎉. Direct comms from Wrocław to Spain, over at the [Hackerspace Wrocław](https://www.hswro.org/) club ([SP6HACK](https://www.qrz.com/db/SP6HACK)).

---

## 2025-07-02

Migrating site theme from [Terminimal](https://github.com/pawroman/zola-theme-terminimal) to [Apollo](https://github.com/not-matthias/apollo).

---

## 2025-07-01

Ensuring Kubernetes workloads shut down gracefully, on my single node cluster, during scheduled backups. I'll make a brief post out of this.
