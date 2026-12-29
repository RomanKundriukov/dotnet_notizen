# State

[[Roadmap]] · Lektion 3 von 23 · Verhaltensmuster

> [!abstract] Verhalten vom aktuellen Zustand abhängig machen
> Ein Kontext delegiert an sein Zustandsobjekt. Ein Übergang ersetzt dieses Objekt und ändert damit die Reaktion auf weitere Aufrufe.

## Warum reagiert dieselbe Taste plötzlich anders?

Ein Player hat nur eine Taste. Beim ersten Druck startet die Wiedergabe, beim nächsten pausiert sie. Ein bool reicht dafür aus. Bei weiteren Zuständen wie Laden, Fehler und gesperrter Bedienung müssen jedoch mehrere Tasten dieselben Fälle unterscheiden.

Jeder Zustand ist ein eigenes Objekt. Er legt fest, was bei einem Tastendruck geschieht und welcher Zustand danach gilt. Der Player speichert immer genau das Objekt, das gerade zuständig ist.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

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

> [!example]- Ausgabe anzeigen
> `Start`
>
> `Pause`

## Schritt für Schritt

1. Der Player beginnt in Paused. Der erste Druck ruft deshalb Paused.Press auf.
2. Paused liefert ein Playing-Objekt zurück. Die Zuweisung speichert es für den nächsten Aufruf.
3. Der zweite Druck erreicht Playing.Press. Diese Methode gibt Paused zurück. Anders als bei Strategy entscheidet hier der bisherige Zustand über den Wechsel.

## Worauf es ankommt

Lege fest, wer Übergänge auslösen darf. Für wenige einfache Fälle bleibt ein enum mit switch oft übersichtlicher.

## Mini-Aufgabe

Was erscheint bei einem dritten Druck? Was passiert, wenn du die Zuweisung in Player.Press entfernst und nur state.Press() aufrufst?

> [!success]- Lösung vergleichen
> Mit Zuweisung erscheint Start. Ohne Zuweisung geht der Folgezustand verloren. Dann erscheint bei jedem Druck Start.

---

**Verwandt** · [[Strategy]] · [[Memento]]

[[Template Metdod|← Template Method]] · [[Roadmap|Lernpfad]] · [[Adapter|Adapter →]]
