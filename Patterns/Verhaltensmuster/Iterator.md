# Iterator

[[Übersicht]] · Verhaltensmuster

> [!abstract] Sammlungen schrittweise durchlaufen
> Ein Iterator kapselt die aktuelle Position. Aufrufer können Elemente lesen, ohne die interne Datenstruktur zu kennen.

## Beispiel in C#

Eine Bibliothek liefert nur verfügbare Bücher. yield return setzt die Ausführung beim nächsten Schritt hinter der letzten Rückgabe fort.

```csharp
public IEnumerable<Book> Available()
{
    foreach (var book in books)
        if (!book.IsBorrowed) yield return book;
}
```

## Worauf es ankommt

Die Abfrage läuft beim Durchlaufen. Für einen festen Stand der enthaltenen Elemente materialisierst du das Ergebnis mit ToList().

---

**Verwandt** · [[Composite]] · [[Visitor]]
