# Credits

FLTR stands on the work of many open source projects and the people who keep them going. Thank you. If FLTR helps your family, please consider supporting the projects below too: most are maintained by volunteers or small teams.

Donation links are the ones each project publishes itself. Where a project doesn't take donations, a star on GitHub, a bug report, or a mention is a welcome way to say thanks.

## Filtering and blocklists

The lists FLTR uses to block harmful sites, and the engine that recognizes apps.

| Project | What FLTR uses it for | Support |
|---|---|---|
| [nDPI](https://github.com/ntop/nDPI) by [ntop](https://www.ntop.org/) | Recognizes apps (YouTube, games, social media ...) in network traffic, for screen time and blocking | Star or contribute on GitHub |
| [HaGeZi DNS Blocklists](https://github.com/hagezi/dns-blocklists) | Adult content, gambling, scams, threat intelligence, pop-up ads, device tracking, filter bypass and safe search lists | Star or contribute on GitHub |
| [OISD](https://oisd.nl/) by Stephan van Ruth | Ads, trackers and malware; adult content (OISD NSFW) | [GitHub Sponsors](https://github.com/sponsors/sjhgvr), [Patreon](https://oisd.nl/donate/patreon), [PayPal](https://oisd.nl/donate/paypal), [Ko-fi](https://oisd.nl/donate/kofi) |
| [ShadowWhisperer BlockLists](https://github.com/ShadowWhisperer/BlockLists) | Gambling, malware, scams, shock sites, look-alike domains, remote-control tools and tunnels | Star or contribute on GitHub |
| [StevenBlack/hosts](https://github.com/StevenBlack/hosts) | Fake news list | [GitHub Sponsors](https://github.com/sponsors/StevenBlack) |
| [BadBlock](https://github.com/celenityy/BadBlock) by celenity | Allowlists that keep captive portals, certificate checks, time sync and captchas working | [Donate](https://celenity.dev/donate) |
| [Stalkerware indicators](https://github.com/AssoEchap/stalkerware-indicators) by [Echap](https://echap.eu.org/) | Blocks known stalkerware | [Support Echap](https://echap.eu.org/nous-soutenir/): [HelloAsso](https://www.helloasso.com/associations/echap/formulaires/1/widget), [Liberapay](https://liberapay.com/Echap/), [PayPal](https://www.paypal.com/paypalme/AssoEchap) |
| [CERT Polska warning list](https://cert.pl/en/warning-list) | Phishing and fraud domains | Public service of Poland's national CERT |
| [FireHOL IP lists](https://github.com/firehol/blocklist-ipsets) | Malicious IP ranges, Tor exits and open proxies | Star or contribute on GitHub |
| [X4BNet VPN lists](https://github.com/X4BNet/lists_vpn) | IP ranges of commercial VPN servers | Star or contribute on GitHub |
| [DoH IP blocklists](https://github.com/dibdot/DoH-IP-blocklists) by Dirk Brenken | IP addresses of encrypted DNS servers | Star or contribute on GitHub |
| [IPdeny](https://www.ipdeny.com/) | Country IP ranges | Free public service; they ask for a link back |
| [JA4+](https://github.com/FoxIO-LLC/ja4) by FoxIO | The JA4 fingerprints FLTR uses to tell which app or browser opened a connection | Star or contribute on GitHub |

## The appliance

The operating system, update platform and libraries the FLTR appliance runs on.

| Project | What FLTR uses it for | Support |
|---|---|---|
| [gokrazy](https://github.com/gokrazy/gokrazy) by Michael Stapelberg and contributors | The appliance's minimal, read-only operating system | Star or contribute on GitHub |
| [Linux](https://www.kernel.org/) | The kernel, including netfilter/nftables for filtering | Contribute upstream |
| [Das U-Boot](https://source.denx.de/u-boot/u-boot) | The bootloader | Contribute upstream |
| [Apptainer](https://apptainer.org/) | Runs FLTR in a container on the appliance | Star or contribute on [GitHub](https://github.com/apptainer/apptainer) |
| [Wolfi](https://github.com/wolfi-dev/os) by Chainguard | The minimal base image FLTR is built on | Star or contribute on GitHub |
| [Go](https://go.dev/) | The language FLTR, Ramekin and gokrazy are written in | Contribute upstream |
| [Zig](https://ziglang.org/) | Cross-compiles nDPI for the appliance | [Zig Software Foundation](https://ziglang.org/zsf) |
| [age](https://github.com/FiloSottile/age) by Filippo Valsorda | Encrypts releases for the appliances | [Funding](https://filippo.io/maintenance#funding), [GitHub Sponsors](https://github.com/sponsors/FiloSottile) |
| [netlink](https://github.com/mdlayher/netlink), [arp](https://github.com/mdlayher/arp), [ethernet](https://github.com/mdlayher/ethernet) and [packet](https://github.com/mdlayher/packet) by Matt Layher | Network protection: ARP, raw packets and the kernel's routing and neighbor tables | [GitHub Sponsors](https://github.com/sponsors/mdlayher) |
| [go-nfqueue](https://github.com/florianl/go-nfqueue) and [go-nflog](https://github.com/florianl/go-nflog) by Florian Lehner | Hands traffic from the kernel to FLTR for inspection | [GitHub Sponsors](https://github.com/sponsors/florianl) |
| [nftables for Go](https://github.com/google/nftables) | Firewall rules | Star or contribute on GitHub |
| [miekg/dns](https://github.com/miekg/dns) by Miek Gieben | FLTR's filtering DNS resolver | Star or contribute on GitHub |
| [rsc.io/qr](https://github.com/rsc/qr) by Russ Cox | The pairing QR code | Star or contribute on GitHub |
| [Sigstore](https://github.com/sigstore/sigstore), [SIF](https://github.com/sylabs/sif) and [go-containerregistry](https://github.com/google/go-containerregistry) | Ramekin's signing and container images | Star or contribute on GitHub |
| [Syft](https://github.com/anchore/syft) and [Grype](https://github.com/anchore/grype) by Anchore | Software bill of materials and vulnerability scan of every release | Star or contribute on GitHub |
| [FriendlyElec NanoPi R76S](https://www.friendlyelec.com/index.php?route=product/product&product_id=308) | The appliance's hardware | Commercial product |

## The Android app

| Project | What FLTR uses it for | Support |
|---|---|---|
| [Kotlin](https://kotlinlang.org/), [kotlinx.coroutines](https://github.com/Kotlin/kotlinx.coroutines) and [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization) | The app's language and libraries | Contribute upstream |
| [Jetpack Compose](https://developer.android.com/compose) and [Material 3](https://m3.material.io/) | The app's interface and icons | Contribute upstream |
| [OkHttp](https://square.github.io/okhttp/) | Talks to the appliance | Star or contribute on GitHub |
| [ZXing Android Embedded](https://github.com/journeyapps/zxing-android-embedded) by JourneyApps | Scans the pairing QR code | Star or contribute on GitHub |
| [Nunito](https://github.com/googlefonts/nunito) by Vernon Adams | The app's typeface (SIL Open Font License) | Star or contribute on GitHub |

## Services

| Service | What FLTR uses it for |
|---|---|
| [Cloudflare speed test](https://speed.cloudflare.com/) | The appliance's on-demand internet speed test |
| [GitHub](https://github.com/) | Code hosting, builds and release downloads |

Missing someone? Please [open an issue](https://github.com/ascension-association/FLTR/issues) or a pull request.
