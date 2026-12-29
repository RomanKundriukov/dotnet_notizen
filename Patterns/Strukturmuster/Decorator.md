# Decorator

[[Übersicht]] · Strukturmuster

> [!abstract] Verhalten in Schichten ergänzen
> Ein Decorator umschließt ein Objekt derselben Schnittstelle und ergänzt einen Aufruf vor oder nach der Weiterleitung.

## Ausgangsproblem und Lösung

Eine Pizzeria bietet Käse und Oliven an. Mit einer eigenen Klasse für jede Kombination entstehen bereits die Klassen PizzaMitKäse, PizzaMitOliven und PizzaMitBeidem. Doppelter Käse bringt weitere Varianten.

Eine Zutat umschließt eine beliebige Pizza und ist selbst wieder als Pizza verwendbar. Das funktioniert, weil Grundpizza und Zutaten denselben Vertrag IPizza erfüllen. Mehrere Zutaten lassen sich dadurch kombinieren.

## Kombinierbare Erweiterungen

Dekoratoren eignen sich für optionale Funktionen, die bei verschiedenen Objekten in unterschiedlichen Kombinationen vorkommen. Jede Schicht benötigt nur den gemeinsamen Vertrag. Die Reihenfolge entscheidet, welche Daten jede Schicht zu sehen bekommt.

## Beispiel in C#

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

> [!example] Ausgabe
> `10`

## Ablauf im Beispiel

1. Die äußere Käseschicht fragt die innere nach ihrem Preis. Auch die innere Schicht muss zuerst weiterfragen.
2. Die Grundpizza liefert 6. Erst jetzt kann die innere Schicht 2 addieren und 8 zurückgeben.
3. Die äußere Schicht addiert weitere 2. Der Kunde sieht nur den Gesamtpreis 10.

## Weitere Einsatzsituationen

### Datenströme

Ein GZipStream komprimiert Daten und schreibt sie in einen darunterliegenden FileStream. Derselbe Kompressionsschritt funktioniert mit einem MemoryStream. Das Ziel bleibt austauschbar.

### Preiskalkulation

Bei 6 Euro Grundpreis, 2 Euro Belag und 50 Prozent Rabatt ergeben sich 4 Euro, wenn der Rabatt auch den Belag umfasst. Gilt er nur für die Grundpizza, entstehen 5 Euro. Die Verschachtelung bildet die Geschäftsregel ab.

## Grenzen und Besonderheiten

Die Reihenfolge kann das Ergebnis ändern. Ein Rabatt vor dem Aufpreis ergibt einen anderen Preis als ein Rabatt auf die gesamte Pizza.

---

**Verwandt** · [[Proxy]] · [[Adapter]]
