# Interpreter

[[Roadmap]] · Lektion 21 von 23 · Verhaltensmuster

> [!abstract] Kleine Regelsprachen auswerten
> Jede Grammatikregel hat eine passende Ausdrucksform. Zusammengesetzte Ausdrücke werten ihre Teilbäume im selben Kontext aus.

## Wie wertest du eine gespeicherte Formel mehrfach aus?

Eine Regel wie x + 3 soll heute mit x gleich 4 und morgen mit x gleich 10 gelten. Bei vielen frei kombinierbaren Regeln wäre eine eigene Methode pro Formel umständlich.

Stelle die Formel als Baum dar. Zahlen und Variablen sind die Blätter. Ein Plusknoten verbindet zwei Ausdrücke. Jeder Knoten versteht dieselbe Anfrage Eval und erhält die aktuellen Variablenwerte als Kontext.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

```csharp
IExpr formula = new Add(new Variable(), new Number(3));
Console.WriteLine(formula.Eval(4));
Console.WriteLine(formula.Eval(10));

interface IExpr { int Eval(int x); }
record Variable : IExpr
{
    public int Eval(int x) => x;
}
record Number(int Value) : IExpr
{
    public int Eval(int x) => Value;
}
record Add(IExpr Left, IExpr Right) : IExpr
{
    public int Eval(int x) => Left.Eval(x) + Right.Eval(x);
}
```

> [!example]- Ausgabe anzeigen
> `7`
>
> `13`

## Schritt für Schritt

1. Der Code baut den Baum einmal direkt auf. Ein Parser wäre nötig, wenn die Eingabe als Text vorläge.
2. Bei Eval(4) fragt Add beide Kinder. Variable liefert 4, Number liefert unabhängig von x immer 3.
3. Bei Eval(10) bleibt der Baum gleich. Nur der Kontext ändert sich, daher ergibt sich 13.

## Worauf es ankommt

Das Einlesen von Text in den Ausdrucksbaum ist ein eigener Schritt. Bei umfangreicher Grammatik wächst die Zahl der Knotentypen schnell.

## Mini-Aufgabe

Wie stellst du x + 3 + 2 dar, ohne eine weitere Klasse einzuführen?

> [!success]- Lösung vergleichen
> Verwende new Add(formula, new Number(2)). Der bestehende Baum wird selbst zum linken Kind. Bei x gleich 4 ergibt das 9.

---

**Verwandt** · [[Composite]] · [[Visitor]]

[[Visitor|← Visitor]] · [[Roadmap|Lernpfad]] · [[Bridge|Bridge →]]
