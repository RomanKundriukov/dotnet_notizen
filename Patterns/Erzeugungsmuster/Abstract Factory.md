# Abstract Factory

[[Übersicht]] · Erzeugungsmuster

> [!abstract] Zusammenpassende Produkte erzeugen
> Eine Fabrik liefert mehrere Produkttypen einer Familie. Der Client kennt nur ihre Schnittstellen.

## Beispiel in C#

Eine Oberfläche braucht Buttons und Menüs im selben Stil. Beim Start wählst du die Fabrik für das gewünschte Design.

```csharp
var button = ui.CreateButton();
var menu = ui.CreateMenu();
```

## Worauf es ankommt

Eine neue Designfamilie braucht nur eine weitere Fabrik. Ein neuer Produkttyp wie Tooltip betrifft dagegen jede Fabrik.

---

**Verwandt** · [[Factory Method]] · [[Builder]]
