# Liskovsches Substitutionsprinzip

[[Übersicht]] · [[Beschreibung|SOLID]] / Liskov Substitution Principle

> [!abstract] Untertypen verlässlich einsetzen
> Ein Untertyp muss alle Zusagen des Basistyps einhalten. Er darf keine strengeren Voraussetzungen verlangen und keine schwächeren Ergebnisse liefern.

## Beispiel in C#

Ein veränderbares Rechteck verspricht unabhängig setzbare Seiten. Ein Quadrat, das beide Seiten gleichzeitig ändert, verletzt diese Zusage.

```csharp
rectangle.Width = 5;
rectangle.Height = 4;
Debug.Assert(rectangle.Area == 20);
```

## Worauf es ankommt

Teste jeden Untertyp mit denselben Vertragstests. Wenn nur die Fläche benötigt wird, können beide Formen ein gemeinsames IShape mit lesbarer Fläche anbieten.

---

**Verwandt** · [[Interface-Segregation-Prinzip]] · [[Open-Closed-Prinzip]]
