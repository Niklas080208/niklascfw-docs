---
icon: download
label: "DumpNX"
order: 1000
description: "DumpNX: Payload im OmniNX-Pack. Installierte Spiele als NSP, RomFS oder ExeFS dumpen, Spielstände sichern, zurückspielen und zwischen sysMMC und emuMMC übertragen."
---

# DumpNX

**DumpNX** ist ein Payload für hekate. Er dumpt deine installierten **Spiele, Updates und DLC** (als NSP oder als einzelne Dateien) und **sichert, überträgt und spielt Spielstände zurück**. Alles läuft direkt an der Konsole, ohne PC und ohne dass die CFW gestartet sein muss.

!!!info Version
Diese Anleitung beschreibt **DumpNX 0.2.0**. Die Version steht oben links im Hauptmenü. Die Screenshots zeigen **Beispieldaten**, auf deiner Konsole stehen dort deine eigenen Spiele und Benutzer.
!!!

---

## Funktionen im Überblick

| Bereich | Funktion | Wofür |
|---|---|---|
| Spiele | [Spiele, Updates und DLC dumpen](spiele.md) | Installierte Titel als NSP auf die SD-Karte speichern |
| | [RomFS und ExeFS](spiele.md#romfs-und-exefs) | Spiel- und Programmdateien einzeln speichern, z. B. für Mods |
| | [Mehrere Spiele](spiele.md#mehrere-spiele-auf-einmal) | Mehrere Spiele auswählen und nacheinander dumpen |
| Spielstände | [Sichern](spielstaende.md#spielstände-sichern) | Spielstände aus sysMMC oder emuMMC auf die SD-Karte sichern |
| | [Übertragen](spielstaende.md#spielstände-übertragen) | Spielstände direkt zwischen sysMMC und emuMMC kopieren |
| | [Zurückspielen](spielstaende.md#sicherung-zurückspielen) | Eine frühere Sicherung wiederherstellen |
| Hilfe | [Probleme lösen](probleme.md) | Meldungen von DumpNX und was du tun kannst |

---

## Voraussetzungen

| Was | Wofür | Woher |
|---|---|---|
| **hekate** | Startet DumpNX. Per RCM-Injector geht es nicht, dafür ist die Datei zu groß. | In OmniNX enthalten |
| `sd:/bootloader/sys/res.pak` | Schriften der Oberfläche | Gehört zu hekate, in OmniNX enthalten |
| `sd:/switch/prod.keys` **dieser** Konsole | Entschlüsseln von NAND und SD-Karte | [prod.keys dumpen](/switch/system-backup/prodkeys.md) |
| Die **passende SD-Karte** | Spiele auf der SD-Karte sind nur lesbar, wenn die Karte zum gewählten System gehört | – |
| **Freier Platz** auf der SD-Karte | Ein Dump braucht etwa so viel Platz wie das installierte Spiel | – |

!!!info Keys: Spiele und Spielstände
Für **Spiele** brauchst du die vollständige `prod.keys`. Für **Spielstände** liest DumpNX fehlende Keys selbst aus der Konsole aus und speichert sie in der `prod.keys`. Nach einem Firmware-Update solltest du die Keys mit Lockpick RCM neu dumpen.
!!!

Für das **emuMMC** muss außerdem eines eingerichtet sein (`sd:/emuMMC/emummc.ini`). Partition und dateibasiert werden unterstützt, mit hekate-pro auch ein emuMMC auf dem internen Speicher.

---

## DumpNX bekommen

+++ Mit OmniNX
DumpNX ist ab **OmniNX 2.3.2** in **allen Varianten** (Light, Standard und OC) enthalten. Du musst nichts herunterladen.

!!!info DumpNX 0.2.0
OmniNX 2.3.2 enthält noch **DumpNX 0.1.1**, also ohne RomFS, ExeFS und Mehrfachauswahl. Die neue Version bekommst du auf der Konsole im **OmniNX Downloader** unter **Systeme & Payloads → Payloads**. Am PC lädst du `DumpNX.bin` aus dem [neuesten Release](https://git.niklascfw.de/OmniNX/DumpNX/releases) und ersetzt damit die Datei in `sd:/bootloader/payloads/`.
!!!
+++ Ohne OmniNX
1. Lade `DumpNX.bin` aus dem neuesten Release: [DumpNX auf git.niklascfw.de](https://git.niklascfw.de/OmniNX/DumpNX/releases)
2. Kopiere die Datei nach `sd:/bootloader/payloads/`.

Du brauchst dafür nur ein aktuelles **hekate** mit seinem kompletten `bootloader`-Ordner auf der SD-Karte.
+++

---

## DumpNX starten

>>> In hekate booten
Starte die Switch in **hekate**.

>>> DumpNX auswählen
Tippe unter **Launch** auf **Extras** und dann auf **DumpNX**.

![hekate Launch mit Extras|700x394](/images/switch/allgemein/hekate_launch_extras.png)

![Extras mit DumpNX|700x394](/images/switch/allgemein/hekate_extras_dumpnx.png)

Ohne OmniNX findest du den Payload unter **Payloads** → `DumpNX.bin`.

>>> Hauptmenü
Unter den beiden Kacheln steht, ob deine Keys ausreichen. Bei **prod.keys geladen** und **alle Funktionen verfügbar** ist alles bereit.

![DumpNX Hauptmenü|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/hauptmenue.png)
>>>

| Anzeige | Bedeutung |
|---|---|
| **prod.keys geladen** – alle Funktionen verfügbar | Spiele und Spielstände funktionieren |
| **Keys ausgelesen** | Reicht für Spielstände. Für Spiele zuerst [Lockpick RCM](/switch/system-backup/prodkeys.md) starten. |
| **Keys fehlen** | Zuerst [Lockpick RCM](/switch/system-backup/prodkeys.md) starten |

Unten findest du **Info** (Kurzhilfe), **Neustart in hekate** und **Ausschalten**. Auf **Erista**-Konsolen (V1) gibt es zusätzlich **RCM**.

![DumpNX Info|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/info.png)

### Steuerung

| Aktion | Touch | Joy-Con | Tasten an der Konsole |
|---|---|---|---|
| Auswählen | Tippen | **A** | **Power** |
| Wechseln / blättern | Wischen | Steuerkreuz / Stick | **Vol +** / **Vol −** |
| Zurück / abbrechen | **Schließen** bzw. **Abbrechen** | **B** oder **Minus** | **Vol +** und **Vol −** zusammen |
| Screenshot | Mit drei Fingern tippen | **Capture** | – |

Screenshots liegen in `sd:/DumpNX/screenshots`.

!!!tip Sprache
DumpNX ist **deutsch**, wenn deine Konsole auf Deutsch eingestellt ist, sonst englisch. Ohne passende Keys ist die Oberfläche ebenfalls englisch.
!!!

---

## Ordner auf der SD-Karte

| Ordner | Inhalt |
|---|---|
| `sd:/DumpNX/games/` | Gedumpte Spiele, Updates und DLC als NSP |
| `sd:/DumpNX/romfs/` | Spieldateien (RomFS), ein Ordner pro Titel |
| `sd:/DumpNX/exefs/` | Programmdateien (ExeFS), ein Ordner pro Titel |
| `sd:/DumpNX/backup/` | Sicherungen zum **Zurückspielen** mit DumpNX |
| `sd:/DumpNX/saves/` | Entpackte Spielstände, z. B. für JKSV oder Emulatoren |
| `sd:/DumpNX/cache/` | Zwischengespeicherte Namen und Icons, kann gelöscht werden |
| `sd:/DumpNX/screenshots/` | Screenshots |
