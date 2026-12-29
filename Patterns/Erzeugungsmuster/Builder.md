# Builder

[[Übersicht]] · Erzeugungsmuster

> [!abstract] Komplexe Objekte schrittweise aufbauen
> Ein Builder sammelt die Bausteine eines Objekts. Erst `Build()` liefert das fertige Ergebnis.

## Ausgangsproblem und Lösung

Ein Aufruf wie Bread(500, 320, true, false) verrät wenig über die Zutaten. Bei optionalen Angaben und Regeln zwischen den Werten kann leicht ein ungültiges Brot entstehen.

Der Builder ist ein vorläufiger Arbeitsbereich. Er sammelt die Zutaten und prüft sie gemeinsam, bevor er ein fertiges Objekt liefert. Das Brot selbst muss dadurch nie einen halbfertigen Zustand zeigen.

## Schrittweiser Aufbau mit gemeinsamen Regeln

Ein Builder hilft, wenn Werte aus mehreren Quellen eintreffen oder voneinander abhängen. Er trennt den veränderlichen Zwischenstand vom fertigen Ergebnis. Dadurch gibt es einen eindeutigen Zeitpunkt für die abschließende Prüfung.

## Beispiel in C#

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

> [!example] Ausgabe
> `820`

## Ablauf im Beispiel

1. Die beiden Add-Methoden sammeln Grammangaben. Bis hierhin existiert nur der Builder.
2. Build prüft beide Mengen und erzeugt aus den Zahlen ein neues Bread.
3. Das Brot enthält 500 und 320 Gramm. Weitere Änderungen am Builder ändern dieses Brot nicht.

## Weitere Einsatzsituationen

### Suchanfrage

Filter, Sortierung und Seitenzahl stammen aus verschiedenen Eingabefeldern. Beim Erstellen prüft der Builder, ob die Seitengröße positiv ist und ob die Sortierspalte zulässig ist.

### Reiseangebot

Flug, Unterkunft und Transfer werden getrennt ausgewählt. Erst beim Abschluss lässt sich prüfen, ob der Transfer in den Reisezeitraum fällt. Ein gespeicherter Standardablauf kann häufige Kombinationen wiederverwenden.

## Grenzen und Besonderheiten

Bei wenigen klaren Parametern reicht meist ein Konstruktor. Hier sind die zwei Zutaten absichtlich einfach gehalten. Weil der Record öffentlich erzeugt werden kann, gilt die Prüfung nur für den Weg über den Builder.

---

**Verwandt** · [[Fluent Builder]] · [[Abstract Factory]]
