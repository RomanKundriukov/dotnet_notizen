# Mediator

[[Übersicht]] · Verhaltensmuster

> [!abstract] Zusammenspiel zentral koordinieren
> Komponenten melden Ereignisse an einen Vermittler. Er kennt die Regeln für das Zusammenspiel der Beteiligten.

## Ausgangsproblem und Lösung

Eine Auswahl ändert ein Textfeld und aktiviert einen Button. Später beeinflussen weitere Felder dieselben Elemente. Wenn jedes Feld die anderen direkt kennt, lässt sich eine Änderung nur noch schwer verfolgen.

Ein Vermittler kennt die Regeln eines Dialogs. Die Elemente berichten ihm, was passiert ist. Er legt fest, welche anderen Elemente reagieren sollen. Dadurch bleibt die Abstimmung an einer Stelle.

## Koordination zwischen mehreren Beteiligten

Ein Mediator ist sinnvoll, wenn eine Änderung mehrere Komponenten nach gemeinsamen Regeln beeinflusst. Abhängigkeiten zwischen den Komponenten werden durch eine zentrale Koordination ersetzt. Die einzelnen Komponenten behalten ihre eigenen lokalen Aufgaben.

## Beispiel in C#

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

> [!example] Ausgabe
> `Ada True`
>
> `False`

## Ablauf im Beispiel

1. Select erhält Ada und trägt den Namen in das Feld ein.
2. Der Vermittler erkennt Inhalt und aktiviert den Button. Das Feld kennt den Button dabei nicht.
3. Beim Abwählen wird null durch einen leeren String ersetzt. Dieselbe Regel deaktiviert den Button.

## Weitere Einsatzsituationen

### Reisebuchung

Ein Wechsel des Abflughafens setzt unpassende Flüge zurück, aktualisiert Zielorte und deaktiviert die Buchung. Der Vermittler kennt diese Reihenfolge. Das Auswahlfeld muss weder Flugliste noch Buchungsschaltfläche kennen.

### Chatraum

Eine Nachricht geht an den Raum. Dieser berücksichtigt Mitgliedschaft und stummgeschaltete Teilnehmer, bevor er Empfänger auswählt. Ein Absender braucht keine eigene Liste aller Verbindungen.

## Grenzen und Besonderheiten

Ein Vermittler sollte für einen klar abgegrenzten Ablauf oder Dialog zuständig sein. Sonst sammelt sich die gesamte Anwendungslogik an einer Stelle.

---

**Verwandt** · [[Observer]] · [[Facade]]
