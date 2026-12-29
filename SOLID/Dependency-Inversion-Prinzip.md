# Dependency-Inversion-Prinzip

[[Übersicht]] · [[Beschreibung|SOLID]] / Dependency Inversion Principle

> [!abstract] Fachlogik von Technik entkoppeln
> Die Fachlogik definiert, welche Leistung sie braucht. Technische Komponenten implementieren diesen Vertrag. Beide Seiten hängen von der Abstraktion ab.

## Beispiel in C#

Ein Buchdruckdienst kennt nur IPrinter. Ob der Text auf der Konsole oder in einer Datei landet, entscheidet die Konfiguration.

```csharp
interface IPrinter { void Print(string text); }
class BookService(IPrinter printer)
{
    public void Print(Book book) => printer.Print(book.Text);
}
```

## Worauf es ankommt

Dependency Injection übergibt eine Abhängigkeit von außen. Ob die Abhängigkeiten fachlich richtig ausgerichtet sind, hängt vom Vertrag ab.

---

**Verwandt** · [[Onion-Architektur]] · [[Interface-Segregation-Prinzip]]
