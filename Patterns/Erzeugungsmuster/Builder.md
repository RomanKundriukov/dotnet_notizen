# Builder

[[Übersicht]] · Erzeugungsmuster

> [!abstract] Komplexe Objekte schrittweise aufbauen
> Ein Builder sammelt die Bausteine eines Objekts. Erst `Build()` liefert das fertige Ergebnis.

## Beispiel in C#

Für verschiedene Brotsorten kombinierst du Mehl, Wasser und optionale Zutaten. Ein Director kann häufige Rezepte als feste Schrittfolge kapseln.

```csharp
builder.AddFlour(500);
builder.AddWater(320);
var bread = builder.Build();
```

## Worauf es ankommt

Prüfe Pflichtangaben vor der Rückgabe. Bei zwei klaren Parametern reicht meist ein Konstruktor.

---

**Verwandt** · [[Fluent Builder]] · [[Abstract Factory]]
