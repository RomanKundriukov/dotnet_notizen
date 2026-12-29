# Facade

[[Übersicht]] · Strukturmuster

> [!abstract] Ein Subsystem einfacher bedienen
> Eine Fassade bündelt mehrere technische Aufrufe hinter einer fachlich benannten Methode.

## Ausgangsproblem und Lösung

Menü, Tastenkürzel und Werkzeugleiste sollen alle denselben Start auslösen. Wenn jede Stelle selbst speichert, kompiliert und startet, kann eine davon trotz Compilerfehler eine alte Version ausführen.

Eine Fassade bündelt einen häufigen Anwendungsfall hinter einer einfachen Methode. Intern kennt sie die Reihenfolge und die beteiligten Dienste. Die Oberfläche muss nur Run aufrufen.

## Einheitlicher Einstieg in ein Subsystem

Die Fassade hilft, wenn mehrere Aufrufer dieselbe technische Reihenfolge kennen müssen. Sie stellt einen fachlichen Vorgang bereit und kann Fehler der beteiligten Dienste in ein verständliches Ergebnis übersetzen.

## Beispiel in C#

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

> [!example] Ausgabe
> `Gespeichert`
>
> `Build fehlgeschlagen`

## Ablauf im Beispiel

1. Run weist den Editor an, den aktuellen Stand zu speichern.
2. Der simulierte Compiler liefert false. Die Fassade wertet das Ergebnis zentral aus.
3. Start wird übersprungen. Jeder Aufrufer von Run bekommt automatisch denselben Schutz.

## Weitere Einsatzsituationen

### Videokonvertierung

Die Fassade liest das Eingabeformat, wählt einen Decoder, wandelt die Bilder um und schreibt das Zielformat. Eine Oberfläche übergibt nur Quelle und Ziel. Details der Codecauswahl bleiben im Subsystem.

### Bestellabschluss

Eine Methode prüft den Bestand, reserviert Artikel und startet die Zahlung. Bei einem Zahlungsfehler muss sie die Reservierung gezielt freigeben. Die Fassade allein garantiert keine automatische Rückabwicklung.

## Grenzen und Besonderheiten

Eine übersichtliche Fassade beschränkt sich auf typische Abläufe. Spezielle Funktionen können direkt über das Subsystem erreichbar bleiben.

---

**Verwandt** · [[Adapter]] · [[Mediator]]
