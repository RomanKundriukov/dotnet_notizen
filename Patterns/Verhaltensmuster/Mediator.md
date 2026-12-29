# Mediator

[[Übersicht]] · Verhaltensmuster

> [!abstract] Zusammenspiel zentral koordinieren
> Komponenten melden Ereignisse an einen Vermittler. Er kennt die Regeln für das Zusammenspiel der Beteiligten.

## Beispiel in C#

Im Dialog ändert eine Auswahl das Eingabefeld und den Speichern-Button. Das Auswahlfeld braucht keine Referenzen auf beide Elemente.

```csharp
public void OnSelectionChanged(Item? item)
{
    name.Text = item?.Name ?? "";
    save.Enabled = item is not null;
}
```

## Worauf es ankommt

Begrenze den Vermittler auf einen Ablauf oder Dialog. Sonst sammelt sich die gesamte Anwendungslogik an einer Stelle.

---

**Verwandt** · [[Observer]] · [[Facade]]
