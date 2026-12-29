# Flyweight

[[Übersicht]] · Strukturmuster

> [!abstract] Gemeinsame Daten nur einmal speichern
> Viele Objekte teilen unveränderliche Daten. Individuelle Werte bleiben außerhalb des gemeinsamen Objekts.

## Beispiel in C#

Auf einer Karte teilen Häuser desselben Typs Modell und Textur. Jedes Haus behält seine eigenen Koordinaten.

```csharp
var type = types.GetOrAdd(key, k => LoadHouseType(k));
type.Draw(x, y);
```

## Worauf es ankommt

Der Schlüssel muss alle gemeinsamen Merkmale abdecken. Miss die Speicherersparnis, denn auch der Cache belegt Platz.

---

**Verwandt** · [[Singleton]] · [[Prototype]]
