---
icon: alert
label: "Fehlercode 4200000000000010"
order: 200
description: "Fehler 4200000000000010 (ldn_mitm) mit RepairNX oder manuell beheben."
---

# Fehlercode 4200000000000010 beheben

Dieser Fehler tritt meist auf, wenn die installierte Version von **ldn_mitm** nicht zur Firmware oder zu Atmosphère passt, z. B. nach einem Update.

Die Lösung: das Sysmodul aus `atmosphere/contents/4200000000000010` entfernen, damit die Switch wieder in die **CFW** bootet. Am schnellsten geht das mit **RepairNX** direkt an der Konsole.

---

+++ Methode 1: RepairNX
>>> RepairNX starten
Starte die Switch in **hekate**, tippe unter **Launch** auf **Extras** und dann auf **RepairNX**.

![hekate Launch mit Extras|700x394](/images/switch/allgemein/hekate_launch_extras.png)

![Extras mit RepairNX|700x394](/images/switch/allgemein/hekate_extras_repairnx.png)

>>> Sysmodul deinstallieren öffnen
Wähle **Sysmodul deinstallieren (Fehlercode = Title ID)**.

>>> Sysmodul löschen
Wähle **ldn_mitm (4200000000000010)** aus der Liste. RepairNX löscht den Ordner sofort.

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
Navigiere zu `atmosphere/contents` und lösche den Ordner `4200000000000010`.

>>> Switch neu starten
Trenne die USB-Verbindung und starte die Switch neu.
>>>
+++

!!!info ldn_mitm wieder installieren
Brauchst du ldn_mitm, installiere es danach über den **OmniNX Downloader** neu, in einer Version, die zu deiner Firmware passt.
!!!
