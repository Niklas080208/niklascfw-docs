---
icon: package
label: "Spiele dumpen"
order: 300
description: "Installierte Switch-Spiele, Updates und DLC mit DumpNX als NSP, RomFS oder ExeFS auf die SD-Karte dumpen."
---

# Spiele dumpen

DumpNX speichert installierte **Spiele, Updates und DLC** auf die SD-Karte: als **NSP** zum Installieren oder als einzelne Dateien (**RomFS** und **ExeFS**), z. B. für Mods. NAND und installierte Spiele werden dabei **nur gelesen**.

!!!warning Voraussetzungen
- Vollständige `prod.keys` **dieser** Konsole ([prod.keys dumpen](/switch/system-backup/prodkeys.md))
- Das Spiel ist **installiert**. Eine eingelegte Cartridge liest DumpNX nicht ([mehr dazu](#spiele-auf-cartridge)).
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

>>> Format wählen
Oben steht das **Format**. Voreingestellt ist **NSP**. Jedes Antippen schaltet weiter: **NSP → RomFS → ExeFS → RomFS + ExeFS**. Was die Formate enthalten, steht unter [RomFS und ExeFS](#romfs-und-exefs).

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
Bei **Dump erfolgreich** ist alles gespeichert, ein NSP liegt in `sd:/DumpNX/games`. Den Ordner nennt DumpNX auch im Ergebnis.

![Dump erfolgreich|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/spiele-ergebnis.png)
>>>

---

## RomFS und ExeFS

| Format | Inhalt | Verfügbar für |
|---|---|---|
| **NSP** | Installierbares Paket | Spiel, Update, DLC |
| **RomFS** | Spieldateien wie Texturen, Musik und Texte | Spiel, Update, DLC |
| **ExeFS** | Programmdateien (`main`, `rtld`, `sdk`, `main.npdm` …) | Spiel, Update |
| **RomFS + ExeFS** | Beides nacheinander | Spiel, Update (DLC nur RomFS) |

![Format RomFS gewählt|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/spiele-format-romfs.png)

Jeder Titel bekommt einen eigenen Ordner. Beim Update steht dort die Title-ID des Updates, sie endet auf `800`:

```
sd:/DumpNX/romfs/<Name> [<Title-ID>]/
sd:/DumpNX/exefs/<Name> [<Title-ID>]/
```

![RomFS-Dump erfolgreich|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/spiele-ergebnis-romfs.png)

!!!tip Spiel oder Update dumpen?
Für das **RomFS auf dem aktuellen Stand** dumpst du das **Update**. DumpNX setzt es mit dem Spiel zum vollständigen RomFS zusammen. Das Spiel muss dafür installiert sein. Das RomFS vom **Spiel** enthält den Stand ohne Update.
!!!

- **Dateinamen:** Zeichen, die auf der SD-Karte nicht erlaubt sind, werden zu `_`. Unterscheiden sich zwei Namen nur in der Groß- und Kleinschreibung, bekommt der zweite ein `~1`. Das Ergebnis zeigt, wie viele Namen angepasst wurden.
- **Dateien über 4 GB:** Auf **FAT32** wird auch hier ein [Ordner mit Teilen](#ordner-statt-datei-bei-über-4-gb) daraus. Für Mods ist **exFAT** oder das Zusammenfügen am PC praktischer.
- **Dauer:** Spiele mit sehr vielen kleinen Dateien können länger dauern als ein NSP.

---

## Mehrere Spiele auf einmal

>>> Auswahl öffnen
Tippe in der Spieleliste auf **Mehrere**.

>>> Spiele auswählen
Tippe die gewünschten Spiele an. Ein grüner Haken heißt ausgewählt, **Alle** wählt alle aus. Oben links stehen Anzahl und Größe.

![Mehrere Spiele auswählen|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/spiele-mehrere.png)

>>> Format wählen und dumpen
Stelle das **Format** ein und tippe auf **Dumpen**. Von jedem Spiel werden **Spiel, Update und DLC** gedumpt. Unvollständige Inhalte lässt DumpNX aus.

>>> Ergebnis
Das Ergebnis listet jeden Dump einzeln auf, **Fehler stehen oben**. Schlägt ein Dump fehl, macht DumpNX mit dem nächsten weiter.

![Ergebnis für mehrere Spiele|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/spiele-mehrere-ergebnis.png)
>>>

---

## Spiele auf Cartridge

DumpNX kann nicht direkt von der Cartridge dumpen. Steckt beim Öffnen der Spieleliste eine Cartridge, erscheint darüber ein Hinweis:

![Hinweis bei eingelegter Cartridge|700x394](/images/switch/gut-zu-wissen/apps-tools/dumpnx/spiele-cartridge.png)

1. Starte die CFW und installiere das Spiel von der Cartridge, z. B. mit **DBI**.
2. Starte DumpNX und dumpe das installierte Spiel.

Beim **NSP** stellt DumpNX den Original-Header der Cartridge wieder her.

---

## Dateien und Ordner

Die NSP-Dumps heißen:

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

Beim Dumpen werden alle Daten per **SHA-256** geprüft, bei RomFS und ExeFS gegen die Prüfsummen im Spiel. Ist etwas beschädigt, löscht DumpNX den Dump und meldet den Fehler. Ein Dump, der als erfolgreich gemeldet wird, ist also vollständig.

### eShop-Spiele

eShop-Spiele sind mit einem **persönlichen Ticket** an Konsole und Account gebunden. DumpNX ersetzt es durch ein allgemeines Ticket **ohne Geräte- und Account-ID**. Das NSP lässt sich damit auf jeder Konsole mit **Sigpatches** installieren.

Dafür braucht DumpNX den `eticket_rsa_keypair` aus deiner `prod.keys`. Fehlt er oder passt er nicht zur Konsole, bleibt das persönliche Ticket im Dump. Das NSP funktioniert dann nur auf **dieser** Konsole **und enthält weiterhin deine Geräte- und Account-ID**.

### Namen und Icons

Namen und Icons kommen aus den Spielen selbst. Lässt sich ein Name nicht lesen, steht dort die **Title-ID**. Dann hilft eines davon:

- die Offline-Datenbank von **CyberFoil** (`sd:/switch/CyberFoil/offline_db/titles.pack`)
- eigene Namen in `sd:/DumpNX/titles.txt`, eine Zeile pro Spiel:

```
0100152000022000=Mario Kart 8 Deluxe
```
