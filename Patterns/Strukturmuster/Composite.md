# Composite

[[Übersicht]] · Strukturmuster

> [!abstract] Einzelobjekte und Gruppen gleich behandeln
> Blätter und Gruppen teilen eine Schnittstelle. Gruppen wenden die Operation rekursiv auf ihre Kinder an.

## Beispiel in C#

Eine Datei liefert ihre eigene Größe. Ein Ordner summiert die Größen aller Einträge, auch der Unterordner.

```csharp
interface IEntry { long Size { get; } }
class Folder(IEnumerable<IEntry> entries) : IEntry
{
    public long Size => entries.Sum(e => e.Size);
}
```

## Worauf es ankommt

Halte die Struktur frei von Zyklen. Methoden zum Hinzufügen von Kindern gehören nur auf Gruppen, wenn Blätter sie nicht unterstützen.

---

**Verwandt** · [[Iterator]] · [[Visitor]]
