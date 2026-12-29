# Decorator

[[Übersicht]] · Strukturmuster

> [!abstract] Verhalten in Schichten ergänzen
> Ein Decorator umschließt ein Objekt derselben Schnittstelle und ergänzt einen Aufruf vor oder nach der Weiterleitung.

## Beispiel in C#

Eine Pizza erhält Käse und Oliven. Jeder Belag addiert seinen Preis zum Preis der inneren Pizza.

```csharp
class Cheese(IPizza pizza) : IPizza
{
    public decimal Price => pizza.Price + 1.50m;
}
```

## Worauf es ankommt

Die Reihenfolge kann das Ergebnis ändern. Ein Rabatt vor dem Aufpreis ergibt einen anderen Preis als ein Rabatt auf die gesamte Pizza.

---

**Verwandt** · [[Proxy]] · [[Adapter]]
