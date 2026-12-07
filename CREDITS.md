# Credits

FLTR stands on the work of many open source projects and the people who keep them going. Thank you. If FLTR helps your family, please consider supporting the projects below too: most are maintained by volunteers or small teams.

Donation links are the ones each project publishes itself (GitHub Sponsors, its own donation page, Patreon, Ko-fi, Liberapay and the like). Where a project has none, a star on GitHub is a welcome way to say thanks.

## Filtering and blocklists

The lists FLTR uses to block harmful sites, and the engine that recognizes apps.

| Project | What FLTR uses it for | Support |
|---|---|---|
| [nDPI](https://github.com/ntop/nDPI) by [ntop](https://www.ntop.org/) | Recognizes apps (YouTube, games, social media ...) in network traffic, for screen time and blocking | [Star on GitHub](https://github.com/ntop/nDPI) |
| [HaGeZi DNS Blocklists](https://github.com/hagezi/dns-blocklists) | Adult content, gambling, scams, threat intelligence, pop-up ads, device tracking, filter bypass and safe search lists | [Star on GitHub](https://github.com/hagezi/dns-blocklists) |
| [OISD](https://oisd.nl/) by Stephan van Ruth | Ads, trackers and malware; adult content (OISD NSFW) | [GitHub Sponsors](https://github.com/sponsors/sjhgvr), [Patreon](https://oisd.nl/donate/patreon), [PayPal](https://oisd.nl/donate/paypal), [Ko-fi](https://oisd.nl/donate/kofi) |
| [ShadowWhisperer BlockLists](https://github.com/ShadowWhisperer/BlockLists) | Gambling, malware, scams, shock sites, look-alike domains, remote-control tools and tunnels | [Star on GitHub](https://github.com/ShadowWhisperer/BlockLists) |
| [StevenBlack/hosts](https://github.com/StevenBlack/hosts) | Fake news list | [GitHub Sponsors](https://github.com/sponsors/StevenBlack) |
| [BadBlock](https://github.com/celenityy/BadBlock) by celenity | Allowlists that keep captive portals, certificate checks, time sync and captchas working | [Donate](https://celenity.dev/donate) |
| [Stalkerware indicators](https://github.com/AssoEchap/stalkerware-indicators) by [Echap](https://echap.eu.org/) | Blocks known stalkerware | [Support Echap](https://echap.eu.org/nous-soutenir/): [HelloAsso](https://www.helloasso.com/associations/echap/formulaires/1/widget), [Liberapay](https://liberapay.com/Echap/), [PayPal](https://www.paypal.com/paypalme/AssoEchap) |
| [CERT Polska warning list](https://cert.pl/en/warning-list) | Phishing and fraud domains | Public service of Poland's national CERT |
| [FireHOL IP lists](https://github.com/firehol/blocklist-ipsets) | Malicious IP ranges, Tor exits and open proxies | [Star on GitHub](https://github.com/firehol/blocklist-ipsets) |
| [X4BNet VPN lists](https://github.com/X4BNet/lists_vpn) | IP ranges of commercial VPN servers | [Star on GitHub](https://github.com/X4BNet/lists_vpn) |
| [DoH IP blocklists](https://github.com/dibdot/DoH-IP-blocklists) by Dirk Brenken | IP addresses of encrypted DNS servers | [Star on GitHub](https://github.com/dibdot/DoH-IP-blocklists) |
| [IPdeny](https://www.ipdeny.com/) | Country IP ranges | Free public service; they ask for a link back |
| [JA4+](https://github.com/FoxIO-LLC/ja4) by FoxIO | The JA4 fingerprints FLTR uses to tell which app or browser opened a connection | [Star on GitHub](https://github.com/FoxIO-LLC/ja4) |

## The appliance

The operating system, update platform and libraries the FLTR appliance runs on.

| Project | What FLTR uses it for | Support |
|---|---|---|
| [gokrazy](https://github.com/gokrazy/gokrazy) by Michael Stapelberg and contributors | The appliance's minimal, read-only operating system | [Star on GitHub](https://github.com/gokrazy/gokrazy) |
| [Linux](https://www.kernel.org/) | The kernel, including netfilter/nftables for filtering | [Star on GitHub](https://github.com/torvalds/linux) |
| [Das U-Boot](https://source.denx.de/u-boot/u-boot) | The bootloader | [Star on GitHub](https://github.com/u-boot/u-boot) |
| [Apptainer](https://apptainer.org/) | Runs FLTR in a container on the appliance | [Star on GitHub](https://github.com/apptainer/apptainer) |
| [Wolfi](https://github.com/wolfi-dev/os) by Chainguard | The minimal base image FLTR is built on | [Star on GitHub](https://github.com/wolfi-dev/os) |
| [Go](https://go.dev/) | The language FLTR, Ramekin and gokrazy are written in | [Star on GitHub](https://github.com/golang/go) |
| [age](https://github.com/FiloSottile/age) by Filippo Valsorda | Encrypts releases for the appliances | [Funding](https://filippo.io/maintenance#funding), [GitHub Sponsors](https://github.com/sponsors/FiloSottile) |
| [netlink](https://github.com/mdlayher/netlink), [arp](https://github.com/mdlayher/arp), [ethernet](https://github.com/mdlayher/ethernet) and [packet](https://github.com/mdlayher/packet) by Matt Layher | Network protection: ARP, raw packets and the kernel's routing and neighbor tables | [GitHub Sponsors](https://github.com/sponsors/mdlayher) |
| [go-nfqueue](https://github.com/florianl/go-nfqueue) and [go-nflog](https://github.com/florianl/go-nflog) by Florian Lehner | Hands traffic from the kernel to FLTR for inspection | [GitHub Sponsors](https://github.com/sponsors/florianl) |
| [nftables for Go](https://github.com/google/nftables) | Firewall rules | [Star on GitHub](https://github.com/google/nftables) |
| [miekg/dns](https://github.com/miekg/dns) by Miek Gieben | FLTR's filtering DNS resolver | [Star on GitHub](https://github.com/miekg/dns) |
| [rsc.io/qr](https://github.com/rsc/qr) by Russ Cox | The pairing QR code | [Star on GitHub](https://github.com/rsc/qr) |
| [Sigstore](https://github.com/sigstore/sigstore), [SIF](https://github.com/sylabs/sif) and [go-containerregistry](https://github.com/google/go-containerregistry) | Ramekin's signing and container images | [Star on GitHub](https://github.com/sigstore/sigstore) |

## The Android app

| Project | What FLTR uses it for | Support |
|---|---|---|
| [Kotlin](https://kotlinlang.org/), [kotlinx.coroutines](https://github.com/Kotlin/kotlinx.coroutines) and [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization) | The app's language and libraries | [Star on GitHub](https://github.com/JetBrains/kotlin) |
| [Jetpack Compose](https://developer.android.com/compose) and [Material 3](https://m3.material.io/) | The app's interface and icons | [Star on GitHub](https://github.com/androidx/androidx) |
| [OkHttp](https://square.github.io/okhttp/) | Talks to the appliance | [Star on GitHub](https://github.com/square/okhttp) |
| [ZXing Android Embedded](https://github.com/journeyapps/zxing-android-embedded) by JourneyApps | Scans the pairing QR code | [Star on GitHub](https://github.com/journeyapps/zxing-android-embedded) |
| [Nunito](https://github.com/googlefonts/nunito) by Vernon Adams | The app's typeface (SIL Open Font License) | [Star on GitHub](https://github.com/googlefonts/nunito) |

## Development

The open source tools FLTR is developed, built and released with.

| Project | What FLTR uses it for | Support |
|---|---|---|
| [EndeavourOS](https://endeavouros.com/) | The development computer's operating system | [Open Collective](https://opencollective.com/endeavouros), [Donate](https://endeavouros.com/donate/) |
| [Arch Linux](https://archlinux.org/) | The distribution EndeavourOS is built on, and its packages | [GitHub Sponsors](https://github.com/sponsors/archlinux), [Donate](https://archlinux.org/donate/) |
| [yay](https://github.com/Jguer/yay) by Jguer | Installs packages from the Arch User Repository | [GitHub Sponsors](https://github.com/sponsors/Jguer) |
| [KDE Plasma](https://kde.org/plasma-desktop/) | The desktop and terminal | [GitHub Sponsors](https://github.com/sponsors/KDE), [Donate](https://kde.org/community/donations/) |
| [VSCodium](https://vscodium.com/) | The code editor | [Star on GitHub](https://github.com/VSCodium/vscodium) |
| [Git](https://git-scm.com/) | Version control | [Donate via Software Freedom Conservancy](https://git-scm.com/sfc) |
| [GitHub CLI](https://cli.github.com/) | Pull requests and releases | [Star on GitHub](https://github.com/cli/cli) |
| [OpenSSH](https://www.openssh.com/) | Git over SSH to GitHub | [Donate](https://www.openssh.com/donations.html) |
| [Python](https://www.python.org/) | Scripts | [GitHub Sponsors](https://github.com/sponsors/python), [Donate](https://www.python.org/psf/donations/python-dev/) |
| [OpenJDK](https://openjdk.org/) and [Gradle](https://gradle.org/) | Build the Android app | [Star on GitHub](https://github.com/openjdk/jdk) |
| [Android SDK](https://source.android.com/) | Android build tools and adb | — |
| [Zig](https://ziglang.org/) | Cross-compiles nDPI for the appliance | [Zig Software Foundation](https://ziglang.org/zsf) |
| [Syft](https://github.com/anchore/syft) and [Grype](https://github.com/anchore/grype) by Anchore | Software bill of materials and vulnerability scan of every release | [Star on GitHub](https://github.com/anchore/syft) |
| [govulncheck](https://github.com/golang/vuln) | Checks FLTR and Ramekin for known vulnerabilities in the code they call | [Star on GitHub](https://github.com/golang/vuln) |
| [Renovate](https://github.com/renovatebot/renovate) | Proposes dependency updates every week, and security fixes right away | [Star on GitHub](https://github.com/renovatebot/renovate) |

## Services

| Service | What FLTR uses it for |
|---|---|
| [Cloudflare speed test](https://speed.cloudflare.com/) | The appliance's on-demand internet speed test |
| [GitHub](https://github.com/) | Code hosting, builds and release downloads |
| [Claude](https://claude.ai/) by Anthropic | AI assistant for writing, reviewing and testing code, and for releases |

Missing someone? Please [open an issue](https://github.com/ascension-association/FLTR/issues) or a pull request.
