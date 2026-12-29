---
icon: history
label: "Spielstände"
order: 200
description: "Spielstände mit DumpNX sichern, zurückspielen und zwischen sysMMC und emuMMC übertragen."
---

# Spielstände

Unter **Spielstände** kannst du sichern, zwischen sysMMC und emuMMC übertragen und Sicherungen zurückspielen.

![Bereich Spielstände|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/spielstaende.png)

| Kachel | Was passiert | Verändert das System? |
|---|---|---|
| **sysMMC sichern** / **emuMMC sichern** | Spielstände werden auf die SD-Karte kopiert | Nein |
| **Übertragen** | Spielstände werden direkt ins andere System geschrieben | **Ja**, im Ziel |
| **Zurückspielen** | Eine Sicherung wird wiederhergestellt | **Ja**, im Ursprungssystem |

!!!info Voraussetzungen
- `prod.keys` dieser Konsole. Fehlende Keys für Spielstände liest DumpNX selbst aus.
- Für **Übertragen** und **Zurückspielen**: Das Spiel wurde im Zielsystem schon **einmal mit dem Benutzer gestartet**. DumpNX überschreibt nur vorhandene Spielstände, es legt keine neuen an.
!!!

---

## Spielstände sichern

>>> System wählen
Tippe auf **sysMMC sichern** oder **emuMMC sichern**.

>>> Benutzer wählen
Wähle den Benutzer. Gibt es nur einen, entfällt dieser Schritt.

![Benutzer wählen|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/sichern-benutzer.png)

>>> Spielstände auswählen
Die Spielstände des Benutzers sind schon ausgewählt. Tippe auf einen Eintrag, um ihn an- oder abzuwählen, oder nutze **Alle an/aus**.

![Spielstände auswählen|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/sichern-auswahl.png)

Einträge mit **Gerät** gelten für alle Benutzer der Konsole, zum Beispiel die Insel in Animal Crossing. Sie sind **nicht** vorausgewählt, wähle sie bei Bedarf selbst aus. Beschädigte Spielstände lassen sich nicht auswählen.

>>> Sichern starten
Tippe oben auf **Sichern**. **Abbrechen** wirkt, sobald der laufende Spielstand fertig ist.

![Sicherung läuft|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/sichern-laeuft.png)

>>> Ergebnis
![Sicherung erfolgreich|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/sichern-ergebnis.png)
>>>

Jede Sicherung wird doppelt abgelegt:

