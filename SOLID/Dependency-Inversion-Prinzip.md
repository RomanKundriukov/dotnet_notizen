# Dependency-Inversion-Prinzip

[[Übersicht]] · [[Beschreibung|SOLID]] / Dependency Inversion Principle

> [!abstract] Fachlogik von Technik entkoppeln
> Die Fachlogik definiert, welche Leistung sie braucht. Technische Komponenten implementieren diesen Vertrag. Beide Seiten hängen von der Abstraktion ab.

## Abhängigkeiten an fachlichen Grenzen

Wenn ein Anwendungsfall selbst eine Datenbankverbindung erzeugt, benötigt schon ein Test der Fachregeln eine Datenbank. Das Dependency Inversion Principle (DIP) kehrt die Richtung dieser Abhängigkeit um. Der Kern definiert den benötigten Vertrag. Die technische Implementierung richtet sich danach.

## C#-Ausschnitt

Ein Buchdruckdienst kennt nur IPrinter. Ob der Text auf der Konsole oder in einer Datei landet, entscheidet die Konfiguration.

```csharp
interface IPrinter { void Print(string text); }
class BookService(IPrinter printer)
{
    public void Print(Book book) => printer.Print(book.Text);
}
```

## Weitere Einsatzsituationen

### Lagerverwaltung

Die Bestellung fragt über eine Schnittstelle nach verfügbarem Bestand. Im Betrieb liest ein Dienst das Lager aus. Ein Test liefert gezielt Bestand null und prüft die Ablehnung, ohne eine Datenbank vorzubereiten.

### Zeitabhängige Regeln

Eine Reservierung verfällt nach 30 Minuten. Eine übergebene Uhr liefert im Test gezielt die Zeitpunkte vor und nach Ablauf. Dadurch bleibt die Regel ohne echte Wartezeit prüfbar.

## Grenzen und Besonderheiten

Dependency Injection übergibt eine Abhängigkeit von außen. Ob die Abhängigkeiten fachlich richtig ausgerichtet sind, hängt vom Vertrag ab.

---

**Verwandt** · [[Onion-Architektur]] · [[Interface-Segregation-Prinzip]]
