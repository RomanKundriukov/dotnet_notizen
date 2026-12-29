# Singleton

[[Roadmap]] · Lektion 12 von 23 · Erzeugungsmuster

> [!abstract] Eine Instanz gemeinsam nutzen
> Ein Singleton kontrolliert seine Erzeugung und stellt einen gemeinsamen Zugriffspunkt bereit.

## Wer sorgt dafür, dass es nur eine gemeinsame Instanz gibt?

Zwei Stellen lesen dieselbe Konfiguration ein und halten eigene Kopien. Soll jede Stelle denselben Stand sehen, braucht die Anwendung einen klaren Ort, der die gemeinsame Instanz verwaltet.

Ein klassischer Singleton verschließt den Konstruktor für Aufrufer. Der Typ selbst erzeugt die Instanz und bietet sie über eine statische Eigenschaft an. Statisch bedeutet, dass die Eigenschaft zum Typ gehört.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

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

> [!example]- Ausgabe anzeigen
> `Erzeugt`
>
> `True`

## Schritt für Schritt

1. Die Initialisierung der statischen Eigenschaft ruft den privaten Konstruktor einmal auf.
2. Beide Variablen erhalten eine Referenz auf das gespeicherte Objekt.
3. ReferenceEquals vergleicht die Identität. Auch zwei Objekte mit identischen Werten könnten diesen Test nicht bestehen.

## Worauf es ankommt

Die Initialisierung ist threadsicher. Änderungen am gemeinsamen Zustand brauchen eigenen Schutz. Für austauschbare Dienste eignet sich oft eine Singleton-Registrierung im DI-Container.

## Mini-Aufgabe

Warum ist ein global veränderbares Singleton in Tests riskant?

> [!success]- Lösung vergleichen
> Ein Test kann Einstellungen hinterlassen, die der nächste Test ungewollt übernimmt. Wenn nur eine gemeinsame Lebensdauer nötig ist, erstelle das Objekt beim Programmstart und übergib es explizit.

---

**Verwandt** · [[Dependency-Inversion-Prinzip]] · [[Flyweight]]

[[Prototype|← Prototype]] · [[Roadmap|Lernpfad]] · [[Command|Command →]]
