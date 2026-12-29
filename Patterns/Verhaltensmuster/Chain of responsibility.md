# Chain of Responsibility

[[Roadmap]] · Lektion 17 von 23 · Verhaltensmuster

> [!abstract] Anfragen gezielt weiterreichen
> Jede Station bearbeitet die Anfrage, reicht sie weiter oder beendet die Kette.

## Welche Station übernimmt eine Anfrage?

Der Support erhält einfache und schwierige Tickets. Eine große Methode prüft zunächst Standardfragen, dann technische Fälle und schließlich Eskalationen. Jede neue Zuständigkeit verändert diesen zentralen Block.

Baue eine geordnete Kette aus einzelnen Bearbeitern. Jeder beantwortet dieselbe Frage. „Kann ich diesen Fall übernehmen?“ Hier beendet die erste Zusage die Suche. Eine Schleife übernimmt die Weiterleitung.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

```csharp
IHandler[] chain = [new Support("Basis", 1), new Support("Profi", 3)];
foreach (var handler in chain)
{
    if (handler.TryHandle(2)) return;
}
Console.WriteLine("Eskalation");

interface IHandler { bool TryHandle(int level); }
class Support(string name, int limit) : IHandler
{
    public bool TryHandle(int level)
    {
        if (level > limit) return false;
        Console.WriteLine(name);
        return true;
    }
}
```

> [!example]- Ausgabe anzeigen
> `Profi`

## Schritt für Schritt

1. Das Ticket hat Stufe 2. Basis akzeptiert höchstens 1 und gibt false zurück.
2. Die Schleife fragt Profi. Dort liegt 2 innerhalb des Limits 3, deshalb erscheint Profi.
3. Das zurückgegebene true führt zum Verlassen des Programms. Die Eskalation wird übersprungen.

## Worauf es ankommt

Die Reihenfolge bestimmt, wer zuerst entscheiden darf. Bei einer Prüfkette laufen dagegen oft alle Schritte bis zum ersten Fehler.

## Mini-Aufgabe

Welche Ausgabe hat Stufe 4? Was passiert bei Stufe 1, wenn Profi zuerst kommt?

> [!success]- Lösung vergleichen
> Stufe 4 erreicht die Eskalation. Bei umgekehrter Reihenfolge übernimmt Profi auch Stufe 1. Deshalb ist die Reihenfolge Teil der Entscheidungsregel.

---

**Verwandt** · [[Command]] · [[Decorator]]

[[Mediator|← Mediator]] · [[Roadmap|Lernpfad]] · [[Composite|Composite →]]
