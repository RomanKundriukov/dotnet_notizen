# Strategy

[[Übersicht]] · Verhaltensmuster

> [!abstract] Einen Algorithmus austauschen
> Ein Objekt delegiert eine Aufgabe an eine austauschbare Strategie. Der Aufrufer wählt die passende Variante.

## Beispiel in C#

Ein Fahrzeug nutzt je nach Antrieb eine andere Bewegungsstrategie. Der Ablauf der Fahrt bleibt gleich.

```csharp
class Car(IMovement movement)
{
    public void Drive() => movement.Move();
}
```

## Worauf es ankommt

Für eine einzelne Berechnung genügt häufig ein Func. Eine eigene Schnittstelle lohnt sich bei mehreren zusammengehörigen Operationen.

---

**Verwandt** · [[State]] · [[Template Metdod|Template Method]]
