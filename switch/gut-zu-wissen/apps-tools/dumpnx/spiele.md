---
icon: package
label: "Spiele dumpen"
order: 300
description: "Installierte Switch-Spiele, Updates und DLC mit DumpNX als NSP auf die SD-Karte dumpen."
---

# Spiele dumpen

DumpNX speichert installierte **Spiele, Updates und DLC** als NSP auf die SD-Karte. NAND und installierte Spiele werden dabei **nur gelesen**.

!!!warning Voraussetzungen
- Vollständige `prod.keys` **dieser** Konsole ([prod.keys dumpen](/switch/system-backup/prodkeys.md))
- Das Spiel ist **installiert**. Eingelegte Module liest DumpNX nicht.
- Genug freier Platz auf der SD-Karte

Dumpe nur Spiele, die du selbst besitzt.
!!!

---

## Spiel dumpen

>>> Spiele öffnen
Starte [DumpNX](index.md#dumpnx-starten) und tippe auf **Spiele**.

>>> System wählen
- **sysMMC** – das Originalsystem (interner Speicher und `sd:/Nintendo`)
- **emuMMC** – das emulierte System mit seinem eigenen Nintendo-Ordner

![sysMMC oder emuMMC wählen|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/spiele-quelle.png)

Steht darunter **eTicket-Key verfügbar**, funktionieren eShop-Dumps auch auf anderen Konsolen ([mehr dazu](#eshop-spiele)).

>>> Spiel auswählen
Die Liste zeigt, was zu jedem Spiel installiert ist (Update, DLC), wo es liegt und wie groß es ist. Mit **unvollständig** markierte Spiele enthalten Inhalte, die nicht komplett installiert sind. Diese lassen sich nicht dumpen.

![Spieleliste|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/spiele-liste.png)

>>> Inhalt dumpen
Tippe auf **Spiel**, **Update** oder ein **DLC**, um nur diesen Inhalt zu dumpen. **Alle dumpen** speichert alles nacheinander.

![Inhalte eines Spiels|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/spiele-inhalte.png)

!!!warning Startet sofort
Der Dump beginnt direkt nach dem Antippen, ohne weitere Rückfrage.
!!!

>>> Warten
Du siehst Fortschritt, Geschwindigkeit und Restzeit. **Details** zeigt das Protokoll, **Abbrechen** stoppt den Dump und löscht die unfertige Datei.

![Dump läuft|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/spiele-dumpen.png)

Wird die Konsole zu heiß, pausiert DumpNX und macht danach von selbst weiter.

>>> Ergebnis
Bei **Dump erfolgreich** liegt die Datei in `sd:/DumpNX/games`.

![Dump erfolgreich|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/spiele-ergebnis.png)
>>>

---

## Dateien und Ordner

Die Dumps heißen:

```
sd:/DumpNX/games/<Name> [<Title-ID>][v<Version>][BASE|UPD|DLC].nsp
```

`BASE` ist das Spiel, `UPD` das Update und `DLC` ein Zusatzinhalt.

### Ordner statt Datei bei über 4 GB

**FAT32** kann keine Dateien über 4 GB speichern. Größere Dumps werden dort zu einem **Ordner** mit den Teilen `00`, `01` und so weiter. Auf **exFAT** entsteht immer eine einzelne Datei.

- **DBI** und **Tinfoil** lesen den Ordner direkt.
- Kopierst du ihn über **DBI (MTP)** auf den PC, fügt DBI die Teile zusammen.
- Mit einem Kartenleser am Windows-PC fügst du sie im Ordner selbst zusammen, mit allen Teilen in der richtigen Reihenfolge:

```
copy /b 00+01+02 spiel.nsp
```

---

## Gut zu wissen

### Prüfung

Jede Inhaltsdatei wird beim Dumpen per **SHA-256** geprüft. Ist sie beschädigt, löscht DumpNX den Dump und meldet den Fehler. Ein Dump, der als erfolgreich gemeldet wird, ist also vollständig.

### eShop-Spiele

eShop-Spiele sind mit einem **persönlichen Ticket** an Konsole und Account gebunden. DumpNX ersetzt es durch ein allgemeines Ticket **ohne Geräte- und Account-ID**. Das NSP lässt sich damit auf jeder Konsole mit **Sigpatches** installieren.

Dafür braucht DumpNX den `eticket_rsa_keypair` aus deiner `prod.keys`. Fehlt er oder passt er nicht zur Konsole, bleibt das persönliche Ticket im Dump. Das NSP funktioniert dann nur auf **dieser** Konsole **und enthält weiterhin deine Geräte- und Account-ID**.

### Vom Modul installierte Spiele

Wurde ein Spiel vom Modul installiert, stellt DumpNX den Original-Header des Moduls wieder her.

### Namen und Icons

Namen und Icons kommen aus den Spielen selbst. Lässt sich ein Name nicht lesen, steht dort die **Title-ID**. Dann hilft eines davon:

- die Offline-Datenbank von **CyberFoil** (`sd:/switch/CyberFoil/offline_db/titles.pack`)
- eigene Namen in `sd:/DumpNX/titles.txt`, eine Zeile pro Spiel:

```
0100152000022000=Mario Kart 8 Deluxe
```
