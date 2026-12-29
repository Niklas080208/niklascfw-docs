---
icon: paintbrush
label: "Custom Theme Fehler beheben"
order: 180
description: "Fehler 0100000000001000 durch ein installiertes Custom Theme mit RepairNX oder manuell beheben."
---

# Fehlercode 0100000000001000 beheben

Dieser Fehler tritt meist auf, wenn ein installiertes **Custom Theme** nicht mehr zur Firmware passt, typischerweise direkt nach einem Firmware-Update. Das Home-Menü (`0100000000001000`) stürzt dann beim Start ab.

Die Lösung: das installierte Theme entfernen. Am schnellsten geht das mit **RepairNX** direkt an der Konsole.

---

+++ Methode 1: RepairNX
>>> RepairNX starten
Starte die Switch in **hekate**, tippe unter **Launch** auf **Extras** und dann auf **RepairNX**.

![hekate Launch mit Extras|700x394](/images/switch/allgemein/hekate_launch_extras.png)

![Extras mit RepairNX|700x394](/images/switch/allgemein/hekate_extras_repairnx.png)

>>> Theme entfernen
Wähle **Fix 0100000000001000 (Installiertes Theme)**. RepairNX löscht die Theme-Ordner für Home-Menü, Benutzerauswahl und Benutzerseite.

![Installiertes Theme gelöscht|700x394](/images/switch/fehlerbehebung/repairnx/theme.png)

>>> Zurück in die CFW
Drücke eine Taste, wähle **Neustart in hekate** und starte wieder **CFW-EmuMMC**.
>>>

!!!tip Switch Lite / ohne Joy-Cons
In RepairNX navigierst du mit **Vol +** / **Vol −** und bestätigst mit **Power**.
!!!

[!ref text="RepairNX: Installiertes Theme entfernen"](../repairnx/fehlercodes.md#installiertes-theme-entfernen)

+++ Methode 2: Ordner manuell löschen
>>> In hekate booten
Starte die Switch in **hekate**.

>>> USB-Tools öffnen
Gehe zu **Tools** → **USB Tools** → **SD Card** und verbinde die Switch mit dem PC.

>>> Theme-Ordner löschen
Navigiere zu `atmosphere/contents` und lösche den Ordner `0100000000001000`. Falls vorhanden, lösche auch `0100000000001007` und `0100000000001013`.

>>> Switch neu starten
Trenne die USB-Verbindung und starte die Switch neu.
>>>
+++

!!!info Theme wieder installieren
Danach startet das Home-Menü im Standard-Design. Installiere das Theme bei Bedarf neu, am besten in einer Version, die zur aktuellen Firmware passt (z. B. mit **NXThemes Installer** und den aktuellen Theme-Patches aus dem Pack).
!!!
