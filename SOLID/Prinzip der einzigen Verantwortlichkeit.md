# Prinzip der einzigen Verantwortlichkeit

[[Übersicht]] · [[Beschreibung|SOLID]] / Single Responsibility Principle

> [!abstract] Unabhängige Änderungsgründe trennen
> Eine Komponente sollte für einen zusammenhängenden fachlichen Bereich verantwortlich sein. Entscheidend ist, wer aus welchem Grund Änderungen verlangt.

## Unabhängige Änderungsgründe

Das Single Responsibility Principle (SRP) hilft, wenn verschiedene fachliche Entscheidungen dieselbe Klasse verändern. Entscheidend sind die Gründe für eine Änderung. Mehrere eng zusammengehörige Berechnungen können durchaus eine gemeinsame Verantwortung bilden.

## C#-Ausschnitt

Das Reporting-Team ändert die Kennzahlen, das Designteam das Drucklayout. Trenne deshalb Berechnung und Ausgabe.

```csharp
var report = calculator.Create(sales);
printer.Print(report);
```

## Weitere Einsatzsituationen

### Lohnabrechnung

Die Personalabteilung ändert Überstundenregeln. Das Layoutteam ändert die PDF-Vorlage. Getrennte Berechnung und Darstellung vermeiden, dass ein Layoutwechsel die Berechnungslogik berührt.

### Benutzerverwaltung

Eine Registrierung prüft die Eingaben, speichert das Konto und verschickt eine Begrüßung. Der Anwendungsfall kann den Ablauf koordinieren, während Adressprüfung und E-Mail-Vorlage unabhängig gepflegt werden.

## Grenzen und Besonderheiten

Mehrere Methoden können derselben Verantwortung dienen. Eine Trennung lohnt sich bei voneinander unabhängigen Änderungen.

---

**Verwandt** · [[Interface-Segregation-Prinzip]] · [[Tell-Don't-Ask-Prinzip]]
