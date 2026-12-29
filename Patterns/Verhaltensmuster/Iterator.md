# Iterator

[[Übersicht]] · Verhaltensmuster

> [!abstract] Sammlungen schrittweise durchlaufen
> Ein Iterator kapselt die aktuelle Position. Aufrufer können Elemente lesen, ohne die interne Datenstruktur zu kennen.

## Ausgangsproblem und Lösung

Wer direkt auf die interne Bücherliste zugreift, muss wissen, wie sie gespeichert ist und wie man ausgeliehene Bücher überspringt. Mehrere Aufrufer würden denselben Filter wiederholen.

Ein Iterator merkt sich seine Position zwischen zwei Zugriffen. In C# kann der Compiler diesen Mechanismus aus yield return erzeugen. Der Aufrufer fragt nur nach dem nächsten Element und darf jederzeit abbrechen.

## Durchlauf ohne Kenntnis der Speicherung

Ein Iterator eignet sich für große oder schrittweise verfügbare Datenmengen. In C# beschreibt `IEnumerable<T>` eine durchlaufbare Folge. Der zugehörige `IEnumerator<T>` verwaltet die Position eines konkreten Durchlaufs. Verschiedene Durchläufe können dadurch eigene Positionen besitzen.

## Beispiel in C#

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

> [!example] Ausgabe
> `Suche`
>
> `Prüfe A`
>
> `Prüfe B`
>
> `B`

## Ablauf im Beispiel

1. Available liefert zunächst eine durchlaufbare Folge. Der Methodenrumpf beginnt erst, wenn foreach das erste Element anfordert.
2. A gilt im Beispiel als ausgeliehen. B ist verfügbar. Bei yield return pausiert der Iterator und übergibt B.
3. Der Aufrufer bricht ab. Deshalb wird C nicht einmal geprüft. Diese verzögerte Auswertung spart hier Arbeit.

## Weitere Einsatzsituationen

### Protokolldatei

Eine Folge liefert Zeilen nacheinander. Die Suche endet beim ersten Fehler, ohne den gesamten Inhalt als Liste aufzubauen. Der Vorteil entfällt, wenn die Datenquelle zuvor bereits vollständig eingelesen wurde.

### Seitennavigation

Ein Dienst liefert jeweils 100 Einträge. Ein Iterator kann die nächste Seite erst bei Bedarf laden. Ein zweiter Durchlauf kann neue Anfragen auslösen und inzwischen geänderte Daten sehen.

## Grenzen und Besonderheiten

Jeder neue Durchlauf kann die Abfrage erneut ausführen. `ToList()` hält die aktuell gelieferten Elemente in einer Liste fest. Veränderliche Objekte darin bleiben über Referenzen erreichbar.

---

**Verwandt** · [[Composite]] · [[Visitor]]
