# Interpreter

[[Übersicht]] · Verhaltensmuster

> [!abstract] Kleine Regelsprachen auswerten
> Jede Grammatikregel hat eine passende Ausdrucksform. Zusammengesetzte Ausdrücke werten ihre Teilbäume im selben Kontext aus.

## Ausgangsproblem und Lösung

Eine Regel wie x + 3 soll heute mit x gleich 4 und morgen mit x gleich 10 gelten. Bei vielen frei kombinierbaren Regeln wäre eine eigene Methode pro Formel umständlich.

Ein Baum bildet die Formel ab. Zahlen und Variablen sind die Blätter. Ein Plusknoten verbindet zwei Ausdrücke. Jeder Knoten versteht dieselbe Anfrage Eval und erhält die aktuellen Variablenwerte als Kontext.

## Regeln als auswertbare Ausdrücke

Ein Interpreter eignet sich für eine kleine Sprache mit wenigen, klar definierten Bausteinen. Die Grammatik legt fest, welche Kombinationen erlaubt sind. Der Ausdrucksbaum speichert eine konkrete Regel, die sich mit wechselnden Eingaben erneut auswerten lässt.

## Beispiel in C#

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

> [!example] Ausgabe
> `7`
>
> `13`

## Ablauf im Beispiel

1. Der Code baut den Baum einmal direkt auf. Ein Parser wäre nötig, wenn die Eingabe als Text vorläge.
2. Bei Eval(4) fragt Add beide Kinder. Variable liefert 4, Number liefert unabhängig von x immer 3.
3. Bei Eval(10) bleibt der Baum gleich. Nur der Kontext ändert sich, daher ergibt sich 13.

## Weitere Einsatzsituationen

### Produktfilter

Die Regel „Preis unter 50 UND auf Lager“ besteht aus zwei Vergleichen und einem UND-Knoten. Ein Produkt für 40 Euro ohne Bestand erfüllt nur den ersten Vergleich. Das Gesamtergebnis ist falsch.

### Rabattregeln

Eine Regel kombiniert Stammkundenstatus und Mindestbestellwert. Ein ODER-Knoten kann zusätzlich einen gültigen Gutschein akzeptieren. Für eine einzige feste Bedingung ist ein gewöhnlicher boolescher Ausdruck leichter zu lesen.

## Grenzen und Besonderheiten

Das Einlesen von Text in den Ausdrucksbaum ist ein eigener Schritt. Bei umfangreicher Grammatik wächst die Zahl der Knotentypen schnell.

---

**Verwandt** · [[Composite]] · [[Visitor]]
