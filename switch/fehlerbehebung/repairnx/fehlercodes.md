---
icon: alert
label: "Atmosphère Fehlercodes"
order: 300
description: "RepairNX: installiertes Theme entfernen und Sysmodule per Title ID deinstallieren."
---

# RepairNX: Atmosphère Fehlercodes

Die Einträge unter **-- Atmosphere Fehlercodes --** helfen, wenn Atmosphère beim Start mit einem Fehler und einer **Title ID** abbricht.

[!ref text="RepairNX starten und Steuerung"](index.md#repairnx-starten)

---

## Installiertes Theme entfernen

**Fix 0100000000001000 (Installiertes Theme)** löscht installierte Custom-Themes:

- `sd:/atmosphere/contents/0100000000001000` (Home-Menü)
- `sd:/atmosphere/contents/0100000000001007` (Benutzerauswahl)
- `sd:/atmosphere/contents/0100000000001013` (Benutzerseite)

![Installiertes Theme gelöscht|700x394](/images/switch/fehlerbehebung/repairnx/theme.png)

Nutze das, wenn die CFW mit einem Fehler zu **Title ID `0100000000001000`** abstürzt, meist direkt nach einem Firmware-Update mit installiertem Theme. Danach startet das Home-Menü wieder im Standard-Design; das Theme kannst du später neu installieren.

## Sysmodul deinstallieren

Zeigt Atmosphère beim Start einen Fehler mit einer **Title ID**, gehört diese Title ID meist zu einem Sysmodul. **Sysmodul deinstallieren (Fehlercode = Title ID)** listet alle Sysmodule unter `sd:/atmosphere/contents/` mit Name und Title ID auf.

>>> Sysmodul suchen
Öffne **Sysmodul deinstallieren** und suche den Eintrag mit der Title ID aus der Fehlermeldung.

![Sysmodul-Liste|700x394](/images/switch/fehlerbehebung/repairnx/sysmodul_liste.png)

>>> Sysmodul löschen
Wähle den Eintrag aus. RepairNX löscht den Ordner `sd:/atmosphere/contents/<Title ID>` **sofort, ohne weitere Rückfrage**.

![Sysmodul entfernt|700x394](/images/switch/fehlerbehebung/repairnx/sysmodul_entfernt.png)

>>> Zurück und neu starten
Drücke eine Taste, verlasse die Liste über **<- Zurueck** und starte über **Neustart in hekate** wieder die CFW.
>>>

!!!warning Kein Rückgängig
Ein gelöschtes Sysmodul ist weg. Installiere es bei Bedarf über den **OmniNX Downloader** neu, am besten in einer Version, die zu deiner Firmware passt. Sysmodule aus dem Pack kommen spätestens mit dem nächsten OmniNX-Update zurück.
!!!

!!!info Welche Sysmodule erscheinen?
Gelistet werden alle Ordner in `atmosphere/contents/`, die eine `toolbox.json` haben. Das haben praktisch alle Sysmodule (auch **ldn_mitm**, **sys-con**, **MissionControl**, **sys-clk**). Spiele-Mods und Cheats ohne `toolbox.json` tauchen nicht auf.
!!!
