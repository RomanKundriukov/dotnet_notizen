# Composite

[[Roadmap]] · Lektion 18 von 23 · Strukturmuster

> [!abstract] Einzelobjekte und Gruppen gleich behandeln
> Blätter und Gruppen teilen eine Schnittstelle. Gruppen wenden die Operation rekursiv auf ihre Kinder an.

## Wie berechnest du die Größe eines ganzen Ordners?

Ein Ordner enthält Dateien und weitere Ordner. Wenn du jede Verschachtelung mit einer eigenen Schleife behandelst, müsstest du die maximale Tiefe schon beim Schreiben kennen.

Dateien und Ordner erhalten dieselbe Eigenschaft Size. Eine Datei kennt ihre Größe direkt. Ein Ordner fragt alle Kinder nach ihrer Größe und addiert die Antworten. Ruft ein Ordner dabei dieselbe Berechnung eines Unterordners auf, spricht man von Rekursion.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

```csharp
IEntry docs = new Folder(new FileEntry(3), new FileEntry(4));
IEntry root = new Folder(new FileEntry(2), docs);
Console.WriteLine(root.Size);

interface IEntry { int Size { get; } }
record FileEntry(int Size) : IEntry;
class Folder(params IEntry[] entries) : IEntry
{
    public int Size => entries.Sum(e => e.Size);
}
```

> [!example]- Ausgabe anzeigen
> `9`

## Schritt für Schritt

1. Der äußere Ordner fragt seine erste Datei und erhält 2.
2. Für das zweite Kind fragt er docs. Dieser Ordner addiert selbstständig 3 und 4. Bei Dateien endet der Abstieg, deshalb heißen sie Blätter.
3. Der äußere Ordner bekommt die fertige Antwort 7 und liefert 2 + 7 zurück.

## Worauf es ankommt

Halte die Struktur frei von Zyklen. Methoden zum Hinzufügen von Kindern gehören nur auf Gruppen, wenn Blätter sie nicht unterstützen.

## Mini-Aufgabe

Was liefert ein leerer Ordner? Was wäre gefährlich an einem Ordner, der sich selbst enthält?

> [!success]- Lösung vergleichen
> Sum liefert hier für eine leere Folge 0. Bei einem Zyklus könnte die Berechnung dagegen immer wieder denselben Ordner betreten und den Aufrufstapel überfüllen.

---

**Verwandt** · [[Iterator]] · [[Visitor]]

[[Chain of responsibility|← Chain of Responsibility]] · [[Roadmap|Lernpfad]] · [[Iterator|Iterator →]]
