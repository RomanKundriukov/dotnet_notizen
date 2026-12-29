# Prototype

[[Übersicht]] · Erzeugungsmuster

> [!abstract] Ein vorkonfiguriertes Objekt kopieren
> Ein Prototyp dient als Vorlage. Der Client kopiert ihn und ändert nur die abweichenden Werte.

## Beispiel in C#

Ein Zeichenprogramm mit einem Rectangle-Record dupliziert ein Rechteck mit Farbe und Position. Die Kopie erhält eine andere Breite.

```csharp
var original = new Rectangle(40, 20, "Rot");
var copy = original with { Width = 80 };
```

## Worauf es ankommt

with kopiert Referenzen nur flach. Soll eine veränderliche Punktliste unabhängig sein, kopiere auch die Liste und bei Bedarf ihre Elemente.

---

**Verwandt** · [[Builder]] · [[Memento]]