| Ordner | Wofür |
|---|---|
| `sd:/DumpNX/backup/<Datum>_<Uhrzeit>_sys` bzw. `_emu` | Zum [Zurückspielen](#sicherung-zurückspielen) mit DumpNX |
| `sd:/DumpNX/saves/<Spiel> [<Title-ID>]/<Benutzer> <Zeit>/` | Entpackte Dateien, z. B. für **JKSV** oder Emulatoren |

!!!tip Auf den PC kopieren
Kopiere den Ordner `sd:/DumpNX` ab und zu auf den PC. Geht die SD-Karte kaputt, sind sonst auch die Sicherungen weg.
!!!

---

## Spielstände übertragen

Damit nimmst du zum Beispiel deinen Fortschritt vom Originalsystem mit ins emuMMC.

!!!warning Vorher das Ziel sichern
Der bisherige Spielstand im Ziel wird **überschrieben und nicht gesichert**. Mach vorher eine [Sicherung](#spielstände-sichern) des Zielsystems.
!!!

>>> Richtung wählen
Tippe auf **Übertragen** und wähle die Richtung.

![Richtung wählen|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/uebertragen-richtung.png)

Bei **emuMMC nach sysMMC** erscheint zuerst eine Warnung. Lies sie, bevor du auf **Verstanden, weiter** tippst.

![Warnung vor dem Schreiben ins sysMMC|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/uebertragen-warnung.png)

!!!danger Bann-Risiko im sysMMC
**Gemoddete oder veränderte Spielstände** können zum **Bann** der Konsole oder des Accounts führen, sobald das sysMMC damit online geht. DumpNX erkennt nicht, ob ein Spielstand verändert wurde. Übertrage nur, was du selbst normal erspielt hast. Ein Restrisiko bleibt auch dann.
!!!

>>> Benutzer und Spielstände wählen
Wähle den Benutzer im **Quellsystem** und danach die Spielstände, wie beim [Sichern](#spielstände-sichern). Tippe dann auf **Weiter**.

>>> Zielbenutzer wählen
Wähle, wer die Spielstände im **Zielsystem** bekommt. **Gleiches Konto wie in der Quelle** markiert denselben Benutzer. Ein anderer geht auch, DumpNX passt den Spielstand automatisch an. Gibt es im Ziel nur denselben Benutzer, entfällt dieser Schritt.

![Zielbenutzer wählen|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/uebertragen-ziel.png)

>>> Plan prüfen
DumpNX zeigt für jeden Spielstand, was passieren wird. Was die Hinweise bedeuten, steht unter [Hinweise im Plan](#hinweise-im-plan).

![Plan prüfen|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/uebertragen-plan.png)

>>> Bestätigen
Tippe auf **Weiter** und dann auf **Jetzt überschreiben**.

![Überschreiben bestätigen|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/uebertragen-bestaetigen.png)

!!!danger Nicht ausschalten
Schalte die Konsole während des Schreibens **nicht aus**.
!!!

>>> Ergebnis
Starte danach das Zielsystem und prüfe die Spiele.

![Übertragung erfolgreich|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/uebertragen-ergebnis.png)
>>>

---

## Sicherung zurückspielen

Eine Sicherung geht immer in das System zurück, **aus dem sie stammt**. Der aktuelle Spielstand wird dabei überschrieben und nicht gesichert.

>>> Sicherung wählen
Tippe auf **Zurückspielen**. Die Liste zeigt Datum, Herkunft, Anzahl und Größe.

![Sicherung wählen|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/zurueckspielen-liste.png)

>>> Plan prüfen
Wähle ab, was du nicht zurückspielen willst, und tippe auf **Weiter**.

![Plan beim Zurückspielen|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/zurueckspielen-plan.png)

>>> Bestätigen
Tippe auf **Jetzt überschreiben**. Stammt die Sicherung aus dem sysMMC, gilt auch hier das [Bann-Risiko](#spielstände-übertragen) bei veränderten Spielständen.

![Zurückspielen bestätigen|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/zurueckspielen-bestaetigen.png)
>>>

---

## Hinweise im Plan

| Hinweis | Bedeutung |
|---|---|
| **wird überschrieben** | Alles in Ordnung |
| **wird überschrieben (Ziel ist beschädigt)** | Der Spielstand im Ziel ist defekt und wird durch den neuen ersetzt |
| **Ziel gehört einem anderen Benutzer** | Standardmäßig aus. Nur einschalten, wenn du den Spielstand dieses Benutzers wirklich ersetzen willst. |
| **fehlt im Ziel** | Spiel im Zielsystem einmal mit dem Benutzer starten, dann erneut versuchen |
| **andere Größe im Ziel** | Wird nicht angefasst, DumpNX schreibt nur bei gleicher Größe |
| **Ziel gehört jetzt zu einem anderen Spiel** | Wird nicht angefasst |
| **Sicherung beschädigt oder von einer anderen Konsole** | Lässt sich nicht zurückspielen |

---

## So schützt DumpNX deine Daten

- sysMMC und emuMMC sind **schreibgeschützt**. Der Schutz öffnet sich nur beim Übertragen und Zurückspielen, und nur für den gewählten Spielstand.
- Alles Geschriebene wird **zurückgelesen und verglichen**.
- **Abbrechen** wirkt erst, wenn der laufende Spielstand vollständig geschrieben ist.
