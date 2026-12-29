# Singleton

[[Übersicht]] · Erzeugungsmuster

> [!abstract] Eine Instanz gemeinsam nutzen
> Ein Singleton kontrolliert seine Erzeugung und stellt einen gemeinsamen Zugriffspunkt bereit.

## Ausgangsproblem und Lösung

Zwei Stellen lesen dieselbe Konfiguration ein und halten eigene Kopien. Soll jede Stelle denselben Stand sehen, braucht die Anwendung einen klaren Ort, der die gemeinsame Instanz verwaltet.

Ein klassischer Singleton verschließt den Konstruktor für Aufrufer. Der Typ selbst erzeugt die Instanz und bietet sie über eine statische Eigenschaft an. Statisch bedeutet, dass die Eigenschaft zum Typ gehört.

## Lebensdauer und gemeinsame Identität

Eine gemeinsame Instanz ist sinnvoll, wenn alle Beteiligten denselben Zustand sehen müssen und dessen Lebensdauer klar begrenzt ist. Ein Singleton im Prozess koordiniert keine getrennten Prozesse oder Server. Diese Grenze ist bei verteilten Anwendungen entscheidend.

## Beispiel in C#

```csharp
var a = AppSettings.Instance;
var b = AppSettings.Instance;
Console.WriteLine(ReferenceEquals(a, b));

sealed class AppSettings
{
    private AppSettings() => Console.WriteLine("Erzeugt");
    public static AppSettings Instance { get; } = new();
}
```

> [!example] Ausgabe
> `Erzeugt`
>
> `True`

## Ablauf im Beispiel

1. Die Initialisierung der statischen Eigenschaft ruft den privaten Konstruktor einmal auf.
2. Beide Variablen erhalten eine Referenz auf das gespeicherte Objekt.
3. ReferenceEquals vergleicht die Identität. Auch zwei Objekte mit identischen Werten könnten diesen Test nicht bestehen.

## Weitere Einsatzsituationen

### Messwerte

Alle Komponenten eines Prozesses melden Zählerstände an dieselbe Sammlung. Die gemeinsame Instanz verhindert getrennte Zählerlisten. Gleichzeitige Aktualisierungen benötigen dennoch sichere Zähleroperationen.

### Konfiguration

Eine Anwendung liest beim Start unveränderliche Einstellungen ein. Eine gemeinsam übergebene Instanz erfüllt denselben Zweck wie globaler Zugriff und erlaubt unterschiedliche Konfigurationen in parallelen Tests.

## Grenzen und Besonderheiten

Die Initialisierung ist threadsicher. Änderungen am gemeinsamen Zustand brauchen eigenen Schutz. Für austauschbare Dienste eignet sich oft eine Singleton-Registrierung im DI-Container.

---

**Verwandt** · [[Dependency-Inversion-Prinzip]] · [[Flyweight]]
