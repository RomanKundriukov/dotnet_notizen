# Bridge

[[Übersicht]] · Strukturmuster

> [!abstract] Zwei Varianten unabhängig kombinieren
> Eine Abstraktion delegiert Arbeit an eine austauschbare Implementierung. Beide Seiten lassen sich separat erweitern.

## Beispiel in C#

Für jede Form gibt es mehrere Renderer. Ein Kreis kann mit SVG oder Rastergrafik gezeichnet werden, ohne eigene Klasse für jede Kombination.

```csharp
class Circle(IRenderer renderer, double radius) : IShape
{
    public void Draw() => renderer.DrawCircle(radius);
}
```

## Worauf es ankommt

Die zusätzliche Ebene lohnt sich, wenn beide Dimensionen tatsächlich variieren. Für einen einzelnen austauschbaren Algorithmus genügt oft Strategy.

---

**Verwandt** · [[Strategy]] · [[Adapter]]
