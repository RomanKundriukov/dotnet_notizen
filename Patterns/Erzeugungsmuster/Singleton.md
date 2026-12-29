# Singleton

[[Übersicht]] · Erzeugungsmuster

> [!abstract] Eine Instanz gemeinsam nutzen
> Ein Singleton kontrolliert seine Erzeugung und stellt einen gemeinsamen Zugriffspunkt bereit.

## Beispiel in C#

Alle Aufrufer sollen dieselben Anwendungseinstellungen lesen. Die statische Initialisierung übernimmt die einmalige Erzeugung pro geladenem Typ.

```csharp
sealed class AppSettings
{
    private AppSettings() { }
    public static AppSettings Instance { get; } = new();
}
```

## Worauf es ankommt

Die Initialisierung ist threadsicher. Änderungen am gemeinsamen Zustand brauchen eigenen Schutz. Für austauschbare Dienste eignet sich oft eine Singleton-Registrierung im DI-Container.

---

**Verwandt** · [[Dependency-Inversion-Prinzip]] · [[Flyweight]]
