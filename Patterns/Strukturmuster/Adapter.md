# Adapter

[[Übersicht]] · Strukturmuster

> [!abstract] Eine fremde Schnittstelle übersetzen
> Ein Adapter implementiert die erwartete Schnittstelle und übersetzt Aufrufe für eine vorhandene Komponente.

## Beispiel in C#

Deine Anwendung ruft Send auf. Der alte Dienst versteht nur Transmit und erwartet UTF-8-Bytes.

```csharp
class Adapter(LegacyService service) : ISender
{
    public void Send(string text) =>
        service.Transmit(Encoding.UTF8.GetBytes(text));
}
```

## Worauf es ankommt

Prüfe auch Einheiten, Fehler und Rückgabewerte. Ein passender Methodenname allein garantiert kein passendes Verhalten.

---

**Verwandt** · [[Facade]] · [[Decorator]]
