# Softwareentwicklung und Algorithmen

## Algorithmen

- [[Binare Search|Binäre Suche (Binary Search)]] · Einen Wert in einer sortierten Liste finden, mit Python-Beispiel und Ablauf für Treffer und Fehlschlag.

## Softwareentwurf mit C#

Ein Entwurfsmuster beschreibt eine wiederkehrende Lösung mit bestimmten Voraussetzungen und Kosten. Entwurfsprinzipien helfen, die Eigenschaften einer konkreten Lösung zu beurteilen.

## Orientierung nach Problem

| Situation | Passende Ansätze |
| --- | --- |
| Ein Fremdsystem erwartet ein anderes Format. | [[Adapter]] übersetzt Aufrufe. [[Facade]] bündelt mehrere Arbeitsschritte. |
| Dieselbe Aktion soll unterschiedlich ablaufen. | [[Strategy]] für frei wählbare Verfahren, [[State]] für zustandsabhängige Reaktionen. |
| Änderungen sollen rückgängig gemacht werden. | [[Command]] hält die Aktion fest, [[Memento]] sichert den Zustand. |
| Mehrere Komponenten reagieren auf Änderungen. | [[Observer]] verteilt Ereignisse, [[Mediator]] koordiniert gemeinsame Regeln. |
| Ein Objekt ist aufwendig zu erzeugen. | [[Builder]] organisiert einzelne Schritte, [[Prototype]] übernimmt eine vorhandene Konfiguration. |
| Fachregeln hängen direkt an einer Datenbank. | [[Dependency-Inversion-Prinzip]] und [[Onion-Architektur]] beschreiben die Trennung. |

[[Beschreibung|SOLID im Überblick]] · [[Onion-Architektur]] · [[Abstrakte Klassen vs. Interfaces in Csharp|Abstrakte Klassen vs. Interfaces in C#]]

## Entwurfsmuster

### Erzeugungsmuster

- [[Abstract Factory]] · Zusammenpassende Produkte erzeugen
- [[Builder]] · Komplexe Objekte schrittweise aufbauen
- [[Factory Method]] · Die Produktwahl einer Unterklasse überlassen
- [[Prototype]] · Ein vorkonfiguriertes Objekt kopieren
- [[Singleton]] · Eine Instanz gemeinsam nutzen
- [[Fluent Builder]] · Objekte mit lesbaren Aufrufketten erzeugen

### Strukturmuster

- [[Adapter]] · Eine fremde Schnittstelle übersetzen
- [[Bridge]] · Zwei Varianten unabhängig kombinieren
- [[Composite]] · Einzelobjekte und Gruppen gleich behandeln
- [[Decorator]] · Verhalten in Schichten ergänzen
- [[Facade]] · Ein Subsystem einfacher bedienen
- [[Flyweight]] · Gemeinsame Daten nur einmal speichern
- [[Proxy]] · Zugriff auf ein Objekt steuern

### Verhaltensmuster

- [[Chain of responsibility|Chain of Responsibility]] · Anfragen gezielt weiterreichen
- [[Command]] · Aktionen als Objekte speichern
- [[Interpreter]] · Kleine Regelsprachen auswerten
- [[Iterator]] · Sammlungen schrittweise durchlaufen
- [[Mediator]] · Zusammenspiel zentral koordinieren
- [[Memento]] · Einen früheren Zustand wiederherstellen
- [[Observer]] · Mehrere Empfänger benachrichtigen
- [[State]] · Verhalten vom aktuellen Zustand abhängig machen
- [[Strategy]] · Einen Algorithmus austauschen
- [[Template Metdod|Template Method]] · Einen festen Ablauf mit variablen Schritten definieren
- [[Visitor]] · Neue Operationen für stabile Typen ergänzen

## Entwurfsprinzipien

- [[Prinzip der einzigen Verantwortlichkeit]] · Unabhängige Änderungsgründe trennen
- [[Open-Closed-Prinzip]] · Neue Varianten mit wenig Änderung ergänzen
- [[Liskovsches Substitutionsprinzip]] · Untertypen verlässlich einsetzen
- [[Interface-Segregation-Prinzip]] · Schnittstellen nach Bedarf aufteilen
- [[Dependency-Inversion-Prinzip]] · Fachlogik von Technik entkoppeln
- [[Tell-Don't-Ask-Prinzip]] · Entscheidungen bei den zugehörigen Daten lassen

## Architektur und C#

- [[Onion-Architektur]] · Geschäftsregeln von Infrastruktur trennen
- [[Abstrakte Klassen vs. Interfaces in Csharp|Abstrakte Klassen vs. Interfaces in C#]] · Gemeinsame Basis oder gemeinsame Fähigkeit wählen
