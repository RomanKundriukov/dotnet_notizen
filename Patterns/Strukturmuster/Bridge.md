# Bridge

[[Roadmap]] · Lektion 22 von 23 · Strukturmuster

> [!abstract] Zwei Varianten unabhängig kombinieren
> Eine Abstraktion delegiert Arbeit an eine austauschbare Implementierung. Beide Seiten lassen sich separat erweitern.

## Wie vermeidest du eine Klasse pro Kombination?

Ein Grafikprogramm kennt Kreise und Quadrate sowie SVG- und Rasterausgabe. Mit Klassen wie SvgCircle und RasterCircle ergeben zwei Formen und zwei Ausgaben bereits vier Kombinationen. Eine dritte Ausgabe betrifft jede Form.

Trenne die fachliche Seite, also die Form, von der technischen Seite, dem Zeichnen. Eine Form hält eine Referenz auf einen Renderer. Diese Verbindung ist die Brücke. Im Beispiel nutzen die Formen gemeinsame Zeichenbefehle für Linien.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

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

> [!example]- Ausgabe anzeigen
> `SVG horizontal`
>
> `SVG vertikal`
>
> `Pixel horizontal`
>
> `Pixel vertikal`

## Schritt für Schritt

1. Cross legt fest, welche zwei Linien ein Kreuz bilden. Die Richtung gehört zur Form.
2. Shape leitet beide Linien an den gewählten Renderer weiter. Hier simuliert die Ausgabe das Zeichnen.
3. Beim zweiten Kreuz bleibt die Geometrie gleich. Der Raster-Renderer setzt dieselben Befehle anders um.

## Worauf es ankommt

Die zusätzliche Ebene lohnt sich, wenn beide Dimensionen tatsächlich variieren. Für einen einzelnen austauschbaren Algorithmus genügt oft Strategy.

## Mini-Aufgabe

Du brauchst ein Minuszeichen in beiden Ausgabeformaten. Wie viele zusätzliche Klassen brauchst du?

> [!success]- Lösung vergleichen
> Eine neue Form, die nur Line("horizontal") aufruft. Beide Renderer verstehen diesen Befehl bereits. Für eine einzige Form mit austauschbarem Verfahren reicht häufig Strategy.

---

**Verwandt** · [[Strategy]] · [[Adapter]]

[[Interpreter|← Interpreter]] · [[Roadmap|Lernpfad]] · [[Flyweight|Flyweight →]]
