# Mediator

[[Roadmap]] · Lektion 16 von 23 · Verhaltensmuster

> [!abstract] Zusammenspiel zentral koordinieren
> Komponenten melden Ereignisse an einen Vermittler. Er kennt die Regeln für das Zusammenspiel der Beteiligten.

## Wer stimmt mehrere Bedienelemente aufeinander ab?

Eine Auswahl ändert ein Textfeld und aktiviert einen Button. Später beeinflussen weitere Felder dieselben Elemente. Wenn jedes Feld die anderen direkt kennt, lässt sich eine Änderung nur noch schwer verfolgen.

Ein Vermittler kennt die Regeln eines Dialogs. Die Elemente berichten ihm, was passiert ist. Er legt fest, welche anderen Elemente reagieren sollen. Dadurch bleibt die Abstimmung an einer Stelle.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

```csharp
var field = new Field();
var save = new Button();
var dialog = new Dialog(field, save);
dialog.Select("Ada");
Console.WriteLine($"{field.Text} {save.Enabled}");
dialog.Select(null);
Console.WriteLine(save.Enabled);

class Field { public string Text { get; set; } = ""; }
class Button { public bool Enabled { get; set; } }
class Dialog(Field field, Button save)
{
    public void Select(string? name)
    {
        field.Text = name ?? "";
        save.Enabled = field.Text.Length > 0;
    }
}
```

> [!example]- Ausgabe anzeigen
> `Ada True`
>
> `False`

## Schritt für Schritt

1. Select erhält Ada und trägt den Namen in das Feld ein.
2. Der Vermittler erkennt Inhalt und aktiviert den Button. Das Feld kennt den Button dabei nicht.
3. Beim Abwählen wird null durch einen leeren String ersetzt. Dieselbe Regel deaktiviert den Button.

## Worauf es ankommt

Begrenze den Vermittler auf einen Ablauf oder Dialog. Sonst sammelt sich die gesamte Anwendungslogik an einer Stelle.

## Mini-Aufgabe

Ein Name aus Leerzeichen darf das Speichern nicht aktivieren. Wo korrigierst du das?

> [!success]- Lösung vergleichen
> Setze im Dialog save.Enabled = !string.IsNullOrWhiteSpace(name). Ein Ereignis kann den Dialog benachrichtigen. Die Koordination der Reaktionen bleibt Aufgabe des Vermittlers.

---

**Verwandt** · [[Observer]] · [[Facade]]

[[Observer|← Observer]] · [[Roadmap|Lernpfad]] · [[Chain of responsibility|Chain of Responsibility →]]
