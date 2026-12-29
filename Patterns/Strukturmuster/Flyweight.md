# Flyweight

[[Übersicht]] · Strukturmuster

> [!abstract] Gemeinsame Daten nur einmal speichern
> Viele Objekte teilen unveränderliche Daten. Individuelle Werte bleiben außerhalb des gemeinsamen Objekts.

## Ausgangsproblem und Lösung

Eine Stadtkarte zeigt sehr viele Häuser desselben Typs. Wenn jedes Haus seine eigene Kopie eines großen Modells hält, wächst der Speicherbedarf mit jeder weiteren Platzierung.

Das Modell trennt gemeinsam genutzte von individuellen Daten. Zum Haustyp gehören etwa Modell und Textur. Zur einzelnen Platzierung gehören die Koordinaten. Eine Fabrik sucht zuerst nach einem vorhandenen Typ und erzeugt ihn nur beim ersten Bedarf.

## Gemeinsame und individuelle Daten

Das Muster lohnt sich bei sehr vielen Objekten mit wenigen unterschiedlichen, speicherintensiven Bestandteilen. Die gemeinsam nutzbaren Daten heißen intrinsischer Zustand. Der jeweilige Aufruf liefert den extrinsischen Zustand, etwa die Position.

## Beispiel in C#

```csharp
var types = new Dictionary<string, HouseType>();
HouseType Get(string key)
{
    if (!types.TryGetValue(key, out var type))
        types[key] = type = new HouseType(key);
    return type;
}

var a = Get("Villa");
var b = Get("Villa");
Console.WriteLine(ReferenceEquals(a, b));
a.Draw(2);
b.Draw(8);

record HouseType(string Model)
{
    public void Draw(int x) => Console.WriteLine($"{Model} bei {x}");
}
```

> [!example] Ausgabe
> `True`
>
> `Villa bei 2`
>
> `Villa bei 8`

## Ablauf im Beispiel

1. Beim ersten Abruf fehlt Villa im Wörterbuch. Die Fabrik erzeugt den Typ und speichert ihn unter diesem Schlüssel.
2. Der zweite Abruf findet genau dasselbe Objekt. True bestätigt die gemeinsame Identität.
3. Die Position kommt erst beim Zeichnen hinzu. So kann dasselbe Modell an zwei Stellen erscheinen, ohne seine Daten zu ändern.

## Weitere Einsatzsituationen

### Textdarstellung

Tausende Buchstaben können dieselbe vorberechnete Zeichenform verwenden. Schriftart, Größe und Zeichen bestimmen den Schlüssel. Die Position auf der Seite bleibt pro Vorkommen individuell.

### Waldsimulation

Für 10.000 Bäume aus drei Arten genügen bei identischer Geometrie drei Modelle und 10.000 Platzierungen. Werden die Modelle ohnehin bereits gemeinsam genutzt, bringt eine weitere Fabrik kaum Ersparnis.

## Grenzen und Besonderheiten

Der Schlüssel muss alle gemeinsamen Merkmale abdecken. Eine Messung zeigt die tatsächliche Ersparnis, denn auch der Cache belegt Platz.

---

**Verwandt** · [[Singleton]] · [[Prototype]]
