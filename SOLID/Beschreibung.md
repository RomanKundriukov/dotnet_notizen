# SOLID

[[Übersicht]] · Entwurfsprinzipien

SOLID bezeichnet fünf Prinzipien für den Entwurf von Software. Sie beschreiben unterschiedliche Ursachen dafür, dass Änderungen an einer Stelle unerwartete Folgen an anderen Stellen haben. Die Prinzipien helfen besonders bei der Überarbeitung von bestehendem Code.

## Typische Probleme und passende Prinzipien

### S · [[Prinzip der einzigen Verantwortlichkeit|Single Responsibility]]

Eine Klasse berechnet Rechnungsbeträge und zeichnet das PDF. Änderungen an Steuersätzen und Seitenrändern betreffen dadurch dieselbe Klasse. Getrennte Komponenten erlauben unabhängige Änderungen und Tests.

### O · [[Open-Closed-Prinzip|Open/Closed]]

Ein neues Ausgabeformat erfordert Änderungen in mehreren Fallunterscheidungen. Ein Vertrag für die Ausgabe erlaubt zusätzliche Formate, während der Ablauf zur Rechnungserstellung stabil bleibt.

### L · [[Liskovsches Substitutionsprinzip|Liskov Substitution]]

Jeder Exporter verspricht eine lesbare Datei nach erfolgreicher Rückkehr. Ein Exporter, der zu diesem Zeitpunkt erst mit dem Schreiben beginnt, bricht diese Zusage. Eine gemeinsam definierte Abschlussbedingung macht die Implementierungen austauschbar.

### I · [[Interface-Segregation-Prinzip|Interface Segregation]]

Die Rechnungsansicht benötigt nur Lesezugriff. Ein eigener Lesevertrag hält Funktionen wie Löschen und Stornieren aus der Ansicht heraus. Ein Verwaltungsdienst kann zusätzlich den Änderungsvertrag verwenden.

### D · [[Dependency-Inversion-Prinzip|Dependency Inversion]]

Wenn die Rechnungslogik selbst einen konkreten PDF-Dienst erzeugt, hängt sie von technischen Einzelheiten ab. Ein vom Anwendungskern definierter Ausgabevertrag erlaubt den Austausch des Dienstes und Tests ohne Dateisystem.

## Zusammenspiel in der Praxis

Bei einem neuen CSV-Export trennt **SRP** die Berechnung von der Darstellung. **OCP** beschreibt, wie ein weiteres Format hinzukommt. **LSP** verlangt, dass der CSV-Exporter dieselben Zusagen einhält wie andere Exporter. **ISP** begrenzt seinen Vertrag auf die benötigten Operationen. **DIP** legt fest, welche Seite den Vertrag definiert.

Bei einer kleinen, stabilen Berechnung kann eine einzelne Funktion ausreichen. Zusätzliche Schnittstellen sind besonders dann hilfreich, wenn sich eine konkrete Abhängigkeit oder wiederholte Änderung dadurch vereinfachen lässt.
