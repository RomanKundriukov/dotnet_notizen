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

## Fachregeln über technische Grenzen hinweg

Wenn Ausleihregeln direkt im Webcontroller oder in Datenbankabfragen stehen, müssen andere Zugänge sie nachbauen. Die Onion-Architektur platziert die Regeln im Kern. Ein Anwendungsdienst koordiniert den Vorgang. Die äußeren Komponenten übersetzen zwischen Fachmodell und technischen Formaten.

## C#-Ausschnitt

Eine Buchausleihe lädt das Buch über IBookRepository. Das Buch prüft die Ausleihregel. Die konkrete Speicherung übernimmt das Repository der Infrastruktur.

```csharp
public async Task Borrow(int id)
{
    var book = await books.GetAsync(id);
    book.Borrow();
    await books.SaveAsync(book);
}
```

## Weitere Einsatzsituationen

### Buchausleihe

Schalter und Webportal starten denselben Anwendungsfall. Ein bereits ausgeliehenes Buch lehnt eine zweite Ausleihe im Domänenmodell ab. Die Infrastruktur muss konkurrierende Schreibvorgänge zusätzlich absichern, damit zwei parallele Anfragen nicht beide Erfolg melden.

### Rechnungsstellung

Eine Konsole und eine Web-API nutzen dieselbe Berechnung für Rechnungspositionen. Für Tests liefert ein Speicher im Arbeitsspeicher Beispieldaten. Bei einfachen Anwendungen ohne nennenswerte Geschäftsregeln können zusätzliche Schichten mehr Aufwand als Nutzen verursachen.

## Grenzen und Besonderheiten

Der Aufruf geht zur Laufzeit bis zur Datenbank. Die Abhängigkeit im Code zeigt nach innen, weil die Infrastruktur den Vertrag des Kerns implementiert.

---

**Verwandt** · [[Dependency-Inversion-Prinzip]] · [[Tell-Don't-Ask-Prinzip]]
