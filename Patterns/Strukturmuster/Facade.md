# Facade

[[Übersicht]] · Strukturmuster

> [!abstract] Ein Subsystem einfacher bedienen
> Eine Fassade bündelt mehrere technische Aufrufe hinter einer fachlich benannten Methode.

## Beispiel in C#

Zum Starten eines Programms muss die IDE speichern, kompilieren und bei Erfolg ausführen. Die Oberfläche ruft nur Run auf.

```csharp
public void Run()
{
    editor.Save();
    if (compiler.Build()) runtime.Start();
}
```

## Worauf es ankommt

Halte die Fassade auf typische Abläufe begrenzt. Spezielle Funktionen können direkt über das Subsystem erreichbar bleiben.

---

**Verwandt** · [[Adapter]] · [[Mediator]]
