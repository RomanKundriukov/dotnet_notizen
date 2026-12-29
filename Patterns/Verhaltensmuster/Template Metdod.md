# Template Method

[[Roadmap]] · Lektion 2 von 23 · Verhaltensmuster

> [!abstract] Einen festen Ablauf mit variablen Schritten definieren
> Die Basisklasse legt die Reihenfolge fest. Unterklassen implementieren Pflichtschritte oder überschreiben optionale Schritte.

## Welche Teile eines Ablaufs dürfen sich ändern?

Zwei Kurse beginnen mit der Anwesenheitskontrolle und enden mit Feedback. Wenn jeder Kurs die drei Schritte selbst aufruft, kann einer die Kontrolle vergessen oder Feedback zu früh einholen.

Die Basisklasse beschreibt den Ablauf genau einmal. Eine abstrakte Methode markiert eine Lücke, die jeder konkrete Kurs füllen muss. Die öffentliche Methode Start ist die Schablone, auf Englisch „Template“.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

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

> [!example]- Ausgabe anzeigen
> `Anwesenheit prüfen`
>
> `C# üben`
>
> `Feedback`

## Schritt für Schritt

1. Start stammt aus Course und führt zuerst die gemeinsame Kontrolle aus.
2. Bei Teach springt die Ausführung in die überschreibende Methode von CodingCourse.
3. Nach der Rückkehr läuft Start in der Basisklasse weiter. So bleibt das Feedback für alle Kurse an derselben Stelle.

## Worauf es ankommt

Lass die Ablaufmethode selbst fest. Wenn der Algorithmus zur Laufzeit wechseln soll, ist eine injizierte Strategie flexibler.

## Mini-Aufgabe

Alle Kurse sollen vor dem Feedback eine Pause machen. Wo gehört die Änderung hin?

> [!success]- Lösung vergleichen
> Füge die Pause in Start direkt nach Teach ein. Nur wenn einzelne Kurse die Pause unterschiedlich gestalten sollen, braucht sie eine eigene überschreibbare Methode.

---

**Verwandt** · [[Strategy]] · [[Factory Method]]

[[Strategy|← Strategy]] · [[Roadmap|Lernpfad]] · [[State|State →]]
