# Command

[[Roadmap]] · Lektion 13 von 23 · Verhaltensmuster

> [!abstract] Aktionen als Objekte speichern
> Ein Command bündelt eine Aktion mit dem Empfänger und den nötigen Parametern. Der Auslöser muss die Details nicht kennen.

## Wie kann ein Knopf einen Auftrag für später speichern?

Eine Fernbedienung soll heute den Fernseher und morgen das Licht bedienen. Kennt jede Taste alle Geräte, braucht sie für jede neue Aktion eine weitere Fallunterscheidung.

Ein Befehl verpackt die Aktion zusammen mit ihrem Empfänger. Eine Taste oder Warteschlange kann dieses Objekt aufbewahren. Sie muss nur wissen, wie man es später ausführt.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

```csharp
var queue = new Queue<ICommand>();
queue.Enqueue(new TurnOn(new Tv()));
Console.WriteLine("Vorgemerkt");
queue.Dequeue().Execute();

interface ICommand { void Execute(); }
class Tv { public void On() => Console.WriteLine("TV an"); }
class TurnOn(Tv tv) : ICommand
{
    public void Execute() => tv.On();
}
```

> [!example]- Ausgabe anzeigen
> `Vorgemerkt`
>
> `TV an`

## Schritt für Schritt

1. TurnOn merkt sich den Fernseher. Das Erzeugen des Befehls schaltet ihn noch nicht ein.
2. Die Warteschlange speichert den Auftrag bis zur Entnahme.
3. Erst Execute ruft On am gespeicherten Empfänger auf. Erstellung und Ausführung können zeitlich weit auseinanderliegen.

## Worauf es ankommt

Für Undo brauchst du eine zuverlässige Gegenoperation oder den vorherigen Zustand. Für einen einfachen Rückruf genügt oft Action.

## Mini-Aufgabe

Ist Ausschalten immer die richtige Rücknahme von Einschalten?

> [!success]- Lösung vergleichen
> War der Fernseher bereits an, wäre Ausschalten falsch. Für echtes Undo muss der Befehl den vorherigen Zustand kennen oder einen Schnappschuss aufbewahren.

---

**Verwandt** · [[Memento]] · [[Strategy]]

[[Singleton|← Singleton]] · [[Roadmap|Lernpfad]] · [[Memento|Memento →]]
