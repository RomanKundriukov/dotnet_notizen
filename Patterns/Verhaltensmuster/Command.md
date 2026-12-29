# Command

[[Übersicht]] · Verhaltensmuster

> [!abstract] Aktionen als Objekte speichern
> Ein Command bündelt eine Aktion mit dem Empfänger und den nötigen Parametern. Der Auslöser muss die Details nicht kennen.

## Ausgangsproblem und Lösung

Eine Fernbedienung soll heute den Fernseher und morgen das Licht bedienen. Kennt jede Taste alle Geräte, braucht sie für jede neue Aktion eine weitere Fallunterscheidung.

Ein Befehl verpackt die Aktion zusammen mit ihrem Empfänger. Eine Taste oder Warteschlange kann dieses Objekt aufbewahren. Sie muss nur wissen, wie man es später ausführt.

## Aufträge speichern und ausführen

Command ist hilfreich, wenn der Zeitpunkt, die Reihenfolge oder die Herkunft einer Aktion eine Rolle spielt. Der Befehl hält alle Daten fest, die später zur Ausführung benötigt werden. Dadurch kann derselbe Auslöser ganz verschiedene Aktionen anstoßen.

## Beispiel in C#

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

> [!example] Ausgabe
> `Vorgemerkt`
>
> `TV an`

## Ablauf im Beispiel

1. TurnOn merkt sich den Fernseher. Das Erzeugen des Befehls schaltet ihn noch nicht ein.
2. Die Warteschlange speichert den Auftrag bis zur Entnahme.
3. Erst Execute ruft On am gespeicherten Empfänger auf. Erstellung und Ausführung können zeitlich weit auseinanderliegen.

## Weitere Einsatzsituationen

### Texteditor

Menü und Tastenkürzel erzeugen denselben Löschbefehl. Für eine Rücknahme speichert er Position und gelöschten Text. Ein einfacher Aufruf von Einfügen ohne diese Daten würde den alten Zustand nicht zuverlässig herstellen.

### Druckwarteschlange

Ein Auftrag enthält Dokumentversion, Drucker und Kopienzahl. Der Druckdienst kann ihn später abarbeiten. Ein Verweis auf eine veränderliche Datei könnte versehentlich eine inzwischen bearbeitete Version drucken.

## Grenzen und Besonderheiten

Eine Rücknahme erfordert eine zuverlässige Gegenoperation oder den vorherigen Zustand. Für einen einfachen Rückruf genügt oft Action.

---

**Verwandt** · [[Memento]] · [[Strategy]]
