<div align="center">

# Hey, welcome to my profile 👋

**Future sysadmin · Self-hosting nerd · Homelab tinkerer**

Retraining as an IT Specialist for System Integration (FISI) and looking for an 8.5-month IT internship.

</div>

---

## About me

I like building things myself and understanding how all the pieces fit together. My homelab is my playground for Linux, networking, containers and automation, and it's where I've picked up most of my hands-on IT skills.

> [!NOTE]
> **All of this is a hobby.** I'm a vibe coder: I build code together with AI and I don't have deep programming knowledge. My real strength is infrastructure (Linux, Docker, networking), and that's the career I'm training for.

| | |
|---|---|
| **Training** | IT Specialist for System Integration (FISI) |
| **Looking for** | An 8.5-month IT internship (system integration, sysadmin, infrastructure or support) |
| **Homelab** | Proxmox VE, Docker, Pi-hole, Tailscale, Cloudflare Tunnel |
| **Also running** | A rented Hetzner dedicated server |
| **Why** | Because it's fun |

---

## What I'm working on

**Recently shipped**
- **Redundant DNS filtering for my whole tailnet.** Every device on Tailscale uses my Pi-hole (curated HaGeZi blocklists, Quad9 upstream, DNSSEC). A second Pi-hole on the Hetzner server acts as a fallback and is only reachable through Tailscale, with no public port.
- **Tighter Tailscale setup.** New devices need my approval, client devices re-authenticate regularly, servers stay connected, and local router names resolve through split DNS.
- **Cloudflare Tunnel at home.** Admin web UIs and browser SSH are reachable from anywhere behind a Zero Trust login, still with zero open ports.

**Next up**
- A dedicated Crafty Controller VM for my modded Minecraft servers, with players connecting through playit.gg
- Moving the remaining services from the Hetzner server to my own hardware at home
- Off-site backups

**Learning**
- Automation, cybersecurity basics, proper backups, and keeping setups clean, documented and reproducible

---

## Tech stack

