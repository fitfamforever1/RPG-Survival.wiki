# Admin Commands

← [Back to Home](Home)

> Replace `{username}` with the target player's username and `{amount}` with a number.

---

## General Commands

These commands work from the server console or in-game as an operator.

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

### Available Ranks

| Category | Ranks |
|---|---|
| Admin | `helper` · `moderator` · `admin` · `coowner` · `owner` |
| Player | `default` · `vip` · `vip+` · `mvp` · `mvp+` · `mvp++` |

---

## Admin Commands

| Action | Command |
|---|---|
| Clear playerdata | `/wipe {username}` |
| Start Farming Festival | `/startfarmingevent` |
| End Farming Festival | `/endfarmingevent` |
| Start Fishing Tournament | `/startfishingevent` |
| End Fishing Tournament | `/endfishingevent` |
| Give Pets | `/petgive {username} {pet1-pet23}` |
| Remove Pets | `/petremove {username} {pet1-pet23}` |
| Item Menu | `/serveritem show` |
| Set Item Rarity Global | `/rarityset {item name} {common, uncommon, rare, epic, legendary}` |
| Remove Item Rarity Global | `/rarityremove {item name}` |
| Set Item Rarity Specfic | `/raritysetnbt {common, uncommon, rare, epic, legendary}` |
| Item Rarity List | `/raritylist` |
| Slayer Boss Spawn | `/mm mobs spawn {zombie1-4, skeleton1-4, enderman1-4, blaze1-4}` |
| Set Item Mana | `/manaitem {held, wear} {mana ammount}` |
| Set Item Mana | `/manaitemremove` |

**Crate types:** `vote` · `daily` · `weekly` · `monthly` · `event`

---

> Need help? Join our [Discord](https://discord.gg/wFZuxpgpqv).