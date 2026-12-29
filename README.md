<h1 align="center">
  <img src="docs/img/banner.svg" alt="Tenant 0: a web and Active Directory pentesting ProLab you build on your own PC with one command" width="100%">
</h1>

<p align="center">
  <a href="https://github.com/apascual-sec/tenant-0-prolab/actions/workflows/deploy-validate.yml"><img alt="deploy-validate" src="https://github.com/apascual-sec/tenant-0-prolab/actions/workflows/deploy-validate.yml/badge.svg"></a>
  <a href="https://github.com/apascual-sec/tenant-0-prolab/actions/workflows/vmware-windows.yml"><img alt="vmware-windows" src="https://github.com/apascual-sec/tenant-0-prolab/actions/workflows/vmware-windows.yml/badge.svg"></a>
  <img alt="Host: Windows, Linux or macOS on Intel" src="https://img.shields.io/badge/host-Windows%20%C2%B7%20Linux%20%C2%B7%20macOS%20(Intel)-4ea1ff">
  <img alt="Hypervisor: VirtualBox or VMware Workstation" src="https://img.shields.io/badge/hypervisor-VirtualBox%20%C2%B7%20VMware-f5b94a">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
</p>

<p align="center">
  <b><a href="#quick-start">Quick start</a></b> ·
  <a href="#the-lab">The lab</a> ·
  <a href="#attack-path">Attack path</a> ·
  <a href="#network-map">Network map</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#how-it-is-built">How it is built</a> ·
  <a href="#how-it-is-tested">How it is tested</a> ·
  <a href="#status">Status</a>
  <br>
  <a href="docs/getting-started.md">Full guide</a> ·
  <a href="docs/getting-started.es.md">Guía en español</a>
</p>

**Tenant 0** is a self-contained, downloadable **pentesting lab** played like a
ProLab. One command builds a small company network on your own PC: a
managed-hosting provider that runs a bank, a health insurer and an industrial
client on one shared web server, and the provider's **Active Directory** domain
behind it. You attack it from your own Kali, from a single IP address on the
internet side all the way to the domain, and every flag is **random per
deployment**.

- **One line, no shortcuts.** 13 flags on 8 machines, from a web foothold on the
  shared-hosting node to full control of a Windows Server 2025 domain. Each step
  hands over exactly what the next one needs.
- **One command to build it.** Vagrant creates the VMs and Ansible configures them
  from inside the lab, so your computer only needs a hypervisor and Vagrant. On
  Windows it is a double-click.
- **Different every time.** The flags and every password are generated per lab, and
  the default logins of the VM images are closed, so the chain has to be walked.
