[![Unbound Network Crossplay · Multiplayer and Zombies](media/unc.svg)](https://unc-bo2.fun/)

<h1 align="center">UNC Dedicated Server</h1>
<p align="center">
  <strong>Host Black Ops II Multiplayer and Zombies on Unbound Network Crossplay</strong>
</p>
<p align="center">
  <a href="https://github.com/Unbound-Project/UNC-Dedicated-Server/releases/download/v1.1.0/UNC-Dedicated-Windows-1.1.0.zip"><strong>Download for Windows · 1.1.0 · 21.1 MiB</strong></a><br>
  <a href="HOSTING.txt">Full hosting guide</a> &nbsp; / &nbsp;
  <a href="https://github.com/Unbound-Project/UNC-Dedicated-Server/releases">Releases</a> &nbsp; / &nbsp;
  <a href="https://discord.gg/qvZuWUaZwp">Get help on Discord</a>
</p>

Want to keep a Zombies server open for your friends while you run a public Multiplayer rotation? You can host both from one PC installation. Give each server its own profile and UDP port, then leave the manager running or use the included headless shortcuts.

**You'll need** Windows 10 or 11 (64-bit), a writable folder on a local NTFS drive and a licensed Black Ops II PC installation. Bring the maps and DLC you want to host. The download includes the server and manager. Game content and project source are excluded.

![UNC Server Manager showing the game folder, player limit, UDP port and listing controls](media/server.png)

## Get your first map running

1. **Extract the ZIP** to a short path outside the game, such as `C:\UNC-Server-Manager`. Open **UNC-Server-Manager.exe**.
2. **Choose your game folder.** On **Server**, click **Browse** and select the folder containing `zone` and `sound`. Give your server a name and choose Multiplayer or Zombies.
3. **Pick the first map.** Open **Map rotation**, select the map and mode, then click **Add selected modes**. Raid with Team Deathmatch is a good place to start for Multiplayer.
4. **Click Start server** and wait for **Map ready**. Ask a friend to look for the name you picked in the UNC server browser.

> [!IMPORTANT]
> **New servers are listed by default.** To check your setup quietly, clear **List in the UNC server browser** before starting. Players who know the address can still connect directly. The default port is **UDP 4976**.

## Choose how people play

| | Server browser | Find Match |
| --- | --- | --- |
| Who picks the maps? | You build a rotation. Mapvote lets players choose the next entry. | Pick a current UNC playlist for MP or choose the Zombies map, mode and starting location. |
| Can I use bots? | Yes, in Multiplayer. | No. |
| Can I run custom scripts or a full mod? | Yes, with matching content where required. | No. Find Match uses standard playlist rules. |

For matchmaking, turn on **Host matchmaking through Find Match** and open **Matchmaking**. For MP, use **Refresh playlists** to see what's available. If you choose Project Kennel, make sure the host and players already have the content installed.

### Bot Warfare and Mapvote come with the server

Both are built into the EXE and switched off on a fresh profile. Stop the server before changing either setting.

* **Bot Warfare** fills open seats in Multiplayer. Set **Target population** to 6 and choose **Players + bots**. When two people join, the script aims for four bots. Turn on **Bots yield slots to players** to make room as more people arrive.
* **Mapvote** lets players vote at the end of a Multiplayer or Zombies match. The first entry in your rotation starts the server. Add a few more installed maps to give people a choice.

Turn both off before loading a full mod. For your own GSC packs, see [Custom scripts and full mods](HOSTING.txt).

## Keep the group together

Some clients need to rejoin when the map changes. If that happens, open the server browser and select the same server. It stays online even when the last player leaves.

For regular Multiplayer, turn off **Mapvote** and check **Repeat the current map until the server is empty** on the **Server** tab. Your group can play another round without reloading the map. The rotation picks up at the next round change with no players connected. Bots can stay.

## See who's playing

![Example of the Players tab with simulated players, network counts, platforms and ping](media/players.png)

*This preview uses sample players and counts.*

The first two counters show activity across UNC. **Active players** and **Avg. ping** belong to your server. Only people appear in the roster. Bots still occupy seats, so three bots on an otherwise empty 12-slot server leave nine places open.

The server checks for incoming packets up to 200 times a second. The game tick rate stays the same. Players can join with their current UNC clients.

## Run it your way

<details>
<summary><strong>Host a second server on the same PC</strong></summary>

Choose **+ New server**, give the profile a name such as `zombies-town` and check its port. For example, run Multiplayer on 4976 and Zombies on 4977. Each profile keeps its own settings, logs and working folder. Both use the same game installation.

</details>

<details>
<summary><strong>Start and stop a server without the manager window</strong></summary>

Save your setup and close that profile's window. Double-click **START_HEADLESS.bat** for the default profile and **STOP_HEADLESS.bat** to shut it down.

For a named profile, run these commands from the extracted folder.

```bat
START_HEADLESS.bat zombies-town
STOP_HEADLESS.bat zombies-town
```

For Task Scheduler, select `UNC-Server-Manager.exe`, set the arguments to `--headless --profile zombies-town` and set **Start in** to the manager folder. Keep the PC awake while hosting.

</details>

<details>
<summary><strong>My server says Map ready, but a friend can't join</strong></summary>

Check the listing setting, game mode and required content. **Map ready** confirms a local response. If someone outside your network can't connect, check the Windows Firewall rule for the server's UDP port. If your router requires port forwarding, forward that same UDP port to the host PC. Each additional server needs its own port.

Check **Live log** for the first error. If you ask for help, include the server version, map, mode and what happened. Remove addresses and player details before sharing logs.

</details>

<details>
<summary><strong>Update an existing installation</strong></summary>

Stop every profile. Back up `server.json`, `writable`, each named profile's settings and any custom script packs. Extract the new ZIP into a fresh folder, restore your settings and check the game path before starting.

Leave the generated `instance` folders behind. They contain links into the actual game installation.

</details>

---

<p align="center">
  Developed and maintained by <strong><a href="https://github.com/tonytrawl">tonytrawl (ToeKnee)</a></strong><br>
  With contributions from the Requiem team<br>
  <a href="https://github.com/HDErick">HDErick</a> · <a href="https://github.com/SoldadoGhost">SoldadoGhost</a> · <a href="https://github.com/mestretm">MestreTM</a> · <a href="https://github.com/Nikicx21">JF</a>
</p>
<p align="center">
  <a href="https://unc-bo2.fun/">UNC website</a> &nbsp; / &nbsp;
  <a href="https://github.com/tonytrawl/bo2-unbound">Unbound HQ</a> &nbsp; / &nbsp;
  <a href="https://discord.gg/qvZuWUaZwp">Discord</a> &nbsp; / &nbsp;
  <a href="https://buymeacoffee.com/tonytrawl">Buy me a coffee</a>
</p>
