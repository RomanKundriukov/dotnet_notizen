# Template Method

[[Übersicht]] · Verhaltensmuster

> [!abstract] Einen festen Ablauf mit variablen Schritten definieren
> Die Basisklasse legt die Reihenfolge fest. Unterklassen implementieren Pflichtschritte oder überschreiben optionale Schritte.

## Ausgangsproblem und Lösung

Zwei Kurse beginnen mit der Anwesenheitskontrolle und enden mit Feedback. Wenn jeder Kurs die drei Schritte selbst aufruft, kann einer die Kontrolle vergessen oder Feedback zu früh einholen.

Die Basisklasse beschreibt den Ablauf genau einmal. Eine abstrakte Methode markiert eine Lücke, die jeder konkrete Kurs füllen muss. Die öffentliche Methode Start ist die Schablone, auf Englisch „Template“.

## Stabile Abläufe mit variablen Schritten

Eine Schablonenmethode eignet sich, wenn mehrere verwandte Klassen eine feste Reihenfolge teilen. Ein abstrakter Schritt ist verpflichtend. Ein virtueller Schritt mit Standardverhalten kann bei Bedarf überschrieben werden. Ein solcher optionaler Erweiterungspunkt heißt Hook.

## Beispiel in C#

```csharp
new CodingCourse().Start();

abstract class Course
{
    public void Start()
    {
        Console.WriteLine("Anwesenheit prüfen");
        Teach();
        Console.WriteLine("Feedback");
    }
    protected abstract void Teach();
}
class CodingCourse : Course
{
    protected override void Teach() =>
        Console.WriteLine("C# üben");
}
```

> [!example] Ausgabe
> `Anwesenheit prüfen`
>
> `C# üben`
>
> `Feedback`

## Ablauf im Beispiel

1. Start stammt aus Course und führt zuerst die gemeinsame Kontrolle aus.
2. Bei Teach springt die Ausführung in die überschreibende Methode von CodingCourse.
3. Nach der Rückkehr läuft Start in der Basisklasse weiter. So bleibt das Feedback für alle Kurse an derselben Stelle.

## Weitere Einsatzsituationen

### Datenimport

Die Basisklasse öffnet die Quelle, liest Datensätze, prüft sie und speichert das Ergebnis. CSV und JSON benötigen unterschiedliche Leseschritte. Die gemeinsame Prüfung bleibt für beide Formate verbindlich.

### Berichtserstellung

Jeder Bericht erhält Kopf, Inhalt und Abschluss. Der Inhalt ist verpflichtend. Ein optionaler Anhang kann standardmäßig leer bleiben. So benötigt ein Kurzbericht keine eigene leere Methode.

## Grenzen und Besonderheiten

Eine nicht virtuelle Ablaufmethode schützt die gemeinsame Reihenfolge. Wenn der Algorithmus zur Laufzeit wechseln soll, ist eine injizierte Strategie flexibler.

---

**Verwandt** · [[Strategy]] · [[Factory Method]]
