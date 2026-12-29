# Abstract Factory

[[Roadmap]] · Lektion 10 von 23 · Erzeugungsmuster

> [!abstract] Zusammenpassende Produkte erzeugen
> Eine Fabrik liefert mehrere Produkttypen einer Familie. Der Client kennt nur ihre Schnittstellen.

## Wie bleiben mehrere Produkte miteinander kompatibel?

Beim Wechsel zum dunklen Design wird der Button dunkel, das Menü bleibt hell. Beide wurden an verschiedenen Stellen erzeugt. Eine einzige vergessene Änderung reicht für eine inkonsistente Oberfläche.

Fasse die Erzeugung zusammengehöriger Produkte in einer Fabrik zusammen. Eine Produktfamilie ist hier die Menge aller Elemente eines Designs. Die Oberfläche bekommt genau eine Fabrik und bezieht daraus alle Elemente.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

```csharp
ITheme theme = new DarkTheme();
theme.CreateButton().Draw();
theme.CreateMenu().Open();

interface IButton { void Draw(); }
interface IMenu { void Open(); }
interface ITheme
{
    IButton CreateButton();
    IMenu CreateMenu();
}
class DarkButton : IButton
{
    public void Draw() => Console.WriteLine("Dunkler Button");
}
class DarkMenu : IMenu
{
    public void Open() => Console.WriteLine("Dunkles Menü");
}
class DarkTheme : ITheme
{
    public IButton CreateButton() => new DarkButton();
    public IMenu CreateMenu() => new DarkMenu();
}
```

> [!example]- Ausgabe anzeigen
> `Dunkler Button`
>
> `Dunkles Menü`

## Schritt für Schritt

1. Beim Start fällt die Wahl auf DarkTheme. Diese Entscheidung trifft der Client nur einmal.
2. Die erste Fabrikmethode liefert den passenden Button, die zweite das passende Menü.
3. Der Client arbeitet mit IButton und IMenu. Eine helle Fabrik könnte beide Produkte gemeinsam austauschen.

## Worauf es ankommt

Eine neue Designfamilie braucht nur eine weitere Fabrik. Ein neuer Produkttyp wie Tooltip betrifft dagegen jede Fabrik.

## Mini-Aufgabe

Was ist aufwendiger, ein helles Design oder ein neuer Produkttyp Checkbox?

> [!success]- Lösung vergleichen
> Ein helles Design ergänzt eine Fabrik samt Produkten. Eine Checkbox erweitert zusätzlich den Vertrag ITheme und damit jede vorhandene Fabrik. Die korrekte Zusammenstellung innerhalb jeder Fabrik solltest du testen.

---

**Verwandt** · [[Factory Method]] · [[Builder]]

[[Factory Method|← Factory Method]] · [[Roadmap|Lernpfad]] · [[Prototype|Prototype →]]
