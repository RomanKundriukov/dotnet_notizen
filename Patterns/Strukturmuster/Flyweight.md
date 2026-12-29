# Flyweight

[[Roadmap]] · Lektion 23 von 23 · Strukturmuster

> [!abstract] Gemeinsame Daten nur einmal speichern
> Viele Objekte teilen unveränderliche Daten. Individuelle Werte bleiben außerhalb des gemeinsamen Objekts.

## Welche Daten müssen wirklich pro Haus gespeichert werden?

Eine Stadtkarte zeigt sehr viele Häuser desselben Typs. Wenn jedes Haus seine eigene Kopie eines großen Modells hält, wächst der Speicherbedarf mit jeder weiteren Platzierung.

Trenne gemeinsame Daten von individuellen Daten. Zum Haustyp gehören etwa Modell und Textur. Zur einzelnen Platzierung gehören die Koordinaten. Eine Fabrik sucht zuerst nach einem vorhandenen Typ und erzeugt ihn nur beim ersten Bedarf.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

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

> [!example]- Ausgabe anzeigen
> `True`
>
> `Villa bei 2`
>
> `Villa bei 8`

## Schritt für Schritt

1. Beim ersten Abruf fehlt Villa im Wörterbuch. Die Fabrik erzeugt den Typ und speichert ihn unter diesem Schlüssel.
2. Der zweite Abruf findet genau dasselbe Objekt. True bestätigt die gemeinsame Identität.
3. Die Position kommt erst beim Zeichnen hinzu. So kann dasselbe Modell an zwei Stellen erscheinen, ohne seine Daten zu ändern.

## Worauf es ankommt

Der Schlüssel muss alle gemeinsamen Merkmale abdecken. Miss die Speicherersparnis, denn auch der Cache belegt Platz.

## Mini-Aufgabe

Ein Haus erhält ein rotes Dach. Darfst du die Farbe am gemeinsam genutzten Typ ändern?

> [!success]- Lösung vergleichen
> Sonst würden alle Nutzer dieses Typs die Änderung sehen. Übergib die Farbe separat oder nutze einen eigenen unveränderlichen Typ mit Modell und Farbe als Schlüssel.

---

**Verwandt** · [[Singleton]] · [[Prototype]]

[[Bridge|← Bridge]] · [[Roadmap|Lernpfad]] · [[Roadmap#Abschlussprojekt|Abschlussprojekt →]]
