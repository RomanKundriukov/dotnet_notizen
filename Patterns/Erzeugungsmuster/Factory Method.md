# Factory Method

[[Roadmap]] · Lektion 9 von 23 · Erzeugungsmuster

> [!abstract] Die Produktwahl einer Unterklasse überlassen
> Die Basisklasse legt den Ablauf fest. Eine überschreibbare Methode entscheidet, welches konkrete Produkt er verwendet.

## Wer kennt die konkrete Dokumentklasse?

Ein Export soll immer erst ein Dokument erzeugen und es dann speichern. Wenn die Basisklasse direkt new Pdf() aufruft, muss sie auch jedes neue Format kennen.

Die Basisklasse behält den Ablauf. Sie stellt der Unterklasse eine präzise Frage über eine überschreibbare Methode. „Welches Objekt soll ich für diesen Durchlauf benutzen?“ Die Antwort muss lediglich den vereinbarten Vertrag erfüllen.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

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

> [!example]- Ausgabe anzeigen
> `PDF gespeichert`

## Schritt für Schritt

1. Export läuft in der Basisklasse. Für den ersten Teil des Ausdrucks ruft sie CreateDocument auf.
2. Weil das Objekt ein PdfExporter ist, wird dessen Implementierung ausgeführt. Sie erzeugt ein Pdf.
3. Die Basisklasse ruft über IDocument die Methode Save auf. Sie kennt das konkrete Format dabei nicht.

## Worauf es ankommt

Eine statische Methode mit switch ist eine einfache Fabrik. Hier ist das Überschreiben der Erzeugungsmethode entscheidend.

## Mini-Aufgabe

Wie ergänzt du CSV, ohne Export zu bearbeiten?

> [!success]- Lösung vergleichen
> Schreibe Csv mit IDocument und CsvExporter mit einer passenden CreateDocument-Methode. Wenn der Aufrufer das Dokument schon besitzt, kannst du es oft direkt übergeben und die Unterklasse sparen.

---

**Verwandt** · [[Abstract Factory]] · [[Template Metdod|Template Method]]

[[Builder|← Builder]] · [[Roadmap|Lernpfad]] · [[Abstract Factory|Abstract Factory →]]
