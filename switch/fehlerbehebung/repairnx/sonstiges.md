---
icon: info
label: "Sonstiges & Beenden"
order: 100
description: "RepairNX: Checkliste bei Startproblemen, Infos zur Version und Beenden."
---

# RepairNX: Sonstiges & Beenden

Die Einträge unter **-- Sonstiges --** und **-- Beenden --**.

[!ref text="RepairNX starten und Steuerung"](index.md#repairnx-starten)

---

## Meine Switch startet nicht mehr

Eine kurze Checkliste für Ursachen, die RepairNX nicht selbst beheben kann: steckende Spielkarte, ein unvollständiges Update und gefälschte SD-Karten.

![Meine Switch startet nicht mehr|700x394](/images/switch/fehlerbehebung/repairnx/startet_nicht.png)

## Über

Zeigt Version und Herkunft: RepairNX basiert auf **TegraExplorer** (suchmememanyskill), **Lockpick_RCM** und **hekate** (shchmue, CTCaer) und ist ein Fork von Team Neptunes Common Problem Resolver.

![Über RepairNX|700x394](/images/switch/fehlerbehebung/repairnx/ueber.png)

## Beenden

| Eintrag | Erista | Mariko |
|---|---|---|
| **Ausschalten** | ✅ | ✅ |
| **Neustart in RCM-Modus** | ✅ | – |
| **Neustart in hekate** | ✅ lädt hekate direkt von der SD-Karte | ✅ Neustart, der Modchip startet hekate |

Nach einer Reparatur kommst du mit **Neustart in hekate** am schnellsten zurück und startest dort wieder **CFW-EmuMMC**.

!!!tip Home-Taste (Erista)
Auf Erista startet die **Home**-Taste am rechten Joy-Con jederzeit `atmosphere/reboot_payload.bin` (im Pack: fusee, startet direkt die CFW). Fehlt die Datei, startet die Konsole in RCM.
!!!
