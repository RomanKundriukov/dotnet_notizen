# Bridge

[[Übersicht]] · Strukturmuster

> [!abstract] Zwei Varianten unabhängig kombinieren
> Eine Abstraktion delegiert Arbeit an eine austauschbare Implementierung. Beide Seiten lassen sich separat erweitern.

## Ausgangsproblem und Lösung

Ein Grafikprogramm kennt Kreise und Quadrate sowie SVG- und Rasterausgabe. Mit Klassen wie SvgCircle und RasterCircle ergeben zwei Formen und zwei Ausgaben bereits vier Kombinationen. Eine dritte Ausgabe betrifft jede Form.

Die Form beschreibt die Geometrie. Ein Renderer übernimmt die technische Ausgabe. Eine Form hält eine Referenz auf einen Renderer. Diese Verbindung ist die Brücke. Im Beispiel nutzen die Formen gemeinsame Zeichenbefehle für Linien.

## Unabhängige Erweiterung zweier Dimensionen

Die Bridge lohnt sich, wenn zwei Varianten unabhängig voneinander wachsen. Bei drei Formen und vier Ausgabeverfahren gibt es zwölf Kombinationen. Solange gemeinsame Zeichenoperationen ausreichen, genügen drei Formklassen und vier Renderer für diese Varianten.

## Beispiel in C#

```csharp
new Cross(new Svg()).Draw();
new Cross(new Raster()).Draw();

interface IRenderer { void Line(string direction); }
class Svg : IRenderer
{
    public void Line(string direction) => Console.WriteLine($"SVG {direction}");
}
class Raster : IRenderer
{
    public void Line(string direction) => Console.WriteLine($"Pixel {direction}");
}
abstract class Shape(IRenderer renderer)
{
    protected void Line(string direction) => renderer.Line(direction);
    public abstract void Draw();
}
class Cross(IRenderer renderer) : Shape(renderer)
{
    public override void Draw()
    {
        Line("horizontal");
        Line("vertikal");
    }
}
```

> [!example] Ausgabe
> `SVG horizontal`
>
> `SVG vertikal`
>
> `Pixel horizontal`
>
> `Pixel vertikal`

## Ablauf im Beispiel

1. Cross legt fest, welche zwei Linien ein Kreuz bilden. Die Richtung gehört zur Form.
2. Shape leitet beide Linien an den gewählten Renderer weiter. Hier simuliert die Ausgabe das Zeichnen.
3. Beim zweiten Kreuz bleibt die Geometrie gleich. Der Raster-Renderer setzt dieselben Befehle anders um.

## Weitere Einsatzsituationen

### Fernbedienungen

Eine einfache und eine erweiterte Fernbedienung bedienen Fernseher und Radios über einen gemeinsamen Gerätevertrag. Eine neue Fernbedienung kann die Lautstärke schrittweise ändern, ohne die Geräteklassen zu erweitern.

### Berichte

Eine Kurzfassung und ein Detailbericht legen jeweils den Inhalt fest. Die Ausgabe als HTML oder Text übernimmt ein separates Objekt. Ein drittes Format steht beiden Berichtsarten zur Verfügung, sofern es alle benötigten Operationen unterstützt.

## Grenzen und Besonderheiten

Die zusätzliche Ebene lohnt sich, wenn beide Dimensionen tatsächlich variieren. Für einen einzelnen austauschbaren Algorithmus genügt oft Strategy.

---

**Verwandt** · [[Strategy]] · [[Adapter]]
