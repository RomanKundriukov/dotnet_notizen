# Interpreter

[[Übersicht]] · Verhaltensmuster

> [!abstract] Kleine Regelsprachen auswerten
> Jede Grammatikregel hat eine passende Ausdrucksform. Zusammengesetzte Ausdrücke werten ihre Teilbäume im selben Kontext aus.

## Beispiel in C#

In der Formel x + 3 liest ein Blatt x aus dem Kontext. Das andere liefert 3 und der Plusknoten addiert beide Werte.

```csharp
record Add(IExpr Left, IExpr Right) : IExpr
{
    public int Eval(Context ctx) =>
        Left.Eval(ctx) + Right.Eval(ctx);
}
```

## Worauf es ankommt

Das Einlesen von Text in den Ausdrucksbaum ist ein eigener Schritt. Bei umfangreicher Grammatik wächst die Zahl der Knotentypen schnell.

---

**Verwandt** · [[Composite]] · [[Visitor]]
