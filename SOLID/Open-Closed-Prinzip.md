# Open-Closed-Prinzip

[[Übersicht]] · [[Beschreibung|SOLID]] / Open/Closed Principle

> [!abstract] Neue Varianten mit wenig Änderung ergänzen
> Stabile Abläufe bleiben bestehen. Für die erwartete Art von Änderung gibt es eine klar definierte Erweiterungsmöglichkeit.

## Beispiel in C#

Ein Koch bereitet beliebige Gerichte über IMeal zu. Für Pasta ergänzt du eine Implementierung und registrierst sie in der Auswahl.

```csharp
interface IMeal { void Prepare(); }
class Cook
{
    public void Make(IMeal meal) => meal.Prepare();
}
```

## Worauf es ankommt

Wenn für jede Variante dieselben Fallunterscheidungen an mehreren Stellen wachsen, lohnt sich eine gemeinsame Abstraktion.

---

**Verwandt** · [[Strategy]] · [[Template Metdod|Template Method]]
