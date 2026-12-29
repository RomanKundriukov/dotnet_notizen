# Builder

[[Roadmap]] · Lektion 8 von 23 · Erzeugungsmuster

> [!abstract] Komplexe Objekte schrittweise aufbauen
> Ein Builder sammelt die Bausteine eines Objekts. Erst `Build()` liefert das fertige Ergebnis.

## Wie entsteht ein gültiges Brot aus mehreren Schritten?

Ein Aufruf wie Bread(500, 320, true, false) verrät wenig über die Zutaten. Bei optionalen Angaben und Regeln zwischen den Werten kann leicht ein ungültiges Brot entstehen.

Der Builder ist ein vorläufiger Arbeitsbereich. Er sammelt die Zutaten und prüft sie gemeinsam, bevor er ein fertiges Objekt liefert. Das Brot selbst muss dadurch nie einen halbfertigen Zustand zeigen.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

```csharp
var builder = new BreadBuilder();
builder.AddFlour(500);
builder.AddWater(320);
var bread = builder.Build();
Console.WriteLine(bread.Flour + bread.Water);

record Bread(int Flour, int Water);
class BreadBuilder
{
    private int flour, water;
    public void AddFlour(int grams) => flour += grams;
    public void AddWater(int grams) => water += grams;
    public Bread Build()
    {
        if (flour <= 0 || water <= 0)
            throw new InvalidOperationException("Zutaten fehlen");
        return new Bread(flour, water);
    }
}
```

> [!example]- Ausgabe anzeigen
> `820`

## Schritt für Schritt

1. Die beiden Add-Methoden sammeln Grammangaben. Bis hierhin existiert nur der Builder.
2. Build prüft beide Mengen und erzeugt aus den Zahlen ein neues Bread.
3. Das Brot enthält 500 und 320 Gramm. Weitere Änderungen am Builder ändern dieses Brot nicht.

## Worauf es ankommt

Bei wenigen klaren Parametern reicht meist ein Konstruktor. Hier sind die zwei Zutaten absichtlich einfach gehalten. Weil der Record öffentlich erzeugt werden kann, gilt die Prüfung nur für den Weg über den Builder.

## Mini-Aufgabe

Was passiert, wenn du AddWater auslässt? Wie könntest du dasselbe Rezept häufiger verwenden?

> [!success]- Lösung vergleichen
> Build wirft eine Ausnahme. Für ein häufiges Rezept kann eine eigene Methode die Schritte in der richtigen Reihenfolge aufrufen. Diese koordinierende Rolle heißt Director.

---

**Verwandt** · [[Fluent Builder]] · [[Abstract Factory]]

[[Facade|← Facade]] · [[Roadmap|Lernpfad]] · [[Factory Method|Factory Method →]]
