# Anforderungen Datenbank Teil
## Knoten und Kanten
Anstelle von einer Ordnerstruktur wird eine Graphstruktur mit gerichteten Kanten verwendet

## UID
Jeder Knoten benötigt einen UID
eventuell an webstandards anlehnen kann -> URI

## Knoten
Es gibt Knoten mit unterschiedlicher funktionalität
Nicht alle Knoten sind "Ordner Knoten"

* Ordner Knoten
** Sind Knoten untehalb derer "Datei Knoten" und andere "Ordner Knoten" liegen können
* Datei Knoten
** Sind Knoten die mit einer Datei verknüpft sind
* Name Knoten
** 
* Modul Knoten
** Jedes Modul kann eine eigene Klasse von Knoten anbieten und verarbeiten (speichern von knoten?)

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