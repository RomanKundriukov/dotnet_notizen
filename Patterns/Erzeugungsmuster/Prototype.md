# Prototype

[[Roadmap]] · Lektion 11 von 23 · Erzeugungsmuster

> [!abstract] Ein vorkonfiguriertes Objekt kopieren
> Ein Prototyp dient als Vorlage. Der Client kopiert ihn und ändert nur die abweichenden Werte.

## Wie duplizierst du eine fertige Vorlage?

Ein Nutzer hat ein Rechteck mit vielen Einstellungen gestaltet. Beim Duplizieren soll die Kopie dieselben Werte besitzen. Wer jede Eigenschaft einzeln überträgt, vergisst leicht später ergänzte Felder.

Das vorhandene Objekt dient als Vorlage, also als Prototyp. Bei einem C#-Record erzeugt with eine Kopie und ersetzt ausgewählte Eigenschaften. Der Aufrufer braucht das ursprüngliche Rezept zur Erstellung nicht zu kennen.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

```csharp
var original = new Rectangle(40, new List<string> { "rot" });
var copy = original with { Width = 80 };
copy.Tags.Add("neu");
Console.WriteLine(original.Width);
Console.WriteLine(copy.Width);
Console.WriteLine(original.Tags.Count);

record Rectangle(int Width, List<string> Tags);
```

> [!example]- Ausgabe anzeigen
> `40`
>
> `80`
>
> `2`

## Schritt für Schritt

1. Die Kopie erhält eine eigene Breite. Die Zahl im Original bleibt 40.
2. Bei Tags wird die Referenz kopiert. Beide Rechtecke zeigen deshalb auf dieselbe Liste im Speicher.
3. Das Hinzufügen über copy ist auch im Original sichtbar. Die unerwartete 2 macht diese flache Kopie erkennbar.

## Worauf es ankommt

with kopiert Referenzen nur flach. Soll eine veränderliche Punktliste unabhängig sein, kopiere auch die Liste und bei Bedarf ihre Elemente.

## Mini-Aufgabe

Wie erreichst du am Ende den Wert 1 für das Original?

> [!success]- Lösung vergleichen
> Schreibe original with { Width = 80, Tags = new List<string>(original.Tags) }. Für unveränderliche Strings reicht das. Bei veränderlichen Elementen musst du zusätzlich entscheiden, welche davon unabhängig sein sollen.

---

**Verwandt** · [[Builder]] · [[Memento]]

[[Abstract Factory|← Abstract Factory]] · [[Roadmap|Lernpfad]] · [[Singleton|Singleton →]]
