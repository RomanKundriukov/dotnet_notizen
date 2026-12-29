# Composite

[[Übersicht]] · Strukturmuster

> [!abstract] Einzelobjekte und Gruppen gleich behandeln
> Blätter und Gruppen teilen eine Schnittstelle. Gruppen wenden die Operation rekursiv auf ihre Kinder an.

## Ausgangsproblem und Lösung

Ein Ordner enthält Dateien und weitere Ordner. Eine eigene Schleife pro Ebene setzt voraus, dass die maximale Tiefe bereits beim Schreiben des Codes feststeht.

Dateien und Ordner erhalten dieselbe Eigenschaft Size. Eine Datei kennt ihre Größe direkt. Ein Ordner fragt alle Kinder nach ihrer Größe und addiert die Antworten. Ruft ein Ordner dabei dieselbe Berechnung eines Unterordners auf, spricht man von Rekursion.

## Rekursive Teil-Ganzes-Strukturen

Composite passt, wenn eine Operation für ein einzelnes Element und für eine Gruppe fachlich dasselbe bedeutet. Die Gruppe legt fest, wie sie Teilergebnisse kombiniert. Bei mehrfach referenzierten Elementen muss geklärt sein, ob jede Referenz oder jedes Objekt nur einmal zählt.

## Beispiel in C#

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

> [!example] Ausgabe
> `9`

## Ablauf im Beispiel

1. Der äußere Ordner fragt seine erste Datei und erhält 2.
2. Für das zweite Kind fragt er docs. Dieser Ordner addiert selbstständig 3 und 4. Bei Dateien endet der Abstieg, deshalb heißen sie Blätter.
3. Der äußere Ordner bekommt die fertige Antwort 7 und liefert 2 + 7 zurück.

## Weitere Einsatzsituationen

### Warenpakete

Ein Set enthält zwei Artikel zu je 5 Euro und ein Unterpaket zu 12 Euro. Die Preisberechnung ergibt 22 Euro. Ein Paketnachlass kann anschließend genau auf dieser Gruppenebene angewendet werden.

### Benutzeroberfläche

Ein Fenster enthält Container, die weitere Container und einzelne Steuerelemente enthalten. Ein Aufruf zum Zeichnen erreicht über die Container alle sichtbaren Elemente. Schaltflächen bilden die Blätter.

## Grenzen und Besonderheiten

Zyklen können zu endloser Rekursion führen. Methoden zum Hinzufügen von Kindern gehören nur auf Gruppen, wenn Blätter sie nicht unterstützen.

---

**Verwandt** · [[Iterator]] · [[Visitor]]
