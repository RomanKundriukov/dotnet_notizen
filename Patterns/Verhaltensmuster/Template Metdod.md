# Template Method

[[Übersicht]] · Verhaltensmuster

> [!abstract] Einen festen Ablauf mit variablen Schritten definieren
> Die Basisklasse legt die Reihenfolge fest. Unterklassen implementieren Pflichtschritte oder überschreiben optionale Schritte.

## Beispiel in C#

Eine Schule startet den Unterricht mit der Anwesenheitskontrolle. Wie unterrichtet wird, entscheidet der jeweilige Kurstyp.

```csharp
abstract class Course
{
    public void Start() { CheckAttendance(); Teach(); }
    protected virtual void CheckAttendance() { }
    protected abstract void Teach();
}
```

## Worauf es ankommt

Lass die Ablaufmethode selbst fest. Wenn der Algorithmus zur Laufzeit wechseln soll, ist eine injizierte Strategie flexibler.

---

**Verwandt** · [[Strategy]] · [[Factory Method]]
