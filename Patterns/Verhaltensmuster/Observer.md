# Observer

[[Übersicht]] · Verhaltensmuster

> [!abstract] Mehrere Empfänger benachrichtigen
> Ein Herausgeber meldet Änderungen an registrierte Empfänger. Jeder Empfänger entscheidet selbst, wie er reagiert.

## Beispiel in C#

Bank und Broker abonnieren Kursänderungen. Die Börse veröffentlicht nur den neuen Kurs.

```csharp
public event Action<decimal>? PriceChanged;

public void Update(decimal price) => PriceChanged?.Invoke(price);
```

## Worauf es ankommt

Melde kurzlebige Abonnenten mit -= ab, wenn der Herausgeber länger lebt. Normale C#-Events rufen die Handler synchron auf.

---

**Verwandt** · [[Mediator]] · [[Command]]
