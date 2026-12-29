# Strategy

[[Übersicht]] · Verhaltensmuster

> [!abstract] Einen Algorithmus austauschen
> Ein Objekt delegiert eine Aufgabe an eine austauschbare Strategie. Der Aufrufer wählt die passende Variante.

## Ausgangsproblem und Lösung

Die Methode Drive prüft bei jeder Fahrt, ob das Auto mit Benzin oder Strom fährt. Später kommt Wasserstoff hinzu. Sobald auch Anfahren und Beschleunigen dieselbe Unterscheidung brauchen, sind Änderungen an mehreren Stellen nötig.

Das Fahrverhalten wird in ein eigenes Objekt ausgelagert. Das Auto kennt nur den Vertrag IMovement. Eine Klasse, die diesen Vertrag erfüllt, heißt hier Strategie. Das Auto erhält sie im Konstruktor. Sie lässt sich unabhängig vom Auto testen.

## Austauschbare Berechnungen und Verfahren

Strategy eignet sich, wenn mehrere Verfahren dieselbe Aufgabe erfüllen und die Auswahl unabhängig vom restlichen Ablauf erfolgt. Der gemeinsame Vertrag legt Eingaben und Ergebnis fest. Eine neue Variante verändert dann nur die Implementierung und die Stelle der Auswahl.

## Beispiel in C#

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

> [!example] Ausgabe
> `Strom`
>
> `Benzin`

## Ablauf im Beispiel

1. Der erste Aufrufer wählt Electric und übergibt das Objekt an Car.
2. Drive ruft Move auf. Zur Laufzeit landet der Aufruf bei Electric, obwohl Car nur IMovement kennt.
3. Beim zweiten Auto läuft dieselbe Methode Drive. Die andere Ausgabe entsteht ausschließlich durch das übergebene Objekt.

## Weitere Einsatzsituationen

### Versandkosten

Standardversand kostet 4 Euro, Expressversand 9 Euro und Abholung 0 Euro. Der Bestellprozess fragt die gewählte Strategie nach dem Betrag. Neue gewichtsabhängige Tarife lassen sich getrennt von der Bestellsumme testen.

### Routenplanung

Eine Strategie minimiert Fahrzeit, eine andere die Entfernung. Beide erhalten Start und Ziel und liefern eine Route. Die Kartenansicht kann das Ergebnis auf dieselbe Weise darstellen.

## Grenzen und Besonderheiten

Für eine einzelne Berechnung genügt häufig ein Func. Eine eigene Schnittstelle lohnt sich bei mehreren zusammengehörigen Operationen.

---

**Verwandt** · [[State]] · [[Template Metdod|Template Method]]
