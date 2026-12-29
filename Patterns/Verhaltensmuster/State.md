# State

[[Übersicht]] · Verhaltensmuster

> [!abstract] Verhalten vom aktuellen Zustand abhängig machen
> Ein Kontext delegiert an sein Zustandsobjekt. Ein Übergang ersetzt dieses Objekt und ändert damit die Reaktion auf weitere Aufrufe.

## Beispiel in C#

Wärme wirkt auf Eis anders als auf flüssiges Wasser. Im vereinfachten Modell wechselt Eis beim Erwärmen in den flüssigen Zustand.

```csharp
class Ice : IWaterState
{
    public void Heat(Water water) =>
        water.ChangeState(new Liquid());
}
```

## Worauf es ankommt

Lege fest, wer Übergänge auslösen darf. Für wenige einfache Fälle bleibt ein enum mit switch oft übersichtlicher.

---

**Verwandt** · [[Strategy]] · [[Memento]]
