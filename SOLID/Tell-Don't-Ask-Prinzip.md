# Tell-Don't-Ask-Prinzip

[[Übersicht]] · Entwurfsprinzipien

> [!abstract] Entscheidungen bei den zugehörigen Daten lassen
> Gib einem Objekt einen fachlichen Auftrag. Es kennt seinen Zustand und kann selbst prüfen, ob die Aktion zulässig ist.

## Beispiel in C#

Der Aufrufer müsste Weckzeit und Aktivierung auslesen, um den Alarm auszulösen. Der Wecker kann diese Regel selbst anwenden.

```csharp
public void Tick(DateTime now)
{
    if (!enabled) return;
    if (now < alarmTime) return;
    enabled = false;
    Ring();
}
```

## Worauf es ankommt

Lesende Abfragen für Berichte und Anzeigen bleiben sinnvoll. Ein Warnsignal ist dieselbe Entscheidungslogik an mehreren Aufrufstellen.

---

**Verwandt** · [[State]] · [[Prinzip der einzigen Verantwortlichkeit]]
