# Prototype

[[Übersicht]] · Erzeugungsmuster

> [!abstract] Ein vorkonfiguriertes Objekt kopieren
> Ein Prototyp dient als Vorlage. Der Client kopiert ihn und ändert nur die abweichenden Werte.

## Ausgangsproblem und Lösung

Ein Nutzer hat ein Rechteck mit vielen Einstellungen gestaltet. Beim Duplizieren soll die Kopie dieselben Werte besitzen. Wer jede Eigenschaft einzeln überträgt, vergisst leicht später ergänzte Felder.

Das vorhandene Objekt dient als Vorlage, also als Prototyp. Bei einem C#-Record erzeugt with eine Kopie und ersetzt ausgewählte Eigenschaften. Der Aufrufer braucht das ursprüngliche Rezept zur Erstellung nicht zu kennen.

## Kopien mit eigenem Zustand

Eine Kopie ist besonders hilfreich, wenn die Ausgangskonfiguration zur Laufzeit entsteht. Für jedes enthaltene Objekt muss feststehen, ob Kopien spätere Änderungen gemeinsam sehen dürfen. Diese Entscheidung bestimmt die notwendige Kopiertiefe.

## Beispiel in C#

```csharp
var original = new Rectangle(40, new List<string> { "rot" });
var copy = original with { Width = 80 };
copy.Tags.Add("neu");
Console.WriteLine(original.Width);
Console.WriteLine(copy.Width);
Console.WriteLine(original.Tags.Count);

record Rectangle(int Width, List<string> Tags);
```

> [!example] Ausgabe
> `40`
>
> `80`
>
> `2`

## Ablauf im Beispiel

1. Die Kopie erhält eine eigene Breite. Die Zahl im Original bleibt 40.
2. Bei Tags wird die Referenz kopiert. Beide Rechtecke zeigen deshalb auf dieselbe Liste im Speicher.
3. Das Hinzufügen über copy ist auch im Original sichtbar. Die unerwartete 2 macht diese flache Kopie erkennbar.

## Weitere Einsatzsituationen

### Dokumentvorlage

Ein Angebot übernimmt Layout und Standardtexte aus einer Vorlage. Die Positionsliste erhält eine eigene Kopie, damit neue Artikel die Vorlage nicht verändern. Eine neue Angebotsnummer wird separat vergeben.

### Spielewelt

Mehrere Figuren entstehen aus demselben Gegnertyp. Sie können eine unveränderliche Grafik teilen, benötigen aber eigene Lebenspunkte und Inventare. Ein vollständiges Kopieren der Grafik würde Speicher verschwenden.

## Grenzen und Besonderheiten

with kopiert Referenzen nur flach. Soll eine veränderliche Punktliste unabhängig sein, benötigt sie eine eigene Kopie und bei Bedarf auch Kopien ihrer Elemente.

---

**Verwandt** · [[Builder]] · [[Memento]]
