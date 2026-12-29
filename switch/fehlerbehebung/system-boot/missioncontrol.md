---
icon: alert
label: "Fehlercode 010000000000bd00"
order: 130
description: "Fehler 010000000000bd00 (MissionControl) mit RepairNX oder manuell beheben."
---

# Fehlercode 010000000000bd00 beheben

Dieser Fehler gehört zu **MissionControl** (Bluetooth-Controller anderer Konsolen). Meist passt die installierte Version nicht mehr zur Firmware oder zu Atmosphère, z. B. nach einem Update.

Die Lösung: das Sysmodul aus `atmosphere/contents/010000000000bd00` entfernen, damit die Switch wieder in die **CFW** bootet. Am schnellsten geht das mit **RepairNX** direkt an der Konsole.

---

+++ Methode 1: RepairNX
>>> RepairNX starten
Starte die Switch in **hekate**, tippe unter **Launch** auf **Extras** und dann auf **RepairNX**.

![hekate Launch mit Extras|700x394](/images/switch/allgemein/hekate_launch_extras.png)

![Extras mit RepairNX|700x394](/images/switch/allgemein/hekate_extras_repairnx.png)

>>> Sysmodul deinstallieren öffnen
Wähle **Sysmodul deinstallieren (Fehlercode = Title ID)**.

>>> Sysmodul löschen
Wähle **MissionControl (010000000000BD00)** aus der Liste. RepairNX löscht den Ordner sofort.

![Sysmodul-Liste in RepairNX|700x394](/images/switch/fehlerbehebung/repairnx/sysmodul_liste.png)

>>> Zurück in die CFW
Verlasse die Liste über **<- Zurueck**, wähle **Neustart in hekate** und starte wieder **CFW-EmuMMC**.
>>>

!!!tip Switch Lite / ohne Joy-Cons
In RepairNX navigierst du mit **Vol +** / **Vol −** und bestätigst mit **Power**.
!!!

[!ref text="RepairNX: Sysmodul deinstallieren"](../repairnx/fehlercodes.md#sysmodul-deinstallieren)

+++ Methode 2: Ordner manuell löschen
>>> In hekate booten
Starte die Switch in **hekate**.

>>> USB-Tools öffnen
Gehe zu **Tools** → **USB Tools** → **SD Card** und verbinde die Switch mit dem PC.

>>> Fehlerordner löschen
Navigiere zu `atmosphere/contents` und lösche den Ordner `010000000000bd00`.

>>> Switch neu starten
Trenne die USB-Verbindung und starte die Switch neu.
>>>
+++

!!!info MissionControl wieder installieren
Brauchst du MissionControl, installiere es danach über den **OmniNX Downloader** neu, in einer Version, die zu deiner Firmware passt.
!!!
