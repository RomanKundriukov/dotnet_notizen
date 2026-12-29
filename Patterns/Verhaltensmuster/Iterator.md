# Iterator

[[Roadmap]] · Lektion 19 von 23 · Verhaltensmuster

> [!abstract] Sammlungen schrittweise durchlaufen
> Ein Iterator kapselt die aktuelle Position. Aufrufer können Elemente lesen, ohne die interne Datenstruktur zu kennen.

## Wie erhältst du das nächste passende Buch?

Wer direkt auf die interne Bücherliste zugreift, muss wissen, wie sie gespeichert ist und wie man ausgeliehene Bücher überspringt. Mehrere Aufrufer würden denselben Filter wiederholen.

Ein Iterator merkt sich seine Position zwischen zwei Zugriffen. In C# kann der Compiler diesen Mechanismus aus yield return erzeugen. Der Aufrufer fragt nur nach dem nächsten Element und darf jederzeit abbrechen.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

```csharp
var library = new Library();
var available = library.Available();
Console.WriteLine("Suche");
foreach (var book in available)
{
    Console.WriteLine(book);
    break;
}

class Library
{
    public IEnumerable<string> Available()
    {
        foreach (var book in new[] { "A", "B", "C" })
        {
            Console.WriteLine($"Prüfe {book}");
            if (book != "A") yield return book;
        }
    }
}
```

> [!example]- Ausgabe anzeigen
> `Suche`
>
> `Prüfe A`
>
> `Prüfe B`
>
> `B`

## Schritt für Schritt

1. Available liefert zunächst eine durchlaufbare Folge. Der Methodenrumpf beginnt erst, wenn foreach das erste Element anfordert.
2. A gilt im Beispiel als ausgeliehen. B ist verfügbar. Bei yield return pausiert der Iterator und übergibt B.
3. Der Aufrufer bricht ab. Deshalb wird C nicht einmal geprüft. Diese verzögerte Auswertung spart hier Arbeit.

## Worauf es ankommt

Die Abfrage läuft beim Durchlaufen. Für einen festen Stand der enthaltenen Elemente materialisierst du das Ergebnis mit ToList().

## Mini-Aufgabe

Entferne break. Welche zwei Zeilen kommen hinzu?

> [!success]- Lösung vergleichen
> Prüfe C und danach C. Beim nächsten Abruf setzt der Iterator hinter dem letzten yield return fort.

---

**Verwandt** · [[Composite]] · [[Visitor]]

[[Composite|← Composite]] · [[Roadmap|Lernpfad]] · [[Visitor|Visitor →]]
