---
icon: question
label: "Probleme lösen"
order: 100
description: "Meldungen von DumpNX und was du dagegen tun kannst: Keys, SD-Karte, Tickets und Spielstände."
---

# Probleme lösen

## Start und Keys

| Meldung / Problem | Lösung |
|---|---|
| Nur ein Hinweis auf `res.pak` statt der Oberfläche | `sd:/bootloader/sys/res.pak` fehlt. Kopiere den `bootloader`-Ordner von hekate bzw. OmniNX erneut auf die SD-Karte. |
| DumpNX startet nicht per RCM-Injector | Dafür ist die Datei zu groß. Starte zuerst **hekate** und dort DumpNX. |
| **Keys fehlen** oder **prod.keys fehlt oder ist unvollständig** | [Lockpick RCM](/switch/system-backup/prodkeys.md) starten und die Keys neu dumpen |
| **SYSTEM-Partition nicht lesbar** oder **USER-Partition nicht lesbar** | Die `prod.keys` stammt meist von einer anderen Konsole. Mit Lockpick RCM neu dumpen. |
| `key_area_key_application` fehlt | Die `prod.keys` ist älter als deine Firmware. Neu dumpen. |
| **Kein emuMMC eingerichtet** | `sd:/emuMMC/emummc.ini` fehlt. [emuMMC erstellen](/switch/vorbereitung/emummc_erstellen.md) oder **sysMMC** wählen. |

## Spiele

| Meldung / Problem | Lösung |
|---|---|
| **Nintendo-Ordner gehoert nicht zu diesem MMC** | Die SD-Karte gehört zu einem anderen System. Es erscheinen nur Titel aus dem internen Speicher. Wähle das andere System oder lege die passende Karte ein. |
| Spiel fehlt in der Liste | Prüfe, ob das richtige System (sysMMC / emuMMC) gewählt ist. Spiele, die nur auf einer eingelegten Cartridge sind, erscheinen nicht. |
| **Cartridge erkannt** | DumpNX liest nur installierte Spiele: [Spiele auf Cartridge](spiele.md#spiele-auf-cartridge) |
| Statt des Namens steht die Title-ID | [Namen und Icons](spiele.md#namen-und-icons) |
| **unvollständig** / **Titel unvollstaendig** | Der Download oder die Installation ist nicht fertig. Spiel im System vollständig installieren. |
| **Kein Ticket fuer diesen Titel auf dem NAND** | Das Ticket des eShop-Spiels fehlt. Spiel im System neu installieren bzw. herunterladen. |
| `eticket_rsa_keypair` fehlt oder passt nicht | Der Dump funktioniert nur auf dieser Konsole. Keys mit Lockpick RCM neu dumpen, dann das Spiel erneut dumpen. |
| **Nicht genug Platz auf der SD-Karte** | Platz schaffen, z. B. fertige Dumps aus `sd:/DumpNX` auf den PC verschieben |
| **RomFS nur mit installiertem Spiel** / **Das Spiel zum Update fehlt** | Das Update-RomFS wird aus Spiel und Update zusammengesetzt. Installiere auch das Spiel vollständig. |
| **ohne ExeFS** | DLC haben keine Programmdateien. Wähle **NSP** oder **RomFS**. |
| **Dieser Titel hat kein RomFS** / **kein ExeFS** | Diesen Teil gibt es bei dem Titel nicht. Wähle ein anderes Format. |
| **Das Spiel ist ohne Update unvollstaendig (sparse)** | Bei diesem Spiel liegt ein Teil der Daten im Update. Dumpe das **Update** als RomFS, es enthält alles. |
| **Pruefsummen passen nicht** | Keys mit Lockpick RCM neu dumpen. Hilft das nicht, ist das Spiel beschädigt: im System neu installieren. |
| **Format** / **Kompression noch nicht unterstuetzt** | Dieses Spiel kann DumpNX nicht als RomFS bzw. ExeFS dumpen. Nimm **NSP**. |
| Dump ist ein Ordner statt einer Datei | Normal auf FAT32: [Ordner statt Datei bei über 4 GB](spiele.md#ordner-statt-datei-bei-über-4-gb) |
| **Zu heiß: Pause** | Abwarten, der Dump läuft von selbst weiter |

## Spielstände

| Meldung / Problem | Lösung |
|---|---|
| **Keine Spielstände im …** | In diesem System gibt es noch keine Spielstände |
| **Noch keine Sicherungen** | Zuerst [Spielstände sichern](spielstaende.md#spielstände-sichern) |
| **fehlt im Ziel** | Spiel im Zielsystem einmal mit dem Benutzer starten |
| **andere Größe im Ziel** | DumpNX schreibt nur bei gleicher Größe, dieser Spielstand wird übersprungen |
| **Der Spielstand im Ziel ist unvollständig** | Vorgang sofort wiederholen, bevor du das Spiel startest |

!!!info Nicht unterstützt
Entwicklerkonsolen werden nicht unterstützt.
!!!
