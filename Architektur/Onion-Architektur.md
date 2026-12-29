# Onion-Architektur

[[Übersicht]] · Architektur und C#

> [!abstract] Geschäftsregeln von Infrastruktur trennen
> Quellcode-Abhängigkeiten zeigen nach innen. Der Kern kennt die Fachregeln und benötigten Verträge. Datenbank, Weboberfläche und externe Dienste liegen außen.

## Schichten von innen nach außen

| Bereich | Aufgabe | Beispiel |
| --- | --- | --- |
| Domänenmodell | Regeln eines Objekts schützen | `Book.Borrow()` |
| Domänendienste | Fachregeln über mehrere Objekte anwenden | Ausleihlimit prüfen |
| Anwendung | Anwendungsfälle koordinieren | Buch laden und speichern |
| Infrastruktur und UI | Technik anbinden und Eingaben verarbeiten | EF Core, Web-API |

## Beispiel in C#

Eine Buchausleihe lädt das Buch über IBookRepository. Das Buch prüft die Ausleihregel. Die konkrete Speicherung übernimmt das Repository der Infrastruktur.

```csharp
public async Task Borrow(int id)
{
    var book = await books.GetAsync(id);
    book.Borrow();
    await books.SaveAsync(book);
}
```

## Worauf es ankommt

Der Aufruf geht zur Laufzeit bis zur Datenbank. Die Abhängigkeit im Code zeigt nach innen, weil die Infrastruktur den Vertrag des Kerns implementiert.

---

**Verwandt** · [[Dependency-Inversion-Prinzip]] · [[Tell-Don't-Ask-Prinzip]]
