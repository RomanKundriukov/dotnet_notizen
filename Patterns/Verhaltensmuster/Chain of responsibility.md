# Chain of Responsibility

[[Übersicht]] · Verhaltensmuster

> [!abstract] Anfragen gezielt weiterreichen
> Jede Station bearbeitet die Anfrage, reicht sie weiter oder beendet die Kette.

## Beispiel in C#

Im Support beantwortet die erste zuständige Stelle das Ticket. Kommt niemand infrage, geht es an die zentrale Warteschlange.

```csharp
foreach (var handler in handlers)
    if (handler.TryHandle(ticket)) return;

queue.Enqueue(ticket);
```

## Worauf es ankommt

Die Reihenfolge bestimmt, wer zuerst entscheiden darf. Bei einer Prüfkette laufen dagegen oft alle Schritte bis zum ersten Fehler.

---

**Verwandt** · [[Command]] · [[Decorator]]
