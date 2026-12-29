# Prinzip der einzigen Verantwortlichkeit

[[Übersicht]] · [[Beschreibung|SOLID]] / Single Responsibility Principle

> [!abstract] Unabhängige Änderungsgründe trennen
> Eine Komponente sollte für einen zusammenhängenden fachlichen Bereich verantwortlich sein. Entscheidend ist, wer aus welchem Grund Änderungen verlangt.

## Beispiel in C#

Das Reporting-Team ändert die Kennzahlen, das Designteam das Drucklayout. Trenne deshalb Berechnung und Ausgabe.

```csharp
var report = calculator.Create(sales);
printer.Print(report);
```

## Worauf es ankommt

Mehrere Methoden können derselben Verantwortung dienen. Trenne dort, wo Änderungen unabhängig voneinander auftreten.

---

**Verwandt** · [[Interface-Segregation-Prinzip]] · [[Tell-Don't-Ask-Prinzip]]
