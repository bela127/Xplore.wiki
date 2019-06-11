# Ziele

* Dateien können an mehreren orten "gleichzeitig liegen" bzw es gib links zwischen Orten
* Es ist egal wo Dateien liegen, nur ihre tags spezifizieren einen uneindeutigen Ort

# Anforderungen Datenbank Teil
## Knoten und Kanten
Anstelle von einer Ordnerstruktur wird eine Graphstruktur mit gerichteten Kanten verwendet

## UID
Jeder Knoten benötigt einen UID
Lokal UID, mit dadenbankname Global UID

UP Uniq parent
eventuell an webstandards anlehnen kann -> URI
Phisikalischer speicherort der Dateien

## Knoten
Es gibt Knoten mit unterschiedlicher funktionalität
Nicht alle Knoten sind "Ordner Knoten"

Jeder Knoten hat funktionsverweise

* Ordner Knoten
** Sind Knoten untehalb derer "Datei Knoten" und andere "Ordner Knoten" liegen können
** Haben ein und ausgehende Verweise
* Datei Knoten
** Sind Knoten die mit einer Datei verknüpft sind
** Zeigen auf den phisikalischen ort der Datei
** haben nur eingehende keine ausgehenden verweise
* Name Knoten
** (Tags) Jeder vergebene Name (eines anderen Knoten) wird nicht im entsprechenden Knoten als String sonder als einmaliger UID Name Knoten gespeichert.
** Damit ist der entsprechende Knoten kind des Name Knotens dessen namen er trägt
* Modul Knoten
** Jedes Modul kann eine eigene Klasse von Knoten anbieten und verarbeiten (speichern von knoten?)
* Datenbank Knoten / Share Knoten
** Jede Datenbank bietet als Schnittstelle einen Knoten an unter dem alle Knoten liegen die auf der Datenbank gespeichert sind
** Share knoten bieten nur Teil der Datenbank an
* Alias Knoten
** Es gibt spezielle Knoten die eine UID einer Externen Datenbank beinhalten, und unter denen alle von mir angelegten referenzen die zwischen mir und der datenbank bestehen
* Container Knoten

## Verweise
an beliebigen stellen speicherbar? eigenes Objekt

## Module
Module verarbeiten Knoten einer bestimmten Klasse und bieten so Knotenspezifische Funktionalität
Wie bindet man Module an, die Standartfunktionalität ersetzen

# Anforderungen GUI

## Module
Im frontend gibt es bestimmte bereiche in denen Module ihr eigenes Frontend einbinden können

* Settings
** jedes Module kann seine eigenen Einstellungen registrieren
* Knoten View
** Für Jeden vom Modul bearbeiteten Knoten kann das Modul einen View mitliefern