<div align="center">

# Hey there, welcome to my profile! 👋

### Future sysadmin · Self-hosting nerd · Homelab tinkerer

![FISI](https://img.shields.io/badge/FISI-in_training-0A66C2?style=flat-square)
![Internship](https://img.shields.io/badge/Internship-open_to_offers-2EA44F?style=flat-square)
![Built for](https://img.shields.io/badge/built_for-fun-FF69B4?style=flat-square)
![Vibe coded](https://img.shields.io/badge/code-vibe_coded_with_AI-8A2BE2?style=flat-square)

</div>

---

## 👋 About Me

I love building stuff myself and seeing how it all fits together. My homelab is my playground for Linux, networking, containers and automation, and honestly it's where I've learned most of my practical IT skills.

> [!NOTE]
> **All of this is just for fun.** I'm a vibe coder: I build things together with AI and I don't have deep code knowledge. Where I actually shine is infrastructure (Linux, Docker, networking), and that's the career I'm training for.

| | |
|---|---|
| 🎓 **Training** | IT Specialist for System Integration (FISI) |
| 🔎 **Looking for** | An 8.5-month IT internship |
| 🏠 **Homelab** | Proxmox VE, Docker, Pi-hole, Tailscale, Cloudflare Tunnel |
| ☁️ **Also running** | A rented Hetzner dedicated server |
| 🎮 **Why** | Because it's fun |

---

## 🎯 What I'm Up To Right Now

- 🎓 **Retraining as an IT Specialist for System Integration (FISI):** networking, servers, security and IT projects. My Proxmox box doubles as my practice lab for the coursework
- 🔎 **Hunting for an 8.5-month internship in IT** (system integration, sysadmin, infrastructure or support). If you've got an opening or know someone who does, hit me up!
- 🏠 **Building out my homelab:** Proxmox VE on a refurbished Intel mini PC, with separate VMs for Docker and my dashboard, an LXC container for Pi-hole, a media stack and remote access via Tailscale
- 🌐 **Just shipped:** a Cloudflare Tunnel with Nginx Proxy Manager at home, so my admin web UIs (and SSH in the browser) are reachable from anywhere behind a Zero Trust login, still with zero open ports
- 🎮 **Next up:** a dedicated Crafty Controller VM for my modded Minecraft servers, with players connecting through playit.gg
- 📦 **Moving house (for my servers):** migrating services from my rented Hetzner server to my own hardware at home
- 📚 **Learning:** more automation, cybersecurity basics, proper backups, and keeping my setups clean and reproducible

---

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| **Virtualization & OS** | ![Proxmox](https://img.shields.io/badge/Proxmox_VE-E57000?style=for-the-badge&logo=proxmox&logoColor=white) ![Debian](https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white) ![Ubuntu Server](https://img.shields.io/badge/Ubuntu_Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black) ![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white) |
| **Containers & Management** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Dockge](https://img.shields.io/badge/Dockge-Compose_Manager-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Nodvard Deck](https://img.shields.io/badge/Nodvard_Deck-Homelab_Dashboard-5B5BD6?style=for-the-badge) |
| **Self-Hosted Apps** | ![Jellyfin](https://img.shields.io/badge/Jellyfin-00A4DC?style=for-the-badge&logo=jellyfin&logoColor=white) ![Immich](https://img.shields.io/badge/Immich-4250AF?style=for-the-badge&logo=immich&logoColor=white) ![Home Assistant](https://img.shields.io/badge/Home_Assistant-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white) ![AMP](https://img.shields.io/badge/AMP-Game_Server_Panel-4C9BE8?style=for-the-badge) ![Crafty Controller](https://img.shields.io/badge/Crafty_Controller-planned-6C757D?style=for-the-badge) |
| **Networking & Security** | ![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-Tunnel_+_Access-F38020?style=for-the-badge&logo=cloudflare&logoColor=white) ![Pi-hole](https://img.shields.io/badge/Pi--hole-96060C?style=for-the-badge&logo=pihole&logoColor=white) ![Nginx Proxy Manager](https://img.shields.io/badge/Nginx_Proxy_Manager-F15833?style=for-the-badge&logo=nginxproxymanager&logoColor=white) ![playit.gg](https://img.shields.io/badge/playit.gg-Game_Tunnel-1E1E1E?style=for-the-badge) ![Fail2ban](https://img.shields.io/badge/Fail2ban-Hardening-2E7D32?style=for-the-badge) ![UFW](https://img.shields.io/badge/UFW-Firewall-2E7D32?style=for-the-badge) |
| **Dev Tools** *(vibe coded with AI)* | ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white) ![AI Assisted](https://img.shields.io/badge/AI_Assisted-Coding-1F8A70?style=for-the-badge) |

> I've also worked with **WireGuard** before and know my way around it a bit, but these days Tailscale handles my remote access.

---

## 🏠 My Homelab

My homelab runs on a **refurbished Intel mini PC** with **Proxmox VE** as the hypervisor, plus a **Raspberry Pi 400** for smart home stuff.

- 🐳 **Docker VM (Debian):** runs Jellyfin, Immich, Dockge and an `edge` stack with cloudflared + Nginx Proxy Manager
- 🎛️ **Nodvard Deck VM (Debian):** its own small VM for [Nodvard Deck](https://github.com/nodvard/deck), my self-hosted dashboard that keeps an eye on Proxmox, the Raspberry Pi and the Hetzner server from one place
- 📦 **LXC container:** runs Pi-hole for DNS filtering on the devices I point at it
- 🧪 **Test VMs:** a couple of desktop VMs for trying things out
- 🔐 **No open ports:** my home router doesn't allow port forwarding, so I use two paths in:
  - **Tailscale** for everything, including the media stack
  - **Cloudflare Tunnel** (outbound only) for admin web UIs and browser SSH, every hostname locked behind Cloudflare Access. Jellyfin and Immich deliberately stay Tailscale-only

```mermaid
flowchart TB
    Remote(["📱 Remote Devices<br/>phone / laptop"])
    TS["Tailscale<br/>mesh VPN"]
    CF["Cloudflare<br/>Tunnel + Access login"]

    subgraph Home["🏠 Home Network"]
        direction TB
        Router["FRITZ!Box<br/>router + DNS"]

        subgraph Mini["Intel Mini PC · Proxmox VE"]
            direction TB
            subgraph VM["Debian VM · Docker"]
                direction TB
                Mgmt["Dockge<br/>compose management"]
                subgraph Edge["Edge Stack"]
                    CFD["cloudflared"]
                    NPM["Nginx Proxy Manager"]
                end
                subgraph Media["Media Stack"]
                    JF["Jellyfin"]
                    IM["Immich"]
                end
                Disk[("2 TB media disk")]
                JF --> Disk
                IM --> Disk
            end
            subgraph DeckVM["Debian VM · Docker"]
                Deck["Nodvard Deck<br/>management dashboard"]
            end
            subgraph LXC["LXC Container"]
                PH["Pi-hole<br/>DNS filtering"]
            end
            Crafty["Debian VM · Crafty Controller<br/>(planned)"]
        end

        subgraph Pi["Raspberry Pi 400 · Ubuntu Server + CasaOS"]
            HA["Home Assistant"]
        end

        Clients(["💻 Local Clients"])
    end

    Players(["🎮 Players"])
    Playit["playit.gg<br/>game tunnel"]

    Remote --> TS
    Remote -- "HTTPS" --> CF
    TS --> Mini
    TS --> Pi
    CF -. "outbound tunnel" .-> CFD
    CFD --> NPM
    NPM -. "web UIs" .-> Deck
    NPM -. "web UIs" .-> Mgmt
    NPM -. "web UIs" .-> PH
    Players --> Playit
    Playit -.-> Crafty
    Clients --> Router
    Clients -. "DNS (some devices)" .-> PH
    Mgmt -. "manages" .-> Media
    Deck -. "monitors" .-> Mini
    Deck -. "manages" .-> Pi
```

---

## ☁️ Bonus: My Rented Server (Hetzner)

Separate from the homelab, I also run an unmanaged **dedicated server at Hetzner** (Debian + Docker). It's home to the stuff that needs a public face, and I'm slowly moving its workloads over to my own hardware.

- 🌐 **Nginx Proxy Manager:** reverse proxy with HTTPS for public services
- 🎮 **AMP:** heavily modded Minecraft game servers (moving home to Crafty Controller)
- 🛡️ **SSH + Fail2ban:** hardened remote access
- 🧰 **1Panel:** server management
- 💾 **Off-site backups:** planned

```mermaid
flowchart TB
    Internet(["🌐 Internet"])

    subgraph HZ["Hetzner Dedicated Server · Debian"]
        direction TB
        F2B["SSH + Fail2ban<br/>hardened access"]
        NPM["Nginx Proxy Manager<br/>reverse proxy + HTTPS"]
        Panel["1Panel<br/>server management"]

        subgraph Dock["Docker Workloads"]
            direction TB
            Apps["Self-hosted Apps"]
            Games["AMP Game Servers<br/>Minecraft modpacks"]
        end

        NPM --> Apps
        NPM --> Games
        Panel -. "manages" .-> Dock
    end

    Deck2["Nodvard Deck<br/>hosted on my home server"]
    Backup[("Off-site Backups<br/>planned")]

    Deck2 -. "manages" .-> HZ
    Internet -- "HTTPS" --> NPM
    Internet -- "SSH" --> F2B
    Dock -. "scheduled dumps" .-> Backup
```

---

## 🖥️ Hardware

| Machine | Role | Specs |
|---|---|---|
| 🏠 **Home server** | Proxmox VE host (Docker VM, Nodvard Deck VM, Pi-hole LXC, test VMs) | Refurbished Acer Veriton N4660G · Intel Core i5-9500T · 16 GB RAM · 512 GB SSD · 1 TB Netac NVMe · 2 TB media disk |
| 🍓 **Raspberry Pi 400** | Smart home | Ubuntu Server + CasaOS · Home Assistant |
| ☁️ **Hetzner server** | Public services and game servers | Intel Core i7-6700 (4C/8T) · Intel HD 530 iGPU · ~62 GiB RAM · ~3.5 TB storage |
| 🎮 **Gaming PC** | Gaming and daily driver | AMD Ryzen 7 5700X · MSI MPG B550 Gaming Plus · AMD Radeon RX 9060 XT 16 GB · 32 GB RAM |

---

## 🚀 What I Build & Run

| Project | What it is | Tech |
|---|---|---|
| 🎬 **Home media & photos** | My own media server and photo library | Jellyfin, Immich, Docker |
| 🎮 **Game server hosting** | Heavily modded Minecraft servers, tuned with profiling | AMP, Crafty Controller (planned), playit.gg, Docker, Java |
| 🧩 **Client-side mods** | Hobby mods and addons for games, built with AI help | Java |
| 🌐 **Network services** | DNS-level ad/tracker blocking, mesh VPN, Zero Trust tunnel, reverse proxy with TLS | Pi-hole, Tailscale, Cloudflare Tunnel + Access, Nginx Proxy Manager |
| 💡 **Smart home** | Home automation running on a Raspberry Pi | Home Assistant, Docker, Raspberry Pi |

**The fun bits**

- 🧱 **Virtualized base:** Proxmox VE underneath, one VM per job, Pi-hole in an LXC
- 🚪 **Remote access without port forwarding:** Tailscale plus a Cloudflare Tunnel with an extra login in front of every admin UI
- 🎮 **Squeezing performance:** profiling and tuning hungry Minecraft modpack servers
- 🔁 **Migration mode:** planning and moving services, data and media between hosts step by step

---

## 🧰 How I Roll

| | |
|---|---|
| 🎉 **Fun first** | This is my hobby. I build things because it's enjoyable, not because I have to |
| 🔧 **Hands-on** | I learn fastest by building, breaking and fixing real systems |
| 🤖 **Vibe coding, honestly** | I use AI assistants to write code, and I'm upfront that I don't have deep programming knowledge. Code is a tool for me; my focus is getting systems running and understanding the infrastructure around them |
| 🛠️ **Tooling** | VS Code, Git and AI assistance |
| 🧠 **Mindset** | Troubleshoot step by step, document what I did, keep a rollback plan, keep things simple |

---

<div align="center">

## 📫 Let's Connect

I'm actively looking for an **IT internship (8.5 months)** in system integration or administration.<br/>
Feel free to reach out via GitHub, or open an issue or discussion on one of my repos.

<sub>Built with Markdown, Mermaid and way too much curiosity. 🛠️</sub>

</div>
