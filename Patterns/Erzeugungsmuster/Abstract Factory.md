# Abstract Factory

[[Übersicht]] · Erzeugungsmuster

> [!abstract] Zusammenpassende Produkte erzeugen
> Eine Fabrik liefert mehrere Produkttypen einer Familie. Der Client kennt nur ihre Schnittstellen.

## Ausgangsproblem und Lösung

Beim Wechsel zum dunklen Design wird der Button dunkel, das Menü bleibt hell. Beide wurden an verschiedenen Stellen erzeugt. Eine einzige vergessene Änderung reicht für eine inkonsistente Oberfläche.

Eine gemeinsame Fabrik erzeugt die zusammengehörigen Produkte. Eine Produktfamilie ist hier die Menge aller Elemente eines Designs. Die Oberfläche bekommt genau eine Fabrik und bezieht daraus alle Elemente.

## Konsistente Produktfamilien

Der Einsatz lohnt sich, wenn mehrere Produkte nur in bestimmten Kombinationen zusammenarbeiten. Die gemeinsame Fabrik bündelt die Auswahl des Anbieters. So kann beim Wechsel kein einzelner Erzeugungsaufruf im Anwendungscode übersehen werden.

## Beispiel in C#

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

> [!example] Ausgabe
> `Dunkler Button`
>
> `Dunkles Menü`

## Ablauf im Beispiel

1. Beim Start fällt die Wahl auf DarkTheme. Diese Entscheidung trifft der Client nur einmal.
2. Die erste Fabrikmethode liefert den passenden Button, die zweite das passende Menü.
3. Der Client arbeitet mit IButton und IMenu. Eine helle Fabrik könnte beide Produkte gemeinsam austauschen.

## Weitere Einsatzsituationen

### Datenbankzugriff

Eine Anwendung benötigt Verbindung und Befehl für denselben Datenbankanbieter. Eine passende Provider-Fabrik erzeugt beide. Ein Wechsel des Providers kann trotzdem Anpassungen an der SQL-Syntax erfordern.

### Dokumentausgabe

Ein Bericht verwendet Kopfzeile, Tabelle und Fußzeile. Eine HTML-Fabrik liefert HTML-Bausteine, eine PDF-Fabrik die passenden PDF-Elemente. Der Aufbau des Berichts bleibt gleich.

## Grenzen und Besonderheiten

Eine neue Designfamilie benötigt eine weitere Fabrik und die passenden Produkte. Ein neuer Produkttyp wie Tooltip betrifft dagegen jede Fabrik.

---

**Verwandt** · [[Factory Method]] · [[Builder]]
