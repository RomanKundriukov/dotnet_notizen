# Strategy

[[Roadmap]] · Lektion 1 von 23 · Verhaltensmuster

> [!abstract] Einen Algorithmus austauschen
> Ein Objekt delegiert eine Aufgabe an eine austauschbare Strategie. Der Aufrufer wählt die passende Variante.

## Wer entscheidet, wie das Auto fährt?

Stell dir vor, Drive prüft bei jeder Fahrt, ob das Auto mit Benzin oder Strom fährt. Später kommt Wasserstoff hinzu. Sobald auch Anfahren und Beschleunigen dieselbe Unterscheidung brauchen, musst du mehrere Stellen gleichzeitig ändern.

Trenne die Aufgabe „fahren“ von der Entscheidung „welchen Antrieb benutzen“. Das Auto kennt nur den Vertrag IMovement. Eine Klasse, die diesen Vertrag erfüllt, heißt hier Strategie. Du übergibst sie beim Erzeugen des Autos und kannst sie auch unabhängig vom Auto testen.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

```csharp
new Car(new Electric()).Drive();
new Car(new Petrol()).Drive();

interface IMovement { void Move(); }
class Electric : IMovement
{
    public void Move() => Console.WriteLine("Strom");
}
class Petrol : IMovement
{
    public void Move() => Console.WriteLine("Benzin");
}
class Car(IMovement motor)
{
    public void Drive() => motor.Move();
}
```

> [!example]- Ausgabe anzeigen
> `Strom`
>
> `Benzin`

## Schritt für Schritt

1. Der erste Aufrufer wählt Electric und übergibt das Objekt an Car.
2. Drive ruft Move auf. Zur Laufzeit landet der Aufruf bei Electric, obwohl Car nur IMovement kennt.
3. Beim zweiten Auto läuft dieselbe Methode Drive. Die andere Ausgabe entsteht ausschließlich durch das übergebene Objekt.

## Worauf es ankommt

Für eine einzelne Berechnung genügt häufig ein Func. Eine eigene Schnittstelle lohnt sich bei mehreren zusammengehörigen Operationen.

## Mini-Aufgabe

Ergänze einen Wasserstoffantrieb. Welche vorhandene Klasse musst du ändern?

> [!success]- Lösung vergleichen
> Keine. Implementiere IMovement in Hydrogen und erzeuge ein Auto mit new Car(new Hydrogen()). Die Auswahl findet dort statt, wo du das Auto zusammenstellst.

---

**Verwandt** · [[State]] · [[Template Metdod|Template Method]]

[[Roadmap|← Einstieg]] · [[Roadmap|Lernpfad]] · [[Template Metdod|Template Method →]]
