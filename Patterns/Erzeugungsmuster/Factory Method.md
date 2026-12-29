# Factory Method

[[Übersicht]] · Erzeugungsmuster

> [!abstract] Die Produktwahl einer Unterklasse überlassen
> Die Basisklasse legt den Ablauf fest. Eine überschreibbare Methode entscheidet, welches konkrete Produkt er verwendet.

## Ausgangsproblem und Lösung

Ein Export soll immer erst ein Dokument erzeugen und es dann speichern. Wenn die Basisklasse direkt new Pdf() aufruft, muss sie auch jedes neue Format kennen.

Die Basisklasse legt den Ablauf fest und ruft zur Erzeugung eine überschreibbare Methode auf. Die Unterklasse entscheidet, welches konkrete Objekt sie zurückgibt. Der gemeinsame Vertrag garantiert, dass die Basisklasse es im nächsten Schritt verwenden kann.

## Produkttyp als Erweiterungspunkt

Ein Framework kann beim Start noch nicht wissen, welche konkreten Klassen ein später installiertes Modul bereitstellt. Eine Factory Method lässt das Modul über die Erzeugung entscheiden, während das Framework die Nutzung des Produkts kontrolliert.

## Beispiel in C#

```csharp
new PdfExporter().Export();

interface IDocument { void Save(); }
class Pdf : IDocument
{
    public void Save() => Console.WriteLine("PDF gespeichert");
}
abstract class Exporter
{
    protected abstract IDocument CreateDocument();
    public void Export() => CreateDocument().Save();
}
class PdfExporter : Exporter
{
    protected override IDocument CreateDocument() => new Pdf();
}
```

> [!example] Ausgabe
> `PDF gespeichert`

## Ablauf im Beispiel

1. Export läuft in der Basisklasse. Für den ersten Teil des Ausdrucks ruft sie CreateDocument auf.
2. Weil das Objekt ein PdfExporter ist, wird dessen Implementierung ausgeführt. Sie erzeugt ein Pdf.
3. Die Basisklasse ruft über IDocument die Methode Save auf. Sie kennt das konkrete Format dabei nicht.

## Weitere Einsatzsituationen

### Dateiimport

Der Importablauf öffnet eine Quelle, liest Datensätze und protokolliert Fehler. Ein CSV-Import erzeugt einen CSV-Parser, ein JSON-Import einen JSON-Parser. Fehlerbehandlung und Protokollierung bleiben zentral.

### Dialogfenster

Eine Basisklasse richtet die Schaltfläche ein und registriert einen Klickhandler. Die jeweilige Plattformklasse erzeugt das passende Steuerelement. Für ein bereits verfügbares Steuerelement reicht oft die direkte Übergabe.

## Grenzen und Besonderheiten

Eine statische Methode mit switch ist eine einfache Fabrik. Hier ist das Überschreiben der Erzeugungsmethode entscheidend.

---

**Verwandt** · [[Abstract Factory]] · [[Template Metdod|Template Method]]
