# OmniNX Setup

<div style="text-align: center; margin: 2rem 0;">
  <img src="/assets/omninx-gross.png" alt="OmniNX Setup" style="max-width: 200px; margin-bottom: 1rem;">
  <p style="font-size: 1.2em; color: #666;">Einrichtung von OmniNX – von null bis fertige CFW</p>
</div>

---

## Was ist OmniNX?

**OmniNX** ist ein vollständiges Custom-Firmware-Setup für die Nintendo Switch. Es ist in **drei Varianten** verfügbar und legt Wert auf Flexibilität und Modularität. **Light** ist die Basis, **Standard** baut auf Light auf und **OC** baut auf **Standard** auf – jede Variante enthält also alles von der vorherigen plus die zusätzlichen Einträge.

![Hekate Preview](/images/switch/omninx/einfuehrung/hekate-home.png)

### Features von OmniNX

- **Drei Varianten** – Light (minimal), Standard (voll) und OC (alles aus Light/Standard plus Overclocking-Tools)
- **Vollständiges CFW-Setup** – Sofort einsatzbereit mit Atmosphere, Hekate und wichtigen Tools
- **Ultrahand** – Overlay-Menü und Package-System (OmniNX Downloader, Alchemist, Package Manager und weitere)
- **Vorinstallierte Payloads** – u. a. RepairNX (Recovery, vormals APL), [DumpNX](/switch/gut-zu-wissen/apps-tools/dumpnx/index.md) (Spiele und Spielstände sichern), Lockpick RCM Pro, TegraExplorer, [modchip_toolbox](https://github.com/DefenderOfHyrule/modchip-toolbox), [HWTest-RCM](https://github.com/Creased/HWTest-RCM), OmniNX Installer. Die wichtigsten liegen in hekate unter **Launch → Extras**
- **Schnelle hekate-Oberfläche** – Nyx läuft auf dem Hauptprozessor, USB-Speicher mit **USB 3**
- **Sicherheit und Patches** – sys-patch, DNS-MitM (Nintendo-Server standardmäßig blockiert)

### Varianten im Überblick

| Variante | Beschreibung |
|----------|---------------|
| **Light** | Minimal: Kern-Apps, Overlays und Packages für den Alltag. |
| **Standard** | Wie Light, plus weitere Homebrew-Apps, Themes, Mod-Tools und Cheat-Overlay. |
| **OC** | Wie Standard, plus Overclocking: [Horizon OC](https://github.com/Horizon-OC/Horizon-OC), SaltyNX/SaltySD, FPSLocker. |

==- Inhalt: Was ist in welcher Variante?
Klicke zum Aufklappen.

**Legende:** ✓ = enthalten · — = nicht enthalten

#### Homebrew-Apps

| App | Light | Standard | OC |
| --- | ----- | -------- | -- |
| [Sphaira](https://github.com/NaGaa95/sphaira) (HB-Menü) | ✓ | ✓ | ✓ |
| [DBI](https://git.niklascfw.de/OmniNX/DBI_DE) | ✓ | ✓ | ✓ |
| [Daybreak](https://github.com/Atmosphere-NX/Atmosphere) | ✓ | ✓ | ✓ |
| [JKSV](https://github.com/J-D-K/JKSV) | ✓ | ✓ | ✓ |
| [Linkalho](https://github.com/impeeza/linkalho) | ✓ | ✓ | ✓ |
| [DNS_mitm Tester](https://github.com/meganukebmp/Switch_90DNS_tester) | ✓ | ✓ | ✓ |
| [Ultrahand Reload](https://github.com/ppkantorski/nx-ovlloader) | ✓ | ✓ | ✓ |
| [NXGallery](https://github.com/iUltimateLP/NXGallery) | — | ✓ | ✓ |
| [Switch Theme Installer](https://github.com/exelix11/SwitchThemeInjector) | — | ✓ | ✓ |
| [ThemezerNX](https://github.com/ThemezerNX/Themezer-NX) | — | ✓ | ✓ |
| [SimpleModDownloader](https://github.com/PoloNX/SimpleModDownloader) | — | ✓ | ✓ |
| [SimpleModAlchemist](https://github.com/gtiersma/Simple_Mod_Alchemist) | — | ✓ | ✓ |
| [Breeze](https://github.com/tomvita/Breeze-Beta) (Cheat-Manager) | — | ✓ | ✓ |
| [CyberFoil](https://github.com/luketanti/CyberFoil) | — | ✓ | ✓ |
| [Cheats-Updater](https://git.niklascfw.de/OmniNX/cheats-updater) | — | ✓ | ✓ |
| [Furmark-NX](https://github.com/Anxietytimmy/Furmark-NX) | — | — | ✓ |
| [Benchmark-Toolbox](https://github.com/Horizon-OC/Horizon-OC) | — | — | ✓ |
| [swr-ini-tool](https://git.niklascfw.de/OmniNX/swr-ini-tool) | — | — | ✓ |

#### Ultrahand-Packages

*(hidden)* = liegt im normalen Package-Ordner (`switch/.packages/`), ist aber per `hide=true` in `/config/ultrahand/packages.ini` ausgeblendet. Ein- und ausschalten über das UltraHand-**Package Manager**-Package (wie Hide im Ultrahand-Y-Menü).

| Package | Light | Standard | OC |
| ------- | ----- | -------- | -- |
| [OmniNX Downloader](https://git.niklascfw.de/OmniNX/OmniNX-Downloader) | ✓ | ✓ | ✓ |
| RebootNX | ✓ | ✓ | ✓ |
| [Alchemist](https://github.com/ppkantorski/Alchemist) | ✓ | ✓ | ✓ |
| Cool Curves (ppkantorski) | ✓ | ✓ | ✓ |
| Package Manager | ✓ | ✓ | ✓ |
| [Memory Kit](https://github.com/ppkantorski/Memory-Kit) / Memory Config (ppkantorski) / Memory Switcher (OmniNX) *(hidden)* | ✓ | ✓ | ✓ |
| Installer Configurator *(hidden)* | ✓ | ✓ | ✓ |
| HOC Toolkit (ppkantorski, B3711, NaGa) *(hidden)* | — | — | ✓ |

#### Overlays

*(hidden)* = liegt im normalen Overlay-Ordner (`switch/.overlays/`), ist aber per `hide=true` in `/config/ultrahand/overlays.ini` ausgeblendet. Ein- und ausschalten über **Package Manager** (wie Hide im Ultrahand-Y-Menü).

| Overlay | Light | Standard | OC |
| ------- | ----- | -------- | -- |
| [Status Monitor](https://github.com/ppkantorski/Status-Monitor-Overlay) | ✓ | ✓ | ✓ |
| [QuickNTP](https://github.com/ppkantorski/QuickNTP) | ✓ | ✓ | ✓ |
| [Sysmodules](https://github.com/ppkantorski/ovl-sysmodules) (ovlSysmodules) | ✓ | ✓ | ✓ |
| [Ultrahand-Menü](https://github.com/ppkantorski/Ultrahand-Overlay) (ovlmenu) | ✓ | ✓ | ✓ |
| [sys-patch Overlay](https://github.com/impeeza/sys-patch) *(hidden)* | ✓ | ✓ | ✓ |
| [DNS-MitM Manager](https://github.com/sthetix/DNS-MITM_Manager) *(hidden)* | ✓ | ✓ | ✓ |
| [MasterVolume](https://github.com/averne/MasterVolume) *(hidden)* | ✓ | ✓ | ✓ |
| [EdiZon](https://github.com/proferabg/EdiZon-Overlay) (Cheats) | — | ✓ | ✓ |
| [Horizon OC Overlay](https://github.com/Horizon-OC/Horizon-OC) | — | — | ✓ |
| [FPSLocker](https://github.com/masagrator/FPSLocker) | — | — | ✓ |
| [ReverseNX-RT](https://github.com/masagrator/ReverseNX-RT) | — | — | ✓ |

#### OC / System (nur OC-Variante)

| Komponente | Light | Standard | OC |
| -------- | ----- | -------- | -- |
| [Horizon OC](https://github.com/Horizon-OC/Horizon-OC) (KIP, hoc-clk) | — | — | ✓ |
| [SaltyNX](https://github.com/masagrator/SaltyNX) | — | — | ✓ |
| [SaltySD](https://github.com/masagrator/SaltyNX) (Teil von SaltyNX) | — | — | ✓ |
| Gepatchtes `exosphere.bin` ([Horizon OC](https://github.com/Horizon-OC/Horizon-OC), Pro: [Horizon-OC-pro](https://git.niklascfw.de/OmniNX/Horizon-OC-pro)) | — | — | ✓ |
| FPSLocker-Patch-Entpackung (`boot_package.ini`) | — | — | ✓ |

!!!info sys-clk / Sys-Clk Manager
**sys-clk** und **Sys-Clk Manager** sind nicht fest im Pack enthalten. Optional über **OmniNX Downloader** nachinstallierbar.
!!!

===

### Basis in allen Varianten

In jeder Variante enthalten, aber nicht in der Tabelle oben aufgeführt:

- **[Atmosphere](https://github.com/Atmosphere-NX/Atmosphere)**, **[Hekate](https://github.com/CTCaer/hekate)** / Nyx, **[sys-patch](https://github.com/impeeza/sys-patch)**, **[Ultrahand](https://github.com/ppkantorski/Ultrahand-Overlay)** + **[nx-ovlloader](https://github.com/ppkantorski/nx-ovlloader)**
- Pro-Variante (emuMMC auf eMMC): **[hekate-pro](https://git.niklascfw.de/OmniNX/hekate-pro)**, **[Atmosphère-Pro](https://git.niklascfw.de/OmniNX/Atmosphere-Pro)** (OmniNX-Builds der NaGaa95-Forks)
- Payloads: **[RepairNX](https://git.niklascfw.de/OmniNX/RepairNX)**, **[DumpNX](https://git.niklascfw.de/OmniNX/DumpNX)**, **[Lockpick RCM Pro](https://github.com/sthetix/Lockpick_RCM_Pro)**, **[TegraExplorer](https://git.niklascfw.de/OmniNX/TegraExplorer)**, **[modchip_toolbox](https://github.com/DefenderOfHyrule/modchip-toolbox)**, **[HWTest-RCM](https://github.com/Creased/HWTest-RCM)**, **[OmniNX Installer](https://git.niklascfw.de/OmniNX/OmniNX-Installer-Payload)**
- Modchip-Firmware: **[μsk](https://git.niklascfw.de/OmniNX/PicoFly-usk)** (`update.bin`; OmniNX-Version mit Samsung-T7-Kompatibilität, Danke an Woody; wird z. B. über **modchip_toolbox** geflasht)
- DNS-MitM (Hosts), USB 3.0 Force, OmniNX Sphaira-Theme, Boot-Logos, HorizonOS-Logo-Patch, **[Theme-Patches](https://github.com/exelix11/theme-patches)** (Standard/OC), **[MasterVolume](https://github.com/averne/MasterVolume)**-IPS-Patch, `exosphere.ini` (optional)

==- Credits
OmniNX baut auf der Arbeit vieler Entwickler auf. Danke an:

- **Atmosphere Team** – Custom Firmware
- **CTCaer** – Hekate Bootloader
- **NaGaa95** – [Hekate-Pro](https://github.com/NaGaa95/hekate-pro), [Atmosphère-Pro](https://github.com/NaGaa95/Atmosphere-Pro), [Sphaira](https://github.com/NaGaa95/sphaira)
- **ppkantorski** – [Ultrahand Overlay](https://github.com/ppkantorski/Ultrahand-Overlay), [nx-ovlloader](https://github.com/ppkantorski/nx-ovlloader), [Alchemist](https://github.com/ppkantorski/Alchemist), [Memory Kit](https://github.com/ppkantorski/Memory-Kit), Memory Config, Cool Curves, HOC Toolkit, Forks von [Status Monitor](https://github.com/ppkantorski/Status-Monitor-Overlay), [QuickNTP](https://github.com/ppkantorski/QuickNTP) und [ovlSysmodules](https://github.com/ppkantorski/ovl-sysmodules)
- **ITotalJustice** – Sphaira und sys-patch (Originale; Repos nicht mehr online)
- **impeeza** – [sys-patch](https://github.com/impeeza/sys-patch)- und [Linkalho](https://github.com/impeeza/linkalho)-Fork
- **rdmrocha** – Linkalho (Original)
- **Nexrem (meganukebmp)** – [90DNS Tester](https://github.com/meganukebmp/Switch_90DNS_tester) (DNS_mitm Tester)
- **duckbill** & **rashevskyv** – DBI ([DBIPatcher](https://github.com/rashevskyv/DBIPatcher))
- **J-D-K** – [JKSV](https://github.com/J-D-K/JKSV)
- **suchmememanyskill** – [TegraExplorer](https://github.com/suchmememanyskill/TegraExplorer), [ThemezerNX](https://github.com/ThemezerNX/Themezer-NX)
- **exelix11** – [Switch Theme Installer](https://github.com/exelix11/SwitchThemeInjector), [Theme-Patches](https://github.com/exelix11/theme-patches)
- **iUltimateLP** – [NXGallery](https://github.com/iUltimateLP/NXGallery)
- **PoloNX** – [SimpleModDownloader](https://github.com/PoloNX/SimpleModDownloader)
- **nadrino** & **gtiersma** – [SimpleModAlchemist](https://github.com/gtiersma/Simple_Mod_Alchemist)
- **Tomvita** – [Breeze](https://github.com/tomvita/Breeze-Beta)
- **HamletDuFromage** – [Cheats-Updater](https://github.com/HamletDuFromage/switch-cheats-updater) (Original, im Pack als [NiklasCFW-Fork](https://git.niklascfw.de/OmniNX/cheats-updater))
- **Anxietytimmy** – [Furmark-NX](https://github.com/Anxietytimmy/Furmark-NX)
- **sthetix** – [Lockpick RCM Pro](https://github.com/sthetix/Lockpick_RCM_Pro), [DNS-MitM Manager](https://github.com/sthetix/DNS-MITM_Manager)
- **B3711** & **NaGa** – HOC Toolkit (mit ppkantorski)
- **DefenderOfHyrule** – [modchip_toolbox](https://github.com/DefenderOfHyrule/modchip-toolbox)
- **rehius** – Original-[μsk](https://github.com/rehius/usk)
- **Niklas080208** & **Woody-NX** – [μsk-Fork](https://git.niklascfw.de/OmniNX/PicoFly-usk) (Modchip-Firmware im Pack)
- **Creased** – [HWTest-RCM](https://github.com/Creased/HWTest-RCM)
- **WerWolv** – Tesla-Menü, EdiZon & ovlSysmodules (Original)
- **proferabg** – [EdiZon-Overlay](https://github.com/proferabg/EdiZon-Overlay)
- **MasaGratoR (masagrator)** – [SaltyNX](https://github.com/masagrator/SaltyNX) (inkl. SaltySD), [FPSLocker](https://github.com/masagrator/FPSLocker), [Status Monitor](https://github.com/masagrator/Status-Monitor-Overlay) (Original), [ReverseNX-RT](https://github.com/masagrator/ReverseNX-RT)
- **Horizon-OC** – [Horizon OC](https://github.com/Horizon-OC/Horizon-OC) (Overclocking, KIP, OC-Overlay, Benchmark-Toolbox)
- **luketanti** – [CyberFoil](https://github.com/luketanti/CyberFoil)
- **averne** – [MasterVolume](https://github.com/averne/MasterVolume)
- **NiklasCFW** & **Woody-NX** – OmniNX-Pack; [OmniNX Installer](https://git.niklascfw.de/OmniNX/OmniNX-Installer-Payload), [OmniNX Downloader](https://git.niklascfw.de/OmniNX/OmniNX-Downloader), [RepairNX](https://git.niklascfw.de/OmniNX/RepairNX), [DumpNX](https://git.niklascfw.de/OmniNX/DumpNX), [swr-ini-tool](https://git.niklascfw.de/OmniNX/swr-ini-tool), RebootNX, Package Manager, Installer Configurator, Memory Switcher; Vorgänger NiklasCFW Pack
===

---

## Wichtige Hinweise

!!!info Nintendo-Server sind standardmäßig blockiert
OmniNX unterdrückt **Kommunikation zu Nintendo-Servern** automatisch über **DNS-MitM**. Du musst dafür nichts extra einrichten.

Mehr: [Nintendo-Server blockieren](/switch/gut-zu-wissen/system/nintendo-server)
!!!

!!!warning Bevor du startest
- Lies alle Anleitungen vollständig durch.
- Erstelle immer ein NAND-Backup vor Modifikationen.
- Nutze nur **FAT32** für die SD-Karte – niemals exFAT.
!!!

!!!info Links
- **OmniNX Releases:** [git.niklascfw.de/OmniNX/OmniNX/releases](https://git.niklascfw.de/OmniNX/OmniNX/releases)
- **NiklasCFW Discord Server:** [discord.gg/niklascfw](https://discord.gg/niklascfw)
!!!
