---
icon: gear
label: "Bequemlichkeit"
order: 200
description: "RepairNX: Mariko Sleep Fix (Warmboot) und macOS-Dateien entfernen."
---

# RepairNX: Bequemlichkeit

Die Einträge unter **-- Bequemlichkeit --** beheben kleinere Probleme: Standby auf Mariko und Reste von macOS.

[!ref text="RepairNX starten und Steuerung"](index.md#repairnx-starten)

---

## Mariko Sleep Fix (Warmboot)

!!!info Nur auf Mariko
Der Eintrag erscheint nur auf **Mariko**-Konsolen (Switch V2, Lite, OLED).
!!!

Mariko-Konsolen brauchen zum Aufwachen aus dem **Standby** eine passende **Warmboot**-Datei. Passt sie nach einem Firmware-Update nicht mehr zur Anzahl gebrannter Fuses, stürzt die Konsole beim Aufwachen ab oder bleibt schwarz.

**Mariko Sleep Fix (Warmboot)**:

1. erzeugt eine neue Warmboot-Datei für deine Konsole und speichert sie als `sd:/warmboot_mariko/wb_xx.bin` (`xx` = Fuse-Anzahl),
2. trägt sie in `bootloader/hekate_ipl.ini` im Eintrag **[CFW-EmuMMC]** als `warmboot=` ein.

![Mariko Sleep Fix|700x394](/images/switch/fehlerbehebung/repairnx/mariko_sleepfix.png)

Kann RepairNX keine Warmboot-Datei erzeugen (wie im Bild), nimmt es die neueste passende `wb_xx.bin` aus `sd:/warmboot_mariko`. Das Pack liefert dort bereits Dateien für die aktuellen Firmwares mit. Fehlt der Eintrag **[CFW-EmuMMC]**, fragt RepairNX, in welchen Eintrag der `hekate_ipl.ini` geschrieben werden soll.

## macOS-Dateien entfernen

**Entferne spezielle MacOS Dateien** löscht Dateien und Ordner, die macOS auf jeder SD-Karte anlegt und die auf der Switch Probleme machen können: `._*`-Dateien, `.DS_Store`, `.Trashes`, `.Spotlight-V100`, `.fseventsd`, `.TemporaryItems`, `.apDisk` und `.VolumeIcon.icns`.

![macOS-Dateien entfernt|700x394](/images/switch/fehlerbehebung/repairnx/macos.png)

!!!tip Mac-Nutzer
Nach dem Kopieren mit macOS am besten beides ausführen: **macOS-Dateien entfernen** und danach [Archive Bit beheben](startprobleme.md#archive-bit-beheben).
!!!