- **Shown to work.** Built from scratch on VirtualBox and on VMware Workstation, and
  played from the first scan to the last flag from a Kali. [Status](#status) says
  what has been proven and how.

> [!WARNING]
> **Educational project, vulnerable by design.** Everything runs in isolated
> internal virtual networks (no bridged adapters). Never expose these VMs to a
> real network, and use what you learn here only on systems you own or are
> authorised to test.

| | Lite (default) | Extended (`PROFILE=extended`) |
|---|---|---|
| State | built and played live ([Status](#status)) | experimental: not built live yet |
| Machines to own | 8 | 11 |
| Flags | 13 | 17 |
| Virtual machines | 5 | 9 |
| Networks | 5 | 6 |
| Host RAM (minimum) | 22 GB | 38 GB |
| Free disk | ~105 GB the first time (~80 GB after) | ~135 GB the first time (~110 GB after) |
| Build time | 1–3 h the first time, hands-off | longer (four more Windows VMs) |
| Entry point | `10.50.0.1` | `10.50.0.1` |

## Quick start

You need a 64-bit Intel or AMD computer with **22 GB of RAM** and about **105 GB of
free disk** ([requirements](#requirements)). `lab check` measures yours before
anything is created.

```mermaid
flowchart LR
  A["<b>1 · Get it</b><br/>download the ZIP<br/>or git clone"] --> B["<b>2 · Build it</b><br/>one command,<br/>1 to 3 hours,<br/>hands-off"]
  B --> C["<b>3 · Plug in your Kali</b><br/>into the edge network,<br/>no Internet there"]
  C --> D["<b>4 · Play</b><br/>scan the one IP,<br/>flags go to<br/>the scoreboard"]
```

**1. Get it.** Download the repository (**Code → Download ZIP**) and unzip it to a
short path such as `C:\tenant0`, or `git clone` it.

**2. Build it.** The installer adds what is missing, checks your computer, builds the
lab, verifies it and shows how to play.

| Your computer | On VirtualBox (default) | On VMware Workstation Pro |
|---|---|---|
| **Windows 10 / 11** | double-click **`INSTALL.cmd`** | install VMware, then double-click **`INSTALL-VMWARE.cmd`** |
| **Linux** | `./lab.sh install` | `./lab.sh install vmware` |
| **macOS on Intel** | `./lab.sh install` | not available |

If a step fails it says why. Run the same command again and it carries on from where
it stopped.

**3. Plug in your Kali.** The lab ships no attacker machine: you bring your own Kali
VM. With it powered off:

```bash
lab kali "Kali Linux"   # plug your Kali VM into the lab's edge network
lab info                # the URLs, the address for your Kali and how to start
lab snapshot            # save the clean state before you start
```

`lab` is `.\lab.cmd` on Windows and `./lab.sh` on Linux and macOS.

**4. Play.** Give your Kali an address on the edge network and scan the one IP you are
given:

```bash
sudo nmcli con add type ethernet ifname eth0 con-name ptl ipv4.method manual \
  ipv4.addresses 10.50.0.100/24 ipv4.gateway 10.50.0.1
sudo nmcli con up ptl
nmap 10.50.0.1
```

Submit each flag on the scoreboard, at `http://10.50.0.1:8090/` from Kali or
`http://127.0.0.1:8090/` from your computer (on VMware, the address `lab info` shows).

<p align="center">
  <img src="docs/img/scoreboard.jpg" alt="The scoreboard: every machine by hostname and the objectives, phase by phase" width="760">
</p>

Every command of the wrapper:

| Command | What it does |
|---|---|
| `lab install` | Everything the first time: setup, check, up, verify |
| `lab setup` / `lab check` | Install VirtualBox + Vagrant (`lab setup vmware`: Vagrant's VMware support) / check this computer (changes nothing) |
| `lab up` / `lab provision` | Create and configure the lab (run it again after a failure and it carries on) / re-run the configuration (safe to repeat) |
| `lab verify` | Check every layer (firewall, domain, shares, web, flags) and say how to fix what fails |
| `lab kali "<VM>"` / `lab info` | Plug your Kali VM into the lab / addresses and how to start |
| `lab snapshot` / `lab reset` | Save the clean state / go back to it |
| `lab stop` / `lab start` / `lab status` | Power off / on (keeps everything) / what is running |
| `lab diagnose <log>` | Explain a failed build from its log |
| `lab destroy` | Delete the lab VMs (asks first) |

Without the wrapper, `vagrant up` builds the lite lab and `PROFILE=extended vagrant up`
the extended one. The full guide, with troubleshooting and a FAQ:
**[docs/getting-started.md](docs/getting-started.md)** ·
**[en español](docs/getting-started.es.md)**.

## The lab

You start on the internet with a single IP address and nothing else — no host
list, no credentials. A small web surface on the shared-hosting node gets you your
first shell in one tenant's container, and from there a single domain credential.
You spend most of the lab inside the provider's Active Directory domain: one line
of escalation with no shortcuts, across the file server, a workstation and the
domain controller, up to full domain compromise. The extended profile adds four
more machines and bonus routes into the domain. Every host, service and route is
yours to find by scanning and pivoting.

- **Goal:** own every machine. A machine is owned once all its flags are in. The
  scoreboard lists every machine by hostname from the start and tracks each one.
- **One line, no shortcuts:** each step hands over exactly what the next one needs
  (a credential, a host, a right). The boxes' default logins are closed and every
  password is random per lab, so the chain has to be walked.
- **Level:** intermediate to advanced, from an eJPT-style web entry to CRTP/CRTO
  style Active Directory tradecraft.
- Every technique is mapped to **MITRE ATT&CK** and comes with its mitigation in
  the scenario sheets, so the lab doubles as practice for the report.

The target's internal systems still carry the provider's old name, PurpleLab
(hence the `PL-` hostnames and the domain `corp.purplelab.internal`).

The provider's site and its three clients' are built for the lab and served
entirely from it: no CDN, no request leaves the lab.

![The provider's public site, the first thing you reach from the edge](docs/img/site-tenant0.jpg)

| KronoCapital, the bank | Medisync, the health insurer | AetherIndustrial, the industrial client |
|---|---|---|
| ![KronoCapital's public site](docs/img/site-kronocapital.jpg) | ![Medisync's public site](docs/img/site-medisync.jpg) | ![AetherIndustrial's public site](docs/img/site-aether.jpg) |

A short presentation of the lab, for sharing: [Tenant 0 overview (PDF)](docs/Tenant-0-ProLab-Overview.pdf).
It outlines the whole attack chain, so skip it if you are going to play.

## Attack path

Tenant 0 is **one line with no shortcuts**: from a single edge IP to full control
of the Active Directory domain. You find the hosts, the services and the route
yourself — nothing here hands you a target list or a next step. The drawing shows
only what the scoreboard shows from the start: the seven phases and the machines
each one is played on.

![Tenant 0 attack path: seven phases, from the edge through the shared-hosting node into the Active Directory domain](docs/img/attack-path.svg)

- **Lite:** 8 machines, 13 flags. It opens with a web entry on the shared-hosting
  node, crosses into the provider's Active Directory domain, and ends in domain
  compromise and persistence.
- **Extended** (`PROFILE=extended`): 3 more machines and 4 more flags — bonus routes
  into the domain through delegation, backup rights, a certificate service and a
  SQL server. Experimental: see [Status](#status).
- **Skills:** an eJPT-style web entry escalating into CRTP/CRTO-style Active
  Directory tradecraft, every technique mapped to **MITRE ATT&CK** with its
  mitigation for the report.

The full walkthrough — every objective, its technique, its ATT&CK mapping and its
mitigation — is organizer material and lives in
[docs/scenarios.md](docs/scenarios.md) (it spoils the lab).

## Network map

Every machine of the lab, by network. A dashed outline marks the machines of the
extended profile, and a purple badge the flags on each one.

![Tenant 0 network map: every machine of the lab, by network](docs/img/network-map.svg)

## Machines and software

### The targets (what the scoreboard tracks)

<!-- prolab:machines-table:start (generated by tools/prolab/build.py) -->
| Hostname | OS | Network | Role | Stack | Flags |
|---|---|---|---|---|---|
| `KC-DASH01` | Linux | HOSTING | Client dashboards | Grafana | 1 |
| `MS-PORTAL01` | Linux | HOSTING | Member portal | PHP / Apache | 1 |
| `AE-OPS01` | Linux | HOSTING | Operations console | PHP / Apache | 1 |
| `MS-DB01` | Linux | HOSTING | Member database | MariaDB 11 | 1 |
| `WEB01` | Linux | DMZ | Shared-hosting node | Ubuntu 24.04 + Docker | 1 |
| `FS01` | Windows | SERVERS | File server | Windows Server | 2 |
| `WS01` | Windows | USERS | Workstation | Windows 10 | 3 |
| `DC01` | Windows | SERVERS | Domain controller | Windows Server | 3 |
| `WS02` *(extended)* | Windows | USERS | Workstation | Windows 10 | 2 |
| `DC02` *(extended)* | Windows | SERVERS | DC and CA | Windows Server + AD CS | 1 |
| `MSSQL01` *(extended)* | Windows | SERVERS | Database server | Windows Server + SQL Server Express | 1 |
<!-- prolab:machines-table:end -->

The machine list, the two drawings above and the scoreboard's machines are generated
from one file, [tools/prolab/machines.yml](tools/prolab/machines.yml), by
`python3 tools/prolab/build.py`; CI fails if they drift apart.

<details>
<summary><b>The virtual machines</b> (what Vagrant creates) and the software on each</summary>

<br>

| VM | Profile | OS (Vagrant box) | Software it runs | Network | RAM |
|---|---|---|---|---|---|
| `gw01` | both | Ubuntu 24.04 (`bento/ubuntu-24.04`, or `gusztavvargadr/ubuntu-server` once Vagrant Cloud closes) | **nftables** router/firewall between every network; **Ansible** controller that configures the whole lab from inside; **Docker** with the flag **scoreboard** (PHP 8.2 + Apache) | EDGE · `10.50.0.1` (the given entry) | 2 GB |
| `web01` | both | Ubuntu 24.04 (the same box as `gw01`) | **Docker Engine + Compose** with 7 containers: nginx front proxy, **Grafana**, four **PHP 8.2 + Apache** sites and **MariaDB 11** | DMZ | 4 GB |
| `dc01` | both | Windows Server 2025, Microsoft evaluation (`gusztavvargadr/windows-server`) | **Active Directory Domain Services** and **DNS** for `corp.purplelab.internal` | SERVERS | 4 GB |
| `fs01` | both | Windows Server 2025, Microsoft evaluation | **SMB file server** (`Deploy`, `HostingBackups` shares), domain member | SERVERS | 3 GB |
| `ws01` | both | Windows 10, Microsoft evaluation (`gusztavvargadr/windows-10`) | Domain **workstation** with **WinRM**, local services and the helpdesk files of the story | USERS | 4 GB |
| `dc02` | extended | Windows Server 2025, Microsoft evaluation | Second **domain controller** + **AD CS** (enterprise CA) | SERVERS | 4 GB |
| `ws02` | extended | Windows 10, Microsoft evaluation | Second domain **workstation** | USERS | 4 GB |
| `mssql01` | extended | Windows Server 2025, Microsoft evaluation | **SQL Server Express**, domain member | SERVERS | 4 GB |
| `bkp01` | extended | Windows Server 2025, Microsoft evaluation | Backup server on its own STORAGE network (no flag yet) | STORAGE | 4 GB |

Lite adds up to about **17 GB of RAM** for the VMs; the extended profile to about
**33 GB**. The Windows VMs use Microsoft's **evaluation** images, downloaded by
Vagrant on your machine: nothing licensed is redistributed.

</details>

<details>
<summary><b>The containers inside WEB01</b> (<code>web/docker-compose.yml</code>)</summary>

<br>

| Container (hostname) | Image | Role | Reached from the edge |
|---|---|---|---|
| `proxy` (`PL-PROXY01`) | `nginx:alpine` | Front proxy: routes every site by vhost on `:80` | yes, `:80` |
| `grafana` (`KC-DASH01`) | `grafana/grafana` | KronoCapital's client dashboards | yes, `:3000` |
| `bank-site` (`KC-WWW01`) | `php:8.2-apache` | KronoCapital's public site (static) | via the proxy |
| `portal` (`PL-WWW01`) | `php:8.2-apache` | Tenant 0's public site, `robots.txt`, `sitemap.xml` | via the proxy (the IP redirects to it) |
| `medisync` (`MS-PORTAL01`) | `php:8.2-apache` | Medisync member portal | via the proxy |
| `aether` (`AE-OPS01`) | `php:8.2-apache` | AetherIndustrial operations console | via the proxy |
| `health-db` (`MS-DB01`) | `mariadb:11` | Medisync's database | no (internal Docker network) |

</details>

## Requirements

### Your computer, case by case

| Case | Supported | What you need to install | Notes |
|---|---|---|---|
| **Windows 10 / 11** (x86-64) | ✅ tested live | **VirtualBox 7.x** and **Vagrant 2.4+**. `INSTALL.cmd` installs both with `winget` | No WSL needed. If Hyper-V, WSL2, Docker Desktop or Memory Integrity (VBS) are on, VirtualBox runs in compatibility mode: the lab detects it and adapts (1 vCPU per VM, longer boot timeouts), it just builds slower |
| **Linux** (x86-64) | ✅ `lab.sh` tested in CI, lab not built live yet | **VirtualBox 7.x** and **Vagrant 2.4+**. On Ubuntu/Debian `./lab.sh setup` installs both; on other distributions install them with your package manager | With Secure Boot on, VirtualBox's kernel modules must be signed (the setup script tells you) |
| **macOS on Intel** | ✅ `lab.sh` tested in CI, lab not built live yet | **VirtualBox 7.x** and **Vagrant 2.4+**. `./lab.sh setup` installs both with Homebrew | |
| **macOS on Apple Silicon (M1–M4)** | ❌ | | The Windows VMs need an x86-64 CPU |

**VMware instead of VirtualBox:** on Windows and Linux the lab can also run on
**VMware Workstation Pro**, any version from 17.5 on (free). This option is newer than the
VirtualBox one: the lite lab has been built on it from scratch and played through, on
Windows. VirtualBox stays the default. See
[Using VMware](docs/getting-started.md#using-vmware-instead-of-virtualbox).

Nothing else goes on your computer: **Ansible runs inside the lab** (GW01), so no
Python, Ansible or WSL setup is required on the host.

### Hardware, by profile

| | Lite | Extended |
|---|---|---|
| CPU | x86-64, 4 cores minimum (8+ recommended), **VT-x/AMD-V enabled** in the BIOS/UEFI | 8+ cores |
| RAM | **22 GB** minimum (17 GB go to the VMs); **32 GB** recommended so your Kali fits too | **38 GB** |
| Free disk | **~105 GB** the first time (~25 GB of downloads + ~80 GB of VMs), SSD recommended | **~135 GB** |
| Internet | The first build downloads ~25 GB (Vagrant boxes, packages, container images) | same |

`lab check` measures all of this on your computer and says what is missing before
anything is created.

### Your attacker machine

You bring your own **Kali Linux** VM (the official VirtualBox or VMware image works), with
2–4 GB of RAM on top of the lab. `lab kali "<VM name>"` plugs it into the lab's
edge network (`ptl_edge`, internal network, no Internet on purpose). The standard
Kali tools cover almost the whole lab: `nmap`, `gobuster`/`ffuf` with SecLists,
`searchsploit`, `curl`/`jq`, `chisel` + `proxychains`, Impacket, NetExec (`nxc`),
`bloodhound-python` + BloodHound, `bloodyAD`, `evil-winrm`, `hashcat` with
`rockyou.txt`, and `certipy` for the extended profile. Get the extras before you plug
Kali into the lab, which has no Internet: SecLists (`sudo apt install seclists`) and
`RunasCs.exe` from GitHub.

Bring a current Kali. The domain runs on **Windows Server 2025** with its defaults, like
a domain built today: the domain controller requires LDAP signing and Kerberos service
tickets come back AES-encrypted, which older tools and older habits don't expect. The
[guide](docs/getting-started.md#7-play) says which tools cope.

## How it is built

Everything is **infrastructure as code**: a fresh `vagrant up` builds the same lab
on any supported computer, with new random flags and passwords.

```mermaid
flowchart TB
  subgraph HOST["On your computer"]
    direction LR
    H["<b>lab install</b><br/>VirtualBox or VMware,<br/>and Vagrant"] --> V["<b>vagrant up</b><br/>fetches three images,<br/>creates the VMs and<br/>their networks"]
  end
  subgraph LAB["Inside the lab, from GW01"]
    direction LR
    S["<b>site.yml</b><br/>firewall and routing,<br/>AD forest and objects,<br/>domain joins, web stack"] --> X["<b>vulns.yml</b><br/>one role per weakness,<br/>the flags of this lab"] --> M["<b>hardening</b><br/>closes the image logins,<br/>rotates admin passwords"] --> C["<b>lab verify</b><br/>checks every layer"]
  end
  HOST -- "GW01 boots last and runs Ansible for the whole lab" --> LAB
```

- **Vagrant** ([Vagrantfile](Vagrantfile)) creates the VMs, the internal networks and
  the profile (`PROFILE=lite|extended`). The repository folder is shared only with
  GW01, never with a target.
- **Ansible** runs inside GW01 ([ansible/deploy/site.yml](ansible/deploy/site.yml)):
  the nftables firewall, the AD forest and its objects, the domain joins, the
  Docker web stack on WEB01, then one role per weakness
  ([ansible/vulns/](ansible/vulns/README.md)) and the per-lab flags. It is one
  pinned release from PyPI ([ansible/requirements.txt](ansible/requirements.txt))
  that brings its own collections, so a build next year runs the same Ansible
  as today and nothing is downloaded from Ansible Galaxy.
- **Secrets:** every domain, service and web password is generated **at random per
  lab** and kept in `.vagrant/ptl/` (git-ignored); the Windows management accounts
  are rotated to random passwords at the end of the run and Linux SSH accepts keys
  only, so the box defaults (`vagrant/vagrant`) are not a shortcut. The resolved
  flags are written only to `soluciones/flags.txt` (git-ignored, organizer only).
- **Why a repository and not OVAs:** random flags per build, no redistribution of
  Windows images, and a small, versioned download. A Packer skeleton for prebuilt
  images is in [packer/](packer/README.md) if a platform requires them.

## How it is tested

A lab that takes hours to build cannot be tested by building it on every change, so
each layer is tested as close to the real thing as it can be:

```mermaid
flowchart LR
  A["<b>Static checks</b><br/>the deployment's rules,<br/>Ansible, the roster"] --> B["<b>Tests without VMs</b><br/>wrappers, retries,<br/>flags, routes"]
  B --> C["<b>Real VMs in CI</b><br/>GW01 and WEB01,<br/>built and restarted"]
  C --> D["<b>Live builds</b><br/>the whole lab on real<br/>PCs, played from a Kali"]
```

| Layer | What it proves | Where it runs |
|---|---|---|
| **Static checks** | More than a hundred rules of the deployment (`tools/validate-deploy.py`: firewall, published ports, vhosts, and that no page of a site gives the game away), the Ansible syntax, that the pinned Ansible has every module and option the playbooks use, and that the machine list, the drawings and the scoreboard agree | [deploy-validate](.github/workflows/deploy-validate.yml), on every change |
| **Tests without VMs** | The wrappers and their retry layer (bash, and Windows PowerShell 5.1 on a Windows runner), the VMware option against Vagrant's real VMware utility, that every image is fetched before the first VM, that no port of the lab is opened beyond `127.0.0.1`, that the flags stay the same between runs, and that WEB01 keeps its routes across a restart, in a container with a real systemd | [deploy-validate](.github/workflows/deploy-validate.yml) and [vmware-windows](.github/workflows/vmware-windows.yml) |
| **Real VMs in CI** | GW01 and WEB01 are booted on a GitHub runner, configured with the lab's own playbook, restarted, and checked from the players' network: the sites and the scoreboard answer | [linux-vms](.github/workflows/linux-vms.yml), on demand |
| **Live builds** | The whole lite lab built from scratch on real PCs, on VirtualBox and on VMware Workstation, `lab verify` green, and the 13 objectives played in order from a Kali | by hand: see [Status](#status) |

<details>
<summary><b>What <code>lab verify</code> prints on a healthy lab</b> (the VMware build of 29 December 2026: 26 checks)</summary>

```
== Checking every layer ==
  ✔ dc01 reachable from the controller
  ✔ fs01 reachable from the controller
  ✔ gw01 reachable from the controller
  ✔ web01 reachable from the controller
  ✔ ws01 reachable from the controller
  ✔ GW01 firewall (nftables) loaded
  ✔ Scoreboard running on GW01
  ✔ Scoreboard can read this deployment's flag key (as www-data)
  ✔ Web containers on WEB01: 7 up (expected 7)
  ✔ WEB01 answers by name, and the bare IP redirects
  ✔ WEB01 routes the lab networks through GW01
  ✔ WEB01 answers the players' network (10.50.0.0/24)
  ✔ Foothold flag (obj-03) well formed in the Aether container
  ✔ Repo/flags NOT shared into WEB01
  ✔ SSH password logins disabled on the Linux VMs
  ✔ Windows VMs refuse the factory password 'vagrant'
  ✔ Windows members do not share the domain management password
  ✔ VMs isolated from each other on VMware's NAT network
  ✔ Domain corp.purplelab.internal on DC01
  ✔ Domain controller named DC01
  ✔ WS01 joined to the domain
  ✔ Domain DNS answers only the lab IP (10.10.10.10)
  ✔ FS01 joined to the domain
  ✔ FS01 shares Deploy and HostingBackups published
  ✔ WEB01 scheduled job in place
  ✔ WEB01 scheduled job reaches FS01

  ✔ Everything works. Next: lab info
```

</details>

What broke in the live runs, and why, is written down in
[docs/lessons-learned.md](docs/lessons-learned.md).

## Repository layout

```
.
├── INSTALL.cmd                 # Windows: double-click to install (INSTALL-VMWARE.cmd: on VMware)
├── lab.cmd, lab.ps1, lab.sh    # one entry point: install, up, verify, reset...
├── Vagrantfile                 # the VMs, networks and profiles (lite / extended)
├── ansible.cfg
├── ansible/
│   ├── deploy/                 # site.yml (whole lab); roles: firewall, routing, web stack,
│   │                           #   scoreboard, management hardening
│   ├── vulns/                  # one role per weakness + the per-lab flags (vulns.yml)
│   ├── dominio.yml, dc02.yml, dns-dc.yml, ad-estructura.yml, unir-dominio.yml
│   └── vars/                   # the fictional company: OUs, users, groups, service accounts
├── web/                        # WEB01's containers: the client sites, the provider's site, proxy, DB
├── scoreboard/                 # flag scoreboard (runs on GW01)
├── tools/                      # setup and verify scripts, tests, and the generator of the
│                               #   map, the attack path and the scoreboard's machine list
├── packer/                     # optional prebuilt-image skeleton
├── docs/                       # guides, scenario design, runbook
└── .github/                    # CI workflows and issue templates
```

## Documentation

| Document | For | What is in it |
|---|---|---|
| [docs/getting-started.md](docs/getting-started.md) · [ES](docs/getting-started.es.md) | Players and organizers | Requirements, install, Kali, play, daily use, troubleshooting |
| [docs/runbook-vagrant.md](docs/runbook-vagrant.md) | Operators | What the build does inside, boot order, known issues |
| [docs/scenarios.md](docs/scenarios.md) | Organizers (spoilers) | Every scenario: design, ATT&CK mapping, mitigation |
| [docs/integration.md](docs/integration.md) | Organizers (spoilers) | Flag matrix, credentials model, layers |
| [docs/lessons-learned.md](docs/lessons-learned.md) | Everyone | What broke in the live runs and why |
| [docs/Tenant-0-ProLab-Overview.pdf](docs/Tenant-0-ProLab-Overview.pdf) | Sharing (spoilers) | A short presentation of the lab: design, attack chain, delivery |
| [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) | Contributors | How to report a problem, run the tests and send a change |

## Status

What has been proven, and how:

| Part | State |
|---|---|
| **Lite on Windows 11 + VirtualBox** | Built from scratch on a real PC: the playbook ends with no failures, `lab verify` is green and the scoreboard accepts all 13 flags of the deployment |
| **The whole chain** (objectives 1–13) | Played in order from a Kali on the edge network against a fresh build on VMware Workstation, with nothing a player does not have: the scoreboard accepted the 13 flags and they matched the deployment's answer sheet. Objectives 1–5 had been exploited before on a VirtualBox build |
| **GW01 + WEB01** | Booted for real in CI (GitHub runner + VirtualBox): playbook, containers, sites and scoreboard, also after a reboot, and WEB01 still answers the players' network then |
| **Ansible** | One pinned release from PyPI, nothing from Ansible Galaxy. The whole lite lab was built live with it (the VMware build below), GW01 and WEB01 are built with it in CI, and CI checks that it has every module and option the playbooks use |
| **VMware Workstation** | Lite built from scratch on a real PC (Windows 11, Workstation 26): the playbook ends with no failures and `lab verify` is green, also after `lab stop` and `lab start`, `lab snapshot` and `lab reset`. It is the build the whole chain was played on. Its Windows setup and the way it finds each VM are also tested in CI against Vagrant's real VMware utility. It has not been built on a Linux host |
| **Extended profile** | Experimental: its four extra machines have not been built live in the lab's current form, and BKP01 has no objective yet |
| **Linux and macOS hosts** | `lab.sh` is tested in CI and the two Linux VMs are built on a Linux runner; the complete lab has not been built live on these hosts |

## Contributing

Something does not build? `lab diagnose <log>` explains most failures and the
[troubleshooting table](docs/getting-started.md#9-if-something-fails) covers the
rest. If neither helps, open an issue with the output of `lab check` and the log:
[CONTRIBUTING.md](CONTRIBUTING.md) says what to include and how to send a change.
Please keep solutions and flags out of issues and pull requests.

## Authors

[Aleix Pascual](https://github.com/apascual-sec) and [Álvaro Berná](https://github.com/alvaroblfzz).

## License

[MIT](LICENSE). The fonts shipped with the sites and the software the lab downloads
keep their own licences: see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
