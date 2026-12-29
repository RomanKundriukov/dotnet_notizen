# Decorator

[[Roadmap]] · Lektion 5 von 23 · Strukturmuster

> [!abstract] Verhalten in Schichten ergänzen
> Ein Decorator umschließt ein Objekt derselben Schnittstelle und ergänzt einen Aufruf vor oder nach der Weiterleitung.

## Wie kombinierst du Extras ohne eine Klasse pro Kombination?

Eine Pizzeria bietet Käse und Oliven an. Mit einer eigenen Klasse für jede Kombination brauchst du bereits PizzaMitKäse, PizzaMitOliven und PizzaMitBeidem. Doppelter Käse bringt weitere Varianten.

Eine Zutat umschließt eine beliebige Pizza und ist selbst wieder als Pizza verwendbar. Das funktioniert, weil Grundpizza und Zutaten denselben Vertrag IPizza erfüllen. Du kannst deshalb mehrere Zutaten ineinanderstecken.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

```csharp
IPizza pizza = new Cheese(new Cheese(new Margherita()));
Console.WriteLine(pizza.Price);

interface IPizza { int Price { get; } }
class Margherita : IPizza
{
    public int Price => 6;
}
class Cheese(IPizza inner) : IPizza
{
    public int Price => inner.Price + 2;
}
```

> [!example]- Ausgabe anzeigen
> `10`

## Schritt für Schritt

1. Die äußere Käseschicht fragt die innere nach ihrem Preis. Auch die innere Schicht muss zuerst weiterfragen.
2. Die Grundpizza liefert 6. Erst jetzt kann die innere Schicht 2 addieren und 8 zurückgeben.
3. Die äußere Schicht addiert weitere 2. Der Kunde sieht nur den Gesamtpreis 10.

## Worauf es ankommt

Die Reihenfolge kann das Ergebnis ändern. Ein Rabatt vor dem Aufpreis ergibt einen anderen Preis als ein Rabatt auf die gesamte Pizza.

## Mini-Aufgabe

Ein Rabatt halbiert den Preis. Was kosten Rabatt(Käse(Pizza)) und Käse(Rabatt(Pizza))?

> [!success]- Lösung vergleichen
> Im ersten Fall halbierst du 8 und zahlst 4. Im zweiten halbierst du 6 und addierst danach 2. Du zahlst 5. Die Reihenfolge gehört also zur Fachregel.

---

**Verwandt** · [[Proxy]] · [[Adapter]]

[[Adapter|← Adapter]] · [[Roadmap|Lernpfad]] · [[Proxy|Proxy →]]
