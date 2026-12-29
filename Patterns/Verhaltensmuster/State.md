# State

[[Übersicht]] · Verhaltensmuster

> [!abstract] Verhalten vom aktuellen Zustand abhängig machen
> Ein Kontext delegiert an sein Zustandsobjekt. Ein Übergang ersetzt dieses Objekt und ändert damit die Reaktion auf weitere Aufrufe.

## Ausgangsproblem und Lösung

Ein Player hat nur eine Taste. Beim ersten Druck startet die Wiedergabe, beim nächsten pausiert sie. Ein bool reicht dafür aus. Bei weiteren Zuständen wie Laden, Fehler und gesperrter Bedienung müssen jedoch mehrere Tasten dieselben Fälle unterscheiden.

Jeder Zustand ist ein eigenes Objekt. Er legt fest, was bei einem Tastendruck geschieht und welcher Zustand danach gilt. Der Player speichert immer genau das Objekt, das gerade zuständig ist.

## Zustandsabhängige Aktionen und Übergänge

Das Muster hilft, wenn mehrere Aktionen vom selben Zustand abhängen. Jeder Zustand enthält die gerade erlaubten Reaktionen und Übergänge. Dadurch bleiben Regeln wie „Versand erst nach Zahlung“ an einer nachvollziehbaren Stelle.

## Beispiel in C#

```csharp
var player = new Player();
player.Press();
player.Press();

class Player
{
    private IState state = new Paused();
    public void Press() => state = state.Press();
}
interface IState { IState Press(); }
class Paused : IState
{
    public IState Press()
    {
        Console.WriteLine("Start");
        return new Playing();
    }
}
class Playing : IState
{
    public IState Press()
    {
        Console.WriteLine("Pause");
        return new Paused();
    }
}
```

> [!example] Ausgabe
> `Start`
>
> `Pause`

## Ablauf im Beispiel

1. Der Player beginnt in Paused. Der erste Druck ruft deshalb Paused.Press auf.
2. Paused liefert ein Playing-Objekt zurück. Die Zuweisung speichert es für den nächsten Aufruf.
3. Der zweite Druck erreicht Playing.Press. Diese Methode gibt Paused zurück. Anders als bei Strategy entscheidet hier der bisherige Zustand über den Wechsel.

## Weitere Einsatzsituationen

### Bestellung

Eine offene Bestellung lässt sich stornieren. Nach Versand ist stattdessen eine Retoure erforderlich. Dieselbe Kundenaktion führt abhängig vom Status zu unterschiedlichen Folgeprozessen.

### Dokumentfreigabe

Im Entwurf ist Bearbeiten erlaubt. Während der Prüfung ist der Text gesperrt. Eine Ablehnung führt zurück zum Entwurf. Die Übergänge verhindern, dass ein ungeprüftes Dokument direkt veröffentlicht wird.

## Grenzen und Besonderheiten

Zustandswechsel benötigen klar definierte Auslöser. Für wenige einfache Fälle bleibt ein enum mit switch oft übersichtlicher.

---

**Verwandt** · [[Strategy]] · [[Memento]]
