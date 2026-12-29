# Memento

[[Übersicht]] · Verhaltensmuster

> [!abstract] Einen früheren Zustand wiederherstellen
> Ein Objekt erstellt selbst einen Schnappschuss seines Zustands. Eine externe Historie verwaltet die Schnappschüsse.

## Ausgangsproblem und Lösung

Ein Editor soll mehrere Änderungen zurücknehmen. Wenn die Werkzeugleiste jedes interne Feld selbst kopiert, muss sie auch jede Änderung der internen Darstellung kennen.

Der Editor erstellt selbst einen Schnappschuss, das Memento. Eine Historie bewahrt ihn auf. Der Editor allein entscheidet, wie er ihn wieder einliest. Ein Stapel liefert den zuletzt abgelegten Eintrag zuerst.

## Wiederherstellung eines früheren Zustands

Ein Memento lohnt sich, wenn sich eine Änderung schwer durch eine Gegenoperation aufheben lässt. Das ursprüngliche Objekt entscheidet, welche Daten einen gültigen Stand bilden. Die Historie verwaltet lediglich die Reihenfolge der gespeicherten Stände.

## Beispiel in C#

```csharp
var editor = new Editor { Text = "A" };
var history = new Stack<Snapshot>();
history.Push(editor.Save());
editor.Text += "B";
Console.WriteLine(editor.Text);
editor.Restore(history.Pop());
Console.WriteLine(editor.Text);

record Snapshot(string Text);
class Editor
{
    public string Text { get; set; } = "";
    public Snapshot Save() => new(Text);
    public void Restore(Snapshot snapshot) => Text = snapshot.Text;
}
```

> [!example] Ausgabe
> `AB`
>
> `A`

## Ablauf im Beispiel

1. Save hält den Text vor der Änderung fest. Der Stapel bewahrt diesen Stand auf.
2. Der Editor erhält den neuen Text AB. Der gespeicherte String bleibt A.
3. Pop nimmt den obersten Eintrag heraus. Restore setzt den Text auf den alten Wert zurück.

## Weitere Einsatzsituationen

### Zeichenprogramm

Vor dem Gruppieren speichert die Anwendung Position, Reihenfolge und Gruppenzugehörigkeit der Formen. Beim Auflösen der letzten Änderung kann sie auch die vorherige Zeichenreihenfolge exakt wiederherstellen.

### Spielstand

Ein Checkpoint enthält Lebenspunkte, Inventar und Position. Grafikdaten bleiben außerhalb des Schnappschusses. Bei großen Zuständen kann eine begrenzte Historie oder eine Speicherung der Unterschiede weniger Speicher benötigen.

## Grenzen und Besonderheiten

Eine Referenz auf eine veränderliche Inventarliste würde spätere Änderungen übernehmen. Unabhängige Kopien schützen den alten Stand. Eine begrenzte Historie reduziert den Speicherbedarf.

---

**Verwandt** · [[Command]] · [[Prototype]]
