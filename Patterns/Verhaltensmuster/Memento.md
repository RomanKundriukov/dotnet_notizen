# Memento

[[Roadmap]] · Lektion 14 von 23 · Verhaltensmuster

> [!abstract] Einen früheren Zustand wiederherstellen
> Ein Objekt erstellt selbst einen Schnappschuss seines Zustands. Eine externe Historie verwaltet die Schnappschüsse.

## Wie machst du eine Änderung rückgängig?

Ein Editor soll mehrere Änderungen zurücknehmen. Wenn die Werkzeugleiste jedes interne Feld selbst kopiert, muss sie auch jede Änderung der internen Darstellung kennen.

Der Editor erstellt selbst einen Schnappschuss, das Memento. Eine Historie bewahrt ihn auf. Der Editor allein entscheidet, wie er ihn wieder einliest. Ein Stapel liefert den zuletzt abgelegten Eintrag zuerst.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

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

> [!example]- Ausgabe anzeigen
> `AB`
>
> `A`

## Schritt für Schritt

1. Save hält den Text vor der Änderung fest. Der Stapel bewahrt diesen Stand auf.
2. Der Editor erhält den neuen Text AB. Der gespeicherte String bleibt A.
3. Pop nimmt den obersten Eintrag heraus. Restore setzt den Text auf den alten Wert zurück.

## Worauf es ankommt

Eine Referenz auf eine veränderliche Inventarliste würde spätere Änderungen übernehmen. Sichere unabhängige Werte und begrenze die Historie.

## Mini-Aufgabe

Speichere vor dem Anhängen von C erneut. Was liefern zwei Undo-Schritte ausgehend von ABC?

> [!success]- Lösung vergleichen
> Der erste Schritt stellt AB wieder her, der zweite A. Prüfe vor einem weiteren Schritt mit TryPop, ob überhaupt noch ein Eintrag existiert.

---

**Verwandt** · [[Command]] · [[Prototype]]

[[Command|← Command]] · [[Roadmap|Lernpfad]] · [[Observer|Observer →]]
