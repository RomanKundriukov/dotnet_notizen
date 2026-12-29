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

## Vererbung und gemeinsame Fähigkeiten

Eine abstrakte Klasse kann gemeinsame Felder initialisieren und Regeln für eine ganze Familie durchsetzen. Ein Interface eignet sich für einen Vertrag, den auch fachlich unabhängige Typen erfüllen. Die Wahl hängt davon ab, ob gemeinsamer Zustand oder eine einheitlich aufrufbare Fähigkeit benötigt wird.

## C#-Ausschnitt

Auto und Bus teilen die Fahrzeugbasis. Ein Elektrobus und eine Straßenbahn können zusätzlich denselben Ladevertrag erfüllen.

```csharp
interface IChargeable { void Charge(); }
abstract class Vehicle
{
    public int Speed { get; protected set; }
    public abstract void Move();
}
```

## Weitere Einsatzsituationen

### Dokumente

Rechnung und Lieferschein teilen Nummer, Erstellungsdatum und Prüfungen einer abstrakten Dokumentklasse. Ein Exportvertrag kann zusätzlich von einem Diagramm erfüllt werden, obwohl es keine Dokumentnummer besitzt.

### Datenquellen

Datei und Webdienst können denselben Lesevertrag anbieten. Ein Aufrufer verarbeitet nur die gelesenen Daten. Falls beide eine Protokollierung benötigen, kann ein gemeinsamer Dienst diese Aufgabe übernehmen, ohne beide Klassen in eine Vererbungshierarchie zu zwingen.

## Grenzen und Besonderheiten

Beides lässt sich kombinieren. Ein Elektrobus kann von Vehicle erben und IChargeable implementieren. Eine gemeinsame Methode allein rechtfertigt selten eine Klassenhierarchie.

---

**Verwandt** · [[Interface-Segregation-Prinzip]] · [[Template Metdod|Template Method]]
