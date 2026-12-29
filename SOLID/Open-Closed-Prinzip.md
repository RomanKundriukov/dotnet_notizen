# Open-Closed-Prinzip

[[Übersicht]] · [[Beschreibung|SOLID]] / Open/Closed Principle

> [!abstract] Neue Varianten mit wenig Änderung ergänzen
> Stabile Abläufe bleiben bestehen. Für die erwartete Art von Änderung gibt es eine klar definierte Erweiterungsmöglichkeit.

## Erweiterbare Stellen im Programm

Das Open/Closed Principle (OCP) richtet sich auf eine konkrete Art von Änderung. Wenn jeder neue Tarif dieselben drei Methoden verändert, kann eine gemeinsame Tarif-Schnittstelle die Berechnung isolieren. Der stabile Ablauf bleibt unverändert. Die Auswahl der verfügbaren Varianten muss weiterhin gepflegt werden.

## C#-Ausschnitt

Ein Koch bereitet beliebige Gerichte über IMeal zu. Für Pasta genügt eine weitere Implementierung samt Registrierung in der Auswahl.

```csharp
interface IMeal { void Prepare(); }
class Cook
{
    public void Make(IMeal meal) => meal.Prepare();
}
```

## Weitere Einsatzsituationen

### Dateiexport

Ein Exportdienst wählt anhand der Dateiendung einen registrierten Exporter. Für ein neues Format kommen Implementierung und Registrierung hinzu. Die gemeinsame Fortschrittsanzeige bleibt unverändert.

### Rabattberechnung

Ein zusätzlicher Mengenrabatt implementiert eine vorhandene Preisregel. Ob Rabatte kombiniert werden dürfen und in welcher Reihenfolge, bleibt eine separate Geschäftsentscheidung. Ändert sich diese Regel, darf sich auch die Koordination ändern.

## Grenzen und Besonderheiten

Wenn für jede Variante dieselben Fallunterscheidungen an mehreren Stellen wachsen, lohnt sich eine gemeinsame Abstraktion.

---

**Verwandt** · [[Strategy]] · [[Template Metdod|Template Method]]
