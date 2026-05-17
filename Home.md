# Oak Network — Wiki

> **Purchase required.** These docs assume you already own a valid license from [BuiltByBit](https://builtbybit.com/resources/oak-network-l-10-gamemodes-in-1-lobby.28121/).  
> For support, join the [Discord server](https://discord.gg/23azaUMH8N) or add `oak7701` on Discord.

---

## Table of Contents

1. [Overview](#overview)
2. [Hosting Options](#hosting-options)
3. [Selecting a Hosting Service](#selecting-a-hosting-service)
4. [Installing on PC](#installing-on-pc)
5. [Installing on a Web Host](#installing-on-a-web-host)
   - [With Addons (Network Setup)](#with-addons-network-setup)
   - [Base Server Only (Standalone)](#base-server-only-standalone)
6. [Admin Commands](#admin-commands)
   - [General](#general-commands)
   - [Proxy](#proxy)
   - [Lobby & Minigames](#lobby--minigames)
   - [Survival](#survival)
   - [Skyblock](#skyblock)
   - [Prison](#prison)
   - [Factions](#factions)
7. [Setting Up a Webstore (Tebex)](#setting-up-a-webstore-tebex)
   - [Minigame Ranks](#minigame-ranks)
   - [Gamemode Ranks (Survival / Skyblock / Prison / Factions)](#gamemode-ranks)
8. [FAQs](#faqs)
9. [Terms of Service](#terms-of-service)
10. [Credits](#credits)

---

## Overview

Oak Network is a plug-and-play Minecraft server network with **10 game modes in a single setup**:

| Game Mode | Server |
|---|---|
| Bedwars | Lobby & Minigames |
| Skywars | Lobby & Minigames |
| TNT Run | Lobby & Minigames |
| Build Battle | Lobby & Minigames |
| Duels | Lobby & Minigames |
| The Bridge | Lobby & Minigames |
| Survival | Survival Addon |
| Skyblock | Skyblock Addon |
| Prison | Prison Addon |
| Factions | Factions Addon |

---

## Hosting Options

You can either host the server **on your own PC** or use a **third-party hosting provider**.

### PC Hosting

| | |
|---|---|
| ✅ **Pros** | Easy setup — extract and run instantly. Completely free. |
| ❌ **Cons** | Server only runs while your PC is on. Requires port forwarding (or [Playit.gg](https://playit.gg/)). |

### Third-Party Hosting

| | |
|---|---|
| ✅ **Pros** | Server is online 24/7. Players can connect immediately. |
| ❌ **Cons** | Monthly cost. More complex setup. (Purchase the installation addon to have Oak set it up for you.) |

---

## Selecting a Hosting Service

> ⚠️ **Required** if you're setting up on a web host or have bought the installation addon. Skip this if hosting on your PC.

### RAM Requirements by Package

| Package / Addon | Game Modes Included | Minimum RAM |
|---|---|---|
| Default / Minigames | Bedwars, Skywars, TNT Run, Build Battle, Duels, The Bridge + Lobby | 4 GB |
| Proxy | Required only if you have addons | 0.5 GB (512 MB) |
| Survival Addon | Survival | 4 GB |
| Skyblock Addon | Skyblock | 4 GB |
| Prison Addon | Prison | 4 GB |
| Factions Addon | Factions | 2.5 GB |

> 💡 Minecraft 1.20+ requires significant resources. For Survival, Prison, and Skyblock, aim for **4–10 GB RAM** for 5–10 players. Avoid budget hosting.

### Purchasing Options

**Option 1 — Buy individual servers** (best for fewer or no addons)

- Default only → 1 server, 4 GB RAM
- Default + Prison → 3 servers: 4 GB + 2.5 GB + 0.5 GB (proxy)
- All 4 addons → 6 servers, ~16 GB total

**Option 2 — Buy one large server and split it** (if your host supports server splitting)

Calculate total RAM from the table above, buy one server, then split it into the required sub-servers.

**Option 3 — VPS**

Get a Windows or Linux VPS with total required RAM. A Linux VPS with Pterodactyl is the most professional option (Oak handles Pterodactyl setup if you bought the installation addon).

### Recommended Hosts

Oak's recommended partner: **[Four Seasons Hosting](https://fourseasonshosting.com/client/aff.php?aff=77)** — use code `theshiper` for 16% off for 6 months.

Other popular hosts: [Wither](https://client.witherhosting.com/?affid=1939) · [Bisect](https://www.bisecthosting.com/clients/aff.php?aff=6595) · [Apex](https://billing.apexminecrafthosting.com/aff.php?aff=15115) · [ShockByte](https://shockbyte.com/billing/aff.php?aff=10666) · [Sparked](https://billing.sparkedhost.com/aff.php?aff=2763) · [GGServers](https://ggservers.com/billing/aff.php?aff=6968) · [Hostinger](https://www.hostg.xyz/aff_c?offer_id=815&aff_id=205677)

---

## Installing on PC

### Requirements

- Windows OS (other OSs work but are not covered here)
- Free disk space: 200–300 MB for base server, 1.5–2.5 GB for all addons
- Free RAM: 3–4 GB for base server, 4–16 GB for all addons
- [WinRAR](https://www.win-rar.com/download.html) or [7-Zip](https://www.7-zip.org/download.html)

### Steps

1. Download the setup from the resource page on BuiltByBit.
2. Download any addons you've purchased.
3. Place all downloaded files in a folder of your choice.
4. Right-click the archives → **Extract Here**.
5. Open each extracted folder and add the dependencies listed in the included text file.
6. Inside the folder, find `server.bat` (or `server`) and double-click it to launch the server console.
7. Open Minecraft → **Multiplayer** → add IP `localhost` → connect.

### Letting Other Players Join

**Port forwarding:** Follow [this WikiHow guide](https://www.wikihow.com/Portforward-Minecraft) or [this YouTube tutorial](https://www.youtube.com/watch?v=X75GbRaGzu8).

**No port forwarding:** Use [Playit.gg](https://playit.gg/) — it tunnels players to your PC through their cloud.

---

## Installing on a Web Host

> 💡 Video tutorials are available on the Oak Network GitBook for both setups (with addons and base-only).

### Java & JAR Version Reference

| Server | Java Version | Server JAR |
|---|---|---|
| Base Server (6 Minigames) | Java 11 | Spigot / Paper 1.8.8 |
| Proxy Server | Latest | Latest |
| Survival Addon | Java 21 | Spigot / Paper 1.21.4 |
| Skyblock Addon | Java 21 | Spigot / Paper 1.21.4 |
| Prison Addon | Java 21 | Spigot / Paper 1.21.4 |
| Factions Addon | Java 8 | Spigot / Paper 1.8.8 |

> ⚠️ Setting the wrong Java version will cause most plugins to fail.

---

### With Addons (Network Setup)

> Follow this path if you purchased Survival, Skyblock, Prison, or Factions.

#### Step 1 — Download & Extract

1. Download the setup and all purchased addons from BuiltByBit.
2. Extract each archive with WinRAR.
3. Open each folder and add the listed dependencies.

#### Step 2 — Upload Files via FileZilla

1. Select all server files (skip `jdk-11.0.13`) and archive them as `.zip` (avoid `.rar` — some hosts block it).
2. Download and open [FileZilla](https://filezilla-project.org/download.php).
3. Locate your host's FTP/SFTP details (Host, Username, Port, Password) — usually found in the File Manager or Settings tab of your hosting panel.
4. Enter the credentials into FileZilla's top bar and connect.
5. Delete any existing files on the server side (right panel).
6. Drag and drop your `.zip` into the server directory.
7. After uploading, open your host's File Manager and extract the `.zip`.

Repeat this process for each server: `Velocity`, `Lobby and Minigames`, and each addon.

#### Step 3 — Configure Each Server

In your hosting panel's Startup or Settings tab:

- Set **Java version** and **server JAR** according to the table above.
- Set the startup jar filename to `server.jar`.
- **For Lobby & Minigames only:** Add the following to startup parameters before `-jar server.jar`:

```
-javaagent:slimeworldmanager-classmodifier.jar
```

> ⚠️ Without this, the server will fail with: `Failed to find ClassModifier classes. Are you sure you installed it correctly?`

#### Step 4 — Link Servers via Velocity

1. Open your Velocity proxy server directory.
2. Edit `velocity.toml`.
3. Scroll to the IPs section and fill in the internal IPs of each game server (visible in each server's console).

#### Step 5 — Start the Servers

Start all servers. Startup takes ~60 seconds. Connect using the Velocity proxy IP.

---

### Base Server Only (Standalone)

> Follow this path if you only purchased the base package with no addons.

#### Step 1 — Make the Server Standalone

After extracting, you will have a `Velocity` folder and a `Lobby and Minigames` folder. You only need `Lobby and Minigames`.

1. Delete the `Velocity` folder.
2. Open `spigot.yml` inside `Lobby and Minigames` and change:
   ```yaml
   bungeecord: true
   ```
   to:
   ```yaml
   bungeecord: false
   ```
3. Open `server.properties` and change:
   ```
   online-mode=false
   ```
   to:
   ```
   online-mode=true
   ```

#### Step 2 — Upload & Configure

Follow the same FileZilla upload steps as above for the single `Lobby and Minigames` folder.

In your hosting panel:
- Set Java version to **Java 11**.
- Set startup jar to `server.jar`.
- Add to startup parameters:
  ```
  -javaagent:slimeworldmanager-classmodifier.jar
  ```

#### Step 3 — Start

Start the server and connect with the host's IP.

---

## Admin Commands

> Replace `{username}` with the target player's username and `{amount}` with a number.

### General Commands

These work across all servers.

| Action | Command |
|---|---|
| Make player operator (console) | `op {username}` |
| Make player operator (in-game) | `/op {username}` |
| Change player rank | `/lp user {username} parent set {rank}` |
| Change gamemode | `/gamemode {survival/creative/spectator}` or `/gmc` / `/gms` |
| Ban player | `/ban {username} {reason}` |
| Kick player | `/kick {username} {reason}` |
| Mute player | `/mute {username}` or `/mute {username} {time} {reason}` |
| Give money | `/eco give {username} {amount}` |
| Open admin menu | `/admin` |

**Available ranks:**

| Category | Ranks |
|---|---|
| Admin ranks | `helper` · `trialmod` · `moderator` · `srmod` · `admin` · `manager` · `developer` · `owner` |
| Minigames / Lobby | `default` · `vip` · `vip+` · `mvp` · `elite` · `legend` |
| Survival / Skyblock / Factions / Prison | `default` · `warlord` · `champion` · `wizzard` · `elite` · `exotic` |

---

### Proxy

| Action | Command |
|---|---|
| Switch servers | `/server` |

---

### Lobby & Minigames

| Action | Command |
|---|---|
| Give Mystery Boxes | `/gmysteryboxes give {username} {amount} {quality}` (quality: 1–5) |
| Give Mystery Dust | `/mysterydust add {username} {amount}` |
| Give Vote Crate | `/cc give virtual vote {amount} {username}` |
| Give Build Battle Supervotes | `/bba votes add {amount} {username}` |
| Reset DeliveryMan Rewards | `/reward reset {username}` (username is case-sensitive) |
| Force start Bedwars | `/bw start debug` |
| Force start Skywars | `/sw start` |

---

### Survival

| Action | Command |
|---|---|
| Claim admin panel | `/claim admin` |
| Give Crates | `/excellentcrates key give {username} {crate} {amount}` |
| Reset Daily/Weekly Rewards | `/axrewards reset {username}` |

**Crate types:** `vote` · `weekly` · `rankup` · `economy` · `netherite`

---

### Skyblock

| Action | Command |
|---|---|
| Give Crates | `/cr give to {username} {crate} {amount}` |
| Island admin panel | `/is admin` |

**Crate types:** `vote` · `weekly` · `monthly` · `magical` · `legendary`

---

### Prison

| Action | Command |
|---|---|
| Give Crates | `/crate give physical {crate} {amount} {username}` |
| All prison commands | [X-Prison Wiki](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions) |

**Crate types:** `common` · `rankup` · `economy` · `epic` · `legendary`

---

### Factions

| Action | Command |
|---|---|
| Give Mobcoins | `/mobcoins give {username} {amount}` |
| Give Mystery Bag | `/oti give {username} mysterybag {amount}` |
| Give Crate | `/crate give {username} {crate} {amount}` |
| Start KOTH event | `/koth start koth {seconds} {max_run_time}` |
| Start Stardrop event | `/stardrop start Castle` |
| Start Totem event | `/totem now totem` |

**Crate types:** `MIRACLE` · `mesozic` · `SETUP` · `spawner` · `VAST`

---

## Setting Up a Webstore (Tebex)

Oak recommends [Tebex/Buycraft](https://www.youtube.com/watch?v=O2lv6gQMXyA) for your webstore. The ranks below are pre-configured on the server — you simply sell them through Tebex.

---

### Minigame Ranks

| Rank | Tebex Command |
|---|---|
| VIP | `kit viprank {username}` |
| VIP+ | `kit vip+rank {username}` |
| MVP | `kit mvprank {username}` |
| Elite | `kit eliterank {username}` |
| Legend | `kit Legendrank {username}` |

#### Minigame Rank Perks Summary

| Rank | Notable Perks | Coins | Mystery Dust | Supervotes |
|---|---|---|---|---|
| VIP | /fly in lobbies, 4-star boxes | 1,000 | 50 | — |
| VIP+ | Everything in VIP, 5-star boxes, 2x Skywars multiplier | 3,000 | 100 | — |
| MVP | /nick, map selectors, 3x Skywars multiplier | 6,000 | 200 | 5 |
| Elite | Join full games, bypass gadget cooldowns, 4x Skywars | 12,000 | 400 | 15 |
| Legend | Chat colours, force start minigames, 5x Skywars | 20,000 | 800 | 35 |

---

### Gamemode Ranks

These ranks (Warlord → Champion → Wizzard → Elite → Exotic) apply across Survival, Skyblock, Prison, and Factions. Each rank includes all perks from ranks below it.

| Rank | Tebex Command |
|---|---|
| Warlord | `essentials:kit warlordrank {username}` |
| Champion | `essentials:kit championrank {username}` |
| Wizzard | `essentials:kit wizzardrank {username}` |
| Elite | `essentials:kit eliterank {username}` |
| Exotic | `essentials:kit exoticrank {username}` |

#### Rank Perk Summary — Survival

| Rank | Sethomes | Backpack Slots | Extras |
|---|---|---|---|
| Warlord | 4 | 2 | $5,000 · 1x Netherite Crate |
| Champion | 8 | 3 | $10,000 · 2x Netherite Crate · /ah |
| Wizzard | 15 | 4 | $20,000 · 3x Netherite Crate · /nick · /emoji |
| Elite | 22 | 5 | $40,000 · 3x Netherite + 1x Economy Crate · /feed |
| Exotic | 30 | 6 | $100,000 · 4x Netherite + 2x Economy Crate · /fly · Color Codes |

#### Rank Perk Summary — Prison

| Rank | Money | Tokens | Autominer | Sell/Token Multiplier |
|---|---|---|---|---|
| Warlord | $1M | 1,000 | 3 days | 2x (3 days) |
| Champion | $2M | 2,000 | 7 days | 2x (7 days) |
| Wizzard | $4M | 5,000 | 14 days | 3x (7 days) |
| Elite | $7M | 10,000 | 24 days | 3x (14 days) |
| Exotic | $10M | 20,000 | 30 days | 3x (30 days) |

#### Rank Perk Summary — Factions

| Rank | Money | Mobcoins | PVault | Sethomes |
|---|---|---|---|---|
| Warlord | 50k | 2k | /pv 2 | 2 |
| Champion | 100k | 4k | /pv 3 | 3 |
| Wizzard | 150k | 6k | /pv 4 | 4 |
| Elite | 200k | 8k | /pv 5 | 5 |
| Exotic | 250k + 3x Mystery Bag | 10k | /pv 6 | 6 |

---

## FAQs

<details>
<summary><strong>Is Oak Network profitable to run?</strong></summary>

Running a profitable Minecraft server is highly situational. If you have an established audience or fan base, it can be profitable through rank sales and donations. For most people, it requires significant investment in advertising with no guarantee of success, as the market is highly competitive. Buying Oak Network alone will not guarantee a player base.

</details>

<details>
<summary><strong>Is Oak Network worth buying?</strong></summary>

The base package plus the Survival/Skyblock Addon (~$30 total) offers strong value, especially for small communities or friend groups. The full setup with all addons runs around $45. Adding the Installation and Webstore service addons brings the total to ~$85. These service addons are optional — the wiki is designed so you can set up everything yourself. A **free test server** is available so you can try the setup before purchasing.

</details>

<details>
<summary><strong>The server won't start — error: "Failed to find ClassModifier classes"</strong></summary>

You need to modify your server's startup parameters. Add the following **before** `-jar server.jar`:

```
-javaagent:slimeworldmanager-classmodifier.jar
```

</details>

<details>
<summary><strong>Most plugins don't work / server won't start</strong></summary>

You are likely running the wrong Java or Minecraft version. Double-check the version chart in the [Installing on a Web Host](#installing-on-a-web-host) section and set each server correctly.

</details>

<details>
<summary><strong>Why is the Minigames server on 1.8.8? Can players on newer versions join?</strong></summary>

Minigame servers are optimized for 1.8.8 (the same as Hypixel, Pika Network, etc.) for performance and mechanics. Players on versions 1.7–1.21.x can still connect thanks to the ViaVersion plugin.

</details>

<details>
<summary><strong>Citizens plugin — which version do I need? Why are there no NPCs on first start?</strong></summary>

You need a **specific version** of Citizens for Lobby & Minigames and Factions. The required version is listed in the [resource dependencies on BuiltByBit](https://builtbybit.com/resources/10-gamemodes-in-1-lobby-oak-network.28121/field?field=dependencies).

</details>

<details>
<summary><strong>What do I do after buying the Branding Addon?</strong></summary>

Message Oak on [Discord](https://discord.com/invite/23azaUMH8N) or [BuiltByBit](https://builtbybit.com/members/oak-servers.305977/) with:

- Server Name (required)
- Server IP, Website, Discord Link, Voting Links, Server Logo (all optional)

</details>

<details>
<summary><strong>What do I do after buying the Installation Addon?</strong></summary>

Message Oak on Discord or BuiltByBit with your hosting panel details. Then either:

- Add `oak123987@gmail.com` as a sub-user on your panel, **or**
- Share your panel login credentials directly

</details>

<details>
<summary><strong>What do I do after buying the Webstore Addon?</strong></summary>

1. Create a Tebex account.
2. Add `oak123987@gmail.com` as a sub-user on Tebex.
3. If not already linked, provide your Minecraft hosting panel details so Oak can connect Tebex to your server.
4. Message Oak on Discord or BuiltByBit to get started.

</details>

<details>
<summary><strong>Who runs Oak Servers?</strong></summary>

Oak Servers is run by two brothers. "Oak" stands for "O and K" — their initials. They have over four years of combined experience in Minecraft server development.

</details>

---

## Terms of Service

By purchasing any Oak product, you automatically agree to these terms.

> ⚠️ These terms are subject to change without notice. Breaking them results in a blacklisted license.

1. **No redistribution** of any Oak resource.
2. Support covers **core features only** — not new feature requests.
3. Do not submit negative reviews for bugs without first requesting support; such reviews will be reported.
4. You are responsible for purchasing and setting up your own host. The Installation Addon covers Oak's setup labour only.
5. Using any resource without a valid license results in a Discord ban and lack of support.
6. **All payments are final.** No refunds.
7. Resources cannot be resold or used on servers not owned/administrated by you.
8. Disrespectful behaviour may result in license revocation.
9. Do not disclose private server information (plugin names, server files) on Discord or other platforms.
10. Purchasing gives you a copy of the resource — modifying it does not make you the owner of the original.
11. You become the server owner upon launch; Oak retains ownership of the development and configuration files.
12. Resources cannot be used to create new products for resale.

---

## Credits

Builds used in Oak Network setups were created by:

[Anthonylol12](https://www.planetminecraft.com/project/hub-lobby-medieval/) · [OSK1115](https://x.com/mayshimi) · [DamiMC](https://www.planetminecraft.com/project/lobby-spawn-para-skywars/) · [StarDix](https://www.planetminecraft.com/project/map-minecraft-lobby-server-bed-wars-skywars-egg-wars-and-more-stardix/) · [GeekMakes](https://www.planetminecraft.com/project/mini-games-lobby/) · [AesirKz](https://www.planetminecraft.com/project/minecraft-skyblock-lobby-download/) · [LemonQuice](https://www.planetminecraft.com/project/survival-spawn-1-16-x/) · [ColorfullBlocks](https://www.planetminecraft.com/project/bedwars-map-4195840/) · [Orplux](https://www.planetminecraft.com/project/bedwars-map-treasure/) · [edmand3117](https://www.planetminecraft.com/project/custom-bedwars-map-desert-by-edmand-1-8-9-1-16-5/) · [mbagaming](https://www.planetminecraft.com/project/bedwars-map-cold-spring-new-map-by-mbagaming-extra-large/) · [GabriTheNoob](https://www.planetminecraft.com/project/medieval-bedwars-v1/) · [Morozov Architect](https://www.planetminecraft.com/project/bedwarp-castle/) · [Uply Builds](https://www.planetminecraft.com/project/bedwars-map-1-8-1-19-free-download/) · [blueboyislol](https://www.planetminecraft.com/project/breakdown-bedwars-map-1-8-1-8-9/) · [diegoanibalcalderon](https://www.planetminecraft.com/project/skywars-map-stonehenge/) · [ColorfullBlocks](https://www.planetminecraft.com/project/skywars-map-schematic/) · [Kimmycome](https://www.planetminecraft.com/project/desert-greek-skywars-map/) · [HoneyBlocks](https://www.planetminecraft.com/project/skywars-map-download-4630074/)