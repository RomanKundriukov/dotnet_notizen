# Abstrakte Klassen vs. Interfaces in C#

[[Übersicht]] · Architektur und C#

> [!abstract] Gemeinsame Basis oder gemeinsame Fähigkeit wählen
> Eine abstrakte Klasse eignet sich für gemeinsamen Zustand und Verhalten verwandter Typen. Ein Interface beschreibt eine Fähigkeit, die unterschiedliche Typen anbieten können.

| Merkmal | Abstrakte Klasse | Interface |
| --- | --- | --- |
| Pro Klasse | Eine Basisklasse | Mehrere Interfaces |
| Instanzfelder | Ja | Nein |
| Konstruktor für Instanzen | Ja | Nein |
| Implementierung | Gemeinsamer Code, abstrakte und virtuelle Methoden | Verträge und optionale Standardimplementierungen |

## Beispiel in C#

Auto und Bus teilen die Fahrzeugbasis. Ein Elektrobus und eine Straßenbahn können zusätzlich denselben Ladevertrag erfüllen.

```csharp
interface IChargeable { void Charge(); }
abstract class Vehicle
{
    public int Speed { get; protected set; }
    public abstract void Move();
}
```

## Worauf es ankommt

Beides lässt sich kombinieren. Ein Elektrobus kann von Vehicle erben und IChargeable implementieren. Eine gemeinsame Methode allein rechtfertigt selten eine Klassenhierarchie.

---

**Verwandt** · [[Interface-Segregation-Prinzip]] · [[Template Metdod|Template Method]]
