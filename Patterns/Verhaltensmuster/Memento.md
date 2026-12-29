# Memento

[[Übersicht]] · Verhaltensmuster

> [!abstract] Einen früheren Zustand wiederherstellen
> Ein Objekt erstellt selbst einen Schnappschuss seines Zustands. Eine externe Historie verwaltet die Schnappschüsse.

## Beispiel in C#

Vor einem Spielzug sicherst du den Helden. Beim Rückgängigmachen stellt der Held seine Werte aus dem letzten Eintrag wieder her.

```csharp
history.Push(hero.Save());
hero.Move();
if (history.TryPop(out var snapshot))
    hero.Restore(snapshot);
```

## Worauf es ankommt

Eine Referenz auf eine veränderliche Inventarliste würde spätere Änderungen übernehmen. Sichere unabhängige Werte und begrenze die Historie.

---

**Verwandt** · [[Command]] · [[Prototype]]
