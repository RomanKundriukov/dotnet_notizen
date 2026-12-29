# Chain of Responsibility

[[Übersicht]] · Verhaltensmuster

> [!abstract] Anfragen gezielt weiterreichen
> Jede Station bearbeitet die Anfrage, reicht sie weiter oder beendet die Kette.

## Ausgangsproblem und Lösung

Der Support erhält einfache und schwierige Tickets. Eine große Methode prüft zunächst Standardfragen, dann technische Fälle und schließlich Eskalationen. Jede neue Zuständigkeit verändert diesen zentralen Block.

Die einzelnen Bearbeiter bilden eine geordnete Kette. Jeder prüft seine Zuständigkeit. Hier beendet die erste Zusage die Suche. Eine Schleife übernimmt die Weiterleitung.

## Reihenfolge und Abbruchbedingungen

Eine Kette eignet sich, wenn mehrere unabhängige Stellen infrage kommen und sich ihre Reihenfolge ändern kann. Zwei Varianten sind verbreitet. Entweder übernimmt die erste passende Station die Anfrage, oder alle Stationen prüfen sie bis zum ersten Fehler.

## Beispiel in C#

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

> [!example] Ausgabe
> `Profi`

## Ablauf im Beispiel

1. Das Ticket hat Stufe 2. Basis akzeptiert höchstens 1 und gibt false zurück.
2. Die Schleife fragt Profi. Dort liegt 2 innerhalb des Limits 3, deshalb erscheint Profi.
3. Das zurückgegebene true führt zum Verlassen des Programms. Die Eskalation wird übersprungen.

## Weitere Einsatzsituationen

### Freigaben

Eine Teamleitung darf bis 500 Euro freigeben, die Bereichsleitung bis 5.000 Euro. Eine Rechnung über 800 Euro gelangt zur zweiten Stelle. Oberhalb beider Grenzen muss ein eindeutiger Eskalationsweg bestehen.

### Formularprüfung

Zuerst werden Pflichtfelder geprüft, danach das Format und zuletzt die Verfügbarkeit des Namens. Ein leeres Feld beendet die Kette vor der Datenbankabfrage. Für eine vollständige Fehlerliste wäre ein anderer Abbruchmodus nötig.

## Grenzen und Besonderheiten

Die Reihenfolge bestimmt, wer zuerst entscheiden darf. Bei einer Prüfkette laufen dagegen oft alle Schritte bis zum ersten Fehler.

---

**Verwandt** · [[Command]] · [[Decorator]]
