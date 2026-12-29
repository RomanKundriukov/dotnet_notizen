# Command

[[Übersicht]] · Verhaltensmuster

> [!abstract] Aktionen als Objekte speichern
> Ein Command bündelt eine Aktion mit dem Empfänger und den nötigen Parametern. Der Auslöser muss die Details nicht kennen.

## Beispiel in C#

Eine Fernbedienung speichert pro Taste einen Befehl. Die gleiche Taste kann später ein anderes Gerät steuern.

```csharp
class TurnOn(TV tv) : ICommand
{
    public void Execute() => tv.On();
}
```

## Worauf es ankommt

Für Undo brauchst du eine zuverlässige Gegenoperation oder den vorherigen Zustand. Für einen einfachen Rückruf genügt oft Action.

---

**Verwandt** · [[Memento]] · [[Strategy]]