| Area | Tools |
|---|---|
| **Virtualization & OS** | ![Proxmox](https://img.shields.io/badge/Proxmox_VE-E57000?style=for-the-badge&logo=proxmox&logoColor=white) ![Debian](https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white) ![Ubuntu Server](https://img.shields.io/badge/Ubuntu_Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black) ![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white) |
| **Containers & Management** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Dockge](https://img.shields.io/badge/Dockge-Compose_Manager-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![1Panel](https://img.shields.io/badge/1Panel-Server_Panel-0854C1?style=for-the-badge) ![Nodvard Deck](https://img.shields.io/badge/Nodvard_Deck-Homelab_Dashboard-5B5BD6?style=for-the-badge) |
| **Networking & DNS** | ![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white) ![Pi-hole](https://img.shields.io/badge/Pi--hole-96060C?style=for-the-badge&logo=pihole&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-Tunnel_+_Access-F38020?style=for-the-badge&logo=cloudflare&logoColor=white) ![Nginx Proxy Manager](https://img.shields.io/badge/Nginx_Proxy_Manager-F15833?style=for-the-badge&logo=nginxproxymanager&logoColor=white) ![playit.gg](https://img.shields.io/badge/playit.gg-Game_Tunnel-1E1E1E?style=for-the-badge) |
| **Security** | ![Fail2ban](https://img.shields.io/badge/Fail2ban-Hardening-2E7D32?style=for-the-badge) ![UFW](https://img.shields.io/badge/UFW-Firewall-2E7D32?style=for-the-badge) ![Zero Trust](https://img.shields.io/badge/Cloudflare_Access-Zero_Trust-F38020?style=for-the-badge&logo=cloudflare&logoColor=white) |
| **Self-hosted apps** | ![Jellyfin](https://img.shields.io/badge/Jellyfin-00A4DC?style=for-the-badge&logo=jellyfin&logoColor=white) ![Immich](https://img.shields.io/badge/Immich-4250AF?style=for-the-badge&logo=immich&logoColor=white) ![Home Assistant](https://img.shields.io/badge/Home_Assistant-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white) ![Uptime Kuma](https://img.shields.io/badge/Uptime_Kuma-5CDD8B?style=for-the-badge&logo=uptimekuma&logoColor=white) ![AMP](https://img.shields.io/badge/AMP-Game_Server_Panel-4C9BE8?style=for-the-badge) |
| **Dev tools** *(vibe coded with AI)* | ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white) ![AI Assisted](https://img.shields.io/badge/AI_Assisted-Coding-1F8A70?style=for-the-badge) |

I've also worked with **WireGuard** before and know my way around it a bit, but these days Tailscale handles my remote access.

---

## My homelab

The homelab runs on a **refurbished Intel mini PC** with **Proxmox VE** as the hypervisor, plus a **Raspberry Pi 400** for smart home stuff. One VM per job, small and easy to roll back.

| Guest | What it does |
|---|---|
| **Docker VM** (Debian) | Jellyfin, Immich, Dockge and an `edge` stack with cloudflared + Nginx Proxy Manager |
| **Dashboard VM** (Debian) | [Nodvard Deck](https://github.com/nodvard/deck), my dashboard for Proxmox, the Raspberry Pi and the Hetzner server |
| **LXC container** | Pi-hole, the DNS filter for every device on my tailnet |
| **Test VMs** | A couple of desktop VMs for trying things out |

**Getting in without open ports.** My home router doesn't allow port forwarding, so there are two ways in:
- **Tailscale** for everything, including the media stack. New devices need approval, and Tailscale hands out both of my Pi-holes as DNS servers.
- **Cloudflare Tunnel** (outbound only) for admin web UIs and browser SSH, with every hostname behind Cloudflare Access. Jellyfin and Immich deliberately stay Tailscale-only.

**DNS.** Pi-hole uses curated HaGeZi lists instead of a pile of overlapping ones, forwards to Quad9 and validates DNSSEC. A twin on the Hetzner server takes over if the home one is down.

```mermaid
flowchart TB
    Remote(["Remote devices<br/>phone / laptop"])
    TS["Tailscale<br/>mesh VPN"]
    CF["Cloudflare<br/>Tunnel + Access login"]
    PH2["Fallback Pi-hole<br/>on Hetzner"]

    subgraph Home["Home network"]
        direction TB
        Router["FRITZ!Box<br/>router + local DNS"]

        subgraph Mini["Intel mini PC · Proxmox VE"]
            direction TB
            subgraph VM["Debian VM · Docker"]
                direction TB
                Mgmt["Dockge<br/>compose management"]
                subgraph Edge["Edge stack"]
                    CFD["cloudflared"]
                    NPM["Nginx Proxy Manager"]
                end
                subgraph Media["Media stack"]
                    JF["Jellyfin"]
                    IM["Immich"]
                end
                Disk[("2 TB media disk")]
                JF --> Disk
                IM --> Disk
            end
            subgraph DeckVM["Debian VM · Docker"]
                Deck["Nodvard Deck<br/>dashboard"]
            end
            subgraph LXC["LXC container"]
                PH["Pi-hole<br/>DNS filtering"]
            end
            Crafty["Debian VM · Crafty Controller<br/>(planned)"]
        end

        subgraph Pi["Raspberry Pi 400 · Ubuntu Server + CasaOS"]
            HA["Home Assistant"]
        end

        Clients(["Local clients"])
    end

    Players(["Players"])
    Playit["playit.gg<br/>game tunnel"]

    Remote --> TS
    Remote -- "HTTPS" --> CF
    TS --> Mini
    TS --> Pi
    TS -. "DNS" .-> PH
    TS -. "DNS fallback" .-> PH2
    TS -. "fritz.box names" .-> Router
    CF -. "outbound tunnel" .-> CFD
    CFD --> NPM
    NPM -. "web UIs" .-> Deck
    NPM -. "web UIs" .-> Mgmt
    NPM -. "web UIs" .-> PH
    Players --> Playit
    Playit -.-> Crafty
    Clients --> Router
    Mgmt -. "manages" .-> Media
    Deck -. "monitors" .-> Mini
    Deck -. "manages" .-> Pi
```

---

## Bonus: my rented server (Hetzner)

Separate from the homelab, I run an unmanaged **dedicated server at Hetzner** (Debian + Docker, managed with 1Panel). It hosts the things that need a public face, and I'm slowly moving its workloads to my own hardware.

- **Nginx Proxy Manager:** reverse proxy with HTTPS for public services
- **AMP:** heavily modded Minecraft servers (moving home to Crafty Controller)
- **Self-hosted apps:** Jellyfin, Calibre-Web, a RustDesk relay, Uptime Kuma, CouchDB for Obsidian sync and a few small tools
- **Fallback Pi-hole:** runs behind its own Tailscale sidecar container, so it has no public port at all
- **SSH + Fail2ban:** hardened remote access
- **Off-site backups:** planned

```mermaid
flowchart TB
    Internet(["Internet"])
    Tailnet(["Tailscale<br/>my devices"])

    subgraph HZ["Hetzner dedicated server · Debian"]
        direction TB
        F2B["SSH + Fail2ban"]
        NPM["Nginx Proxy Manager<br/>reverse proxy + HTTPS"]
        Panel["1Panel<br/>server management"]

        subgraph Dock["Docker workloads"]
            direction TB
            Apps["Self-hosted apps"]
            Games["AMP game servers<br/>Minecraft modpacks"]
            subgraph DNS2["Fallback DNS · no public port"]
                TSC["Tailscale sidecar"]
                PH2["Pi-hole"]
            end
        end

        NPM --> Apps
        NPM --> Games
        Panel -. "manages" .-> Dock
        TSC --- PH2
    end

    Deck2["Nodvard Deck<br/>on my home server"]
    Backup[("Off-site backups<br/>planned")]

    Internet -- "HTTPS" --> NPM
    Internet -- "SSH" --> F2B
    Tailnet -. "DNS" .-> TSC
    Deck2 -. "manages" .-> HZ
    Dock -. "scheduled dumps" .-> Backup
```

---

## Hardware

| Machine | Role | Specs |
|---|---|---|
| **Home server** | Proxmox VE host (Docker VM, dashboard VM, Pi-hole LXC, test VMs) | Refurbished Acer Veriton N4660G · Intel Core i5-9500T · 16 GB RAM · 512 GB SSD · 1 TB Netac NVMe · 2 TB media disk |
| **Raspberry Pi 400** | Smart home | Ubuntu Server + CasaOS · Home Assistant |
| **Hetzner server** | Public services, game servers, fallback DNS | Intel Core i7-6700 (4C/8T) · Intel HD 530 iGPU · ~62 GiB RAM · ~3.5 TB storage |
| **Gaming PC** | Gaming and daily driver | AMD Ryzen 7 5700X · MSI MPG B550 Gaming Plus · AMD Radeon RX 9060 XT 16 GB · 32 GB RAM |

---

## What I build and run

| Project | What it is | Tech |
|---|---|---|
| **Home media and photos** | My own media server and photo library | Jellyfin, Immich, Docker |
| **Game server hosting** | Heavily modded Minecraft servers, tuned with profiling | AMP, Crafty Controller (planned), playit.gg, Docker, Java |
| **Network services** | Redundant DNS filtering (home + Hetzner), mesh VPN, Zero Trust tunnel, reverse proxy with TLS | Pi-hole, HaGeZi, Quad9, Tailscale, Cloudflare Tunnel + Access, Nginx Proxy Manager |
| **Smart home** | Home automation on a Raspberry Pi | Home Assistant, Docker, Raspberry Pi |
| **Client-side mods** | Hobby mods and addons for games, built with AI help | Java |

---

## How I work

| | |
|---|---|
| **Fun first** | This is my hobby. I build things because I enjoy it |
| **Hands-on** | I learn fastest by building, breaking and fixing real systems |
| **Honest about code** | I use AI assistants to write code and I'm upfront that I'm not a deep programmer. Code is a tool; my focus is getting systems running and understanding the infrastructure around them |
| **Safe changes** | Back up first, plan the change, keep a rollback, then verify it actually works |
| **Write it down** | Every bigger change gets documented, so future me knows what past me did |

---

## GitHub stats

<div align="center">

![GitHub stats](./profile/stats.svg)
![Top languages](./profile/top-langs.svg)

</div>

---

<div align="center">

## Let's connect

I'm looking for an **IT internship (8.5 months)** in system integration or administration.<br/>
Feel free to reach out via GitHub, or open an issue or discussion on one of my repos.

<sub>Built with Markdown, Mermaid and way too much curiosity.</sub>

</div>
