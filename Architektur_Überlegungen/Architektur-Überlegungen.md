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

Jeder Knoten hat funktionsverweise bezw eltern

### Ordner Knoten
* Sind Knoten untehalb derer "Datei Knoten" und andere "Ordner Knoten" liegen können
* Haben ein und ausgehende Verweise
### Datei Knoten
* Sind Knoten die mit einer Datei verknüpft sind
* Zeigen auf den phisikalischen ort der Datei
* haben nur eingehende keine ausgehenden verweise
### Name Knoten (ehemals Tags)
* Jeder an einen Knoten vergebene Name wird als Name Knoten gespeichert
* Der Nameknoten ist dann mit allen Knoten die den selben Namen haben verknüpft
* Damit ist der entsprechende Knoten kind des Name Knotens dessen namen er trägt
* Ein Nameknoten ist einmalig
* Es gibt also keine 2 Nameknoten mit dem selben Namen
### Modul Knoten
* Jedes Modul kann eine eigene Klasse von Knoten anbieten und verarbeiten (speichern von knoten?)
### Datenbank Knoten
* Jede Schnittstelle einer Datenbank wird als Knoten repräsentiert, unter dem alle Knoten liegen die auf der Datenbank gespeichert sind.
* dieser Knoten wird lokal gespeichert enthält alle Daten für den zugriff auf die Datenbank und erhält einen Lokalen Uniq Name
### Share Knoten
* Share knoten speichern welche teile einer Datenbank mit anderen geteilt werden
### Alias Knoten
* Es gibt spezielle Knoten die eine UID einer Externen Datenbank beinhalten, und unter denen alle von mir angelegten referenzen die zwischen mir und der datenbank bestehen
* Dateien und Ordner Knoten einer anderen Datenbank die lokal als verweis gespeichert werden
* Standartmäsig hat er den Orginalnamen (ggf Name Knoten in eigener Datenbank hinzugefügt)
* Name kannn aber geändert werden

![Knoten Speicherort bei verschiedenen Servern](bilder/Knoten_Speicherort_page001.svg)


### Container (noch überlegen ob sinnvoll)
* Dateien sind nicht direkt unter folder knoten sondern in Container gespeichert
* Merge ist nötig???
* Verhalten beim anlegen einer neuen Datei -> wo wird datei gespeichert? im einen im anderen in beiden?

## Verweise
an beliebigen stellen speicherbar? eigenes Objekt

Kein eigenes objekt, wenn dann Alias Knoten

## Module
Module verarbeiten Knoten einer bestimmten Klasse und bieten so Knotenspezifische Funktionalität
Wie bindet man Module an, die Standartfunktionalität ersetzen

# Anforderungen GUI

## Module
Im frontend gibt es bestimmte bereiche in denen Module ihr eigenes Frontend einbinden können

### Settings
* jedes Module kann seine eigenen Einstellungen registrieren
### Knoten View
* Für Jeden vom Modul bearbeiteten Knoten kann das Modul einen View mitliefern

## Ordner Verwaltung

### iojoij

# Usecases

## Verknüpfungen erstellen

* Verknüpfung von einem zum anderen Knoten kann einfach über Maus erstellt werden

## Ordner/Dateien Verschieben

* Verschieben entspricht neuem Link anlegen, es werden keine Links gelöscht

* Link kann an den enden angefasst werden, und zu einem anderen knoten verschoben

* (eventuell) über zusatz funktion alle Eingehenden Links löschen beim verschieben

* (eventuell) über zusatz funktion alle übergeordneten Eingehenden Links löschen beim verschieben

## Dateien Erstellen

## Neue Knoten erstellen

## Ordner/Dateien Kopieren



## Löschen
Verknüpfungen und Ordner/Datei Löschen sind zwei getrennte Funktionen

### Ordner/Dateien Löschen
* wenn löschen ausgewählt wird muss angezeigt werden was alles gelöscht wird (wegen kreisen im Graph)

* standart nur Ordner one Verknüpfungen von anderen Ordnern werden gelöscht

#### Papierkorb

Alle gelöschten Dateien und ordner werden automatisch unter den "Papierkorb Knoten" gehängt (und standartmäsig nicht mehr angezeigt)

Bei auswahl des Papierkorbes werden die gelöschten Ordner wieder im Orginal Graph angezeigt (wo sie sich befunden haben)

### Verknüpfungen löschen
* wenn die letzte verknüpfung auf einen Knoten gelöscht wird kommt eine Meldung

## Freigaben