---
icon: tools
label: "RepairNX"
order: 500
description: "RepairNX: Rettungs-Payload im OmniNX-Pack. Startprobleme, Atmosphère-Fehlercodes und Sysmodule direkt an der Konsole beheben."
---

# RepairNX

**RepairNX** ist der Rettungs-Payload im OmniNX-Pack (vormals **AllgemeinerProblemLoeser / APL**). Er läuft direkt aus **hekate**, also auch dann, wenn die CFW nicht mehr startet. Die häufigsten Ursachen für Startprobleme lassen sich damit an der Konsole beheben, ohne PC.

!!!info Version
Diese Anleitung beschreibt **RepairNX 0.4.0** (ab OmniNX 2.2.1). Die Version steht oben links im Menü.
!!!

---

## Funktionen im Überblick

| Bereich | Funktion | Wofür |
|---|---|---|
| Behebe Start Probleme | [Automatisches Starten der Sysmodule deaktivieren](startprobleme.md#sysmodule-nicht-mehr-automatisch-starten) | CFW startet nicht mehr, Ursache unbekannt |
| | [Behebe Archive Bit](startprobleme.md#archive-bit-beheben) (SD-Karte / Nintendo-Ordner) | Nach Kopieren mit macOS oder bei kaputten Attributen |
| Atmosphère Fehlercodes | [Fix 0100000000001000](fehlercodes.md#installiertes-theme-entfernen) | Absturz durch ein installiertes Theme |
| | [Sysmodul deinstallieren](fehlercodes.md#sysmodul-deinstallieren) | Fehlercode zeigt die **Title ID** eines Sysmoduls |
| Bequemlichkeit | [Mariko Sleep Fix (Warmboot)](bequemlichkeit.md#mariko-sleep-fix-warmboot) | Standby-Probleme auf Mariko-Konsolen (nur Mariko) |
| | [Entferne spezielle macOS Dateien](bequemlichkeit.md#macos-dateien-entfernen) | `._`-Dateien, `.DS_Store` & Co. von macOS |
| Sonstiges | [Meine Switch startet nicht mehr](sonstiges.md#meine-switch-startet-nicht-mehr) | Checkliste für weitere Ursachen |
| Beenden | [Ausschalten / Neustart](sonstiges.md#beenden) | Zurück in hekate, RCM oder ausschalten |

---

## RepairNX starten

>>> In hekate booten
Starte die Switch in **hekate**.

>>> RepairNX auswählen
Tippe unter **Launch** auf **Extras** und dann auf **RepairNX**.

![hekate Launch mit Extras|700x394](/images/switch/allgemein/hekate_launch_extras.png)

![Extras mit RepairNX|700x394](/images/switch/allgemein/hekate_extras_repairnx.png)

Alternativ findest du den Payload unter **Payloads** → `RepairNX.bin`.

>>> Hauptmenü
RepairNX startet direkt ins Hauptmenü.

+++ Erista (V1)
![RepairNX Hauptmenü (Erista)|700x394](/images/switch/fehlerbehebung/repairnx/hauptmenue_erista.png)
+++ Mariko (V2, Lite, OLED)
Auf Mariko-Konsolen gibt es zusätzlich den **Mariko Sleep Fix**. **Neustart in RCM-Modus** fehlt, weil Mariko kein RCM hat.

![RepairNX Hauptmenü (Mariko)|700x394](/images/switch/fehlerbehebung/repairnx/hauptmenue_mariko.png)
+++
>>>

!!!tip Erista ohne hekate
Startet nicht einmal hekate, kannst du RepairNX auf **Erista**-Konsolen auch per **RCM** und Payload-Injector (z. B. TegraRcmGUI) starten. Den Payload gibt es im [RepairNX-Repo](https://git.niklascfw.de/OmniNX/RepairNX/releases).
!!!

### Steuerung

| Taste | Joy-Con | Aktion |
|---|---|---|
| **Vol +** / **Vol −** | Stick / Steuerkreuz | Auswahl bewegen |
| **Power** | **A** | Auswählen / bestätigen |
| – | **B** | Zurück (in Untermenüs) |
| – | **Capture** | Screenshot nach `sd:/RepairNX/screenshots` |

!!!tip Switch Lite / ohne Joy-Cons
Alles ist auch nur mit **Vol +**, **Vol −** und **Power** bedienbar. In Listen kommst du über den Eintrag **<- Zurueck** wieder heraus.
!!!

---

## Kurz zusammengefasst

RepairNX ist die erste Anlaufstelle, wenn die CFW nicht mehr startet: Sysmodule abschalten oder gezielt löschen, Themes entfernen, Archive Bits und macOS-Reste aufräumen und auf Mariko den Standby reparieren, alles direkt an der Konsole aus hekate heraus.
