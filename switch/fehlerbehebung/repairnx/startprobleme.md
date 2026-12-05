---
icon: zap
label: "Startprobleme"
order: 400
description: "RepairNX: Sysmodule nicht mehr automatisch starten und Archive Bit beheben."
---

# RepairNX: Startprobleme beheben

Die Einträge unter **-- Behebe Start Probleme --** helfen, wenn die CFW nach einer Änderung auf der SD-Karte nicht mehr startet.

[!ref text="RepairNX starten und Steuerung"](index.md#repairnx-starten)

---

## Sysmodule nicht mehr automatisch starten

**Automatisches starten der sysmodule deaktivieren** löscht in jedem Ordner unter `sd:/atmosphere/contents/` die Datei `flags/boot2.flag`. Die Sysmodule bleiben installiert, starten aber nicht mehr automatisch mit der CFW.

![Boot-Flags gelöscht|700x394](/images/switch/fehlerbehebung/repairnx/bootflags.png)

Das ist der schnellste Test, wenn die CFW nach der Installation eines Sysmoduls nicht mehr startet und du nicht weißt, welches schuld ist.

!!!warning Danach wieder einschalten
Auch Sysmodule aus dem Pack (z. B. **sys-patch**, **nx-ovlloader** für Ultrahand, auf OC **hoc-clk** und **SaltyNX**) starten danach nicht mehr von selbst. Schalte sie nach dem nächsten erfolgreichen Start einzeln wieder ein, z. B. im Overlay **Sysmodules** in Ultrahand. Startet die CFW nach einem bestimmten Modul wieder nicht, hast du den Übeltäter gefunden.
!!!

## Archive Bit beheben

Ein gesetztes **Archive Bit** an Ordnern führt dazu, dass die Switch Dateien nicht richtig liest. Das passiert vor allem, wenn die SD-Karte unter **macOS** beschrieben wurde. Es gibt zwei Einträge:

+++ Alle Ordner außer Nintendo
**Behebe Archive Bit (alle Ordner ausser Nintendo)** entfernt das Archive Bit überall auf der SD-Karte, nur der Ordner `Nintendo` bleibt unberührt. Das ist der richtige Eintrag für CFW-Dateien, Homebrew und Mods.

![Archive Bit auf der SD-Karte behoben|700x394](/images/switch/fehlerbehebung/repairnx/archivebit_sd.png)
+++ Nintendo-Ordner
**Behebe Archive Bit (Nintendo Ordner)** repariert nur den Ordner `Nintendo` (auf der SD installierte Spiele, Updates und DLCs sowie das Album). Ordner mit der Endung `.nca` bekommen dabei das Archive Bit, so wie Horizon es erwartet.

![Archive Bit im Nintendo-Ordner behoben|700x394](/images/switch/fehlerbehebung/repairnx/archivebit_nintendo.png)
+++

Bei vielen Dateien kann der Durchlauf einige Minuten dauern. Am Ende zeigt RepairNX, wie viele Einträge repariert wurden.

[!ref text="Alternative: Fix Archive Bits in hekate"](../system-boot/hekate_fix_archive_bits)
