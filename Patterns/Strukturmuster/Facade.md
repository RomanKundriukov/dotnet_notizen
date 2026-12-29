# Facade

[[Roadmap]] · Lektion 7 von 23 · Strukturmuster

> [!abstract] Ein Subsystem einfacher bedienen
> Eine Fassade bündelt mehrere technische Aufrufe hinter einer fachlich benannten Methode.

## Wie startest du ein Programm mit einem einzigen Aufruf?

Menü, Tastenkürzel und Werkzeugleiste sollen alle denselben Start auslösen. Wenn jede Stelle selbst speichert, kompiliert und startet, kann eine davon trotz Compilerfehler eine alte Version ausführen.

Eine Fassade bündelt einen häufigen Anwendungsfall hinter einer einfachen Methode. Intern kennt sie die Reihenfolge und die beteiligten Dienste. Die Oberfläche muss nur Run aufrufen.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

```csharp
var ide = new Ide(new Editor(), new Compiler(), new Runtime());
ide.Run();

class Editor { public void Save() => Console.WriteLine("Gespeichert"); }
class Compiler { public bool Build() => false; }
class Runtime { public void Start() => Console.WriteLine("Gestartet"); }
class Ide(Editor editor, Compiler compiler, Runtime runtime)
{
    public void Run()
    {
        editor.Save();
        if (compiler.Build()) runtime.Start();
        else Console.WriteLine("Build fehlgeschlagen");
    }
}
```

> [!example]- Ausgabe anzeigen
> `Gespeichert`
>
> `Build fehlgeschlagen`

## Schritt für Schritt

1. Run weist den Editor an, den aktuellen Stand zu speichern.
2. Der simulierte Compiler liefert false. Die Fassade wertet das Ergebnis zentral aus.
3. Start wird übersprungen. Jeder Aufrufer von Run bekommt automatisch denselben Schutz.

## Worauf es ankommt

Halte die Fassade auf typische Abläufe begrenzt. Spezielle Funktionen können direkt über das Subsystem erreichbar bleiben.

## Mini-Aufgabe

Ändere Build auf true. Braucht die Werkzeugleiste jetzt einen weiteren Aufruf?

> [!success]- Lösung vergleichen
> Nein. Nach Gespeichert erscheint Gestartet. Die Werkzeugleiste kennt weiterhin nur Run. Ein Adapter würde dagegen die Schnittstelle eines vorhandenen Dienstes an einen erwarteten Vertrag anpassen.

---

**Verwandt** · [[Adapter]] · [[Mediator]]

[[Proxy|← Proxy]] · [[Roadmap|Lernpfad]] · [[Builder|Builder →]]
