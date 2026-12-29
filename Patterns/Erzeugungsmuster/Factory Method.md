# Factory Method

[[Übersicht]] · Erzeugungsmuster

> [!abstract] Die Produktwahl einer Unterklasse überlassen
> Die Basisklasse legt den Ablauf fest. Eine überschreibbare Methode entscheidet, welches konkrete Produkt er verwendet.

## Beispiel in C#

Der Druckablauf bleibt gleich, während jede Exportklasse ihr eigenes Dokumentformat erzeugt.

```csharp
abstract class Exporter
{
    protected abstract IDocument CreateDocument();
    public void Export() => CreateDocument().Save();
}
```

## Worauf es ankommt

Eine statische Methode mit switch ist eine einfache Fabrik. Hier ist das Überschreiben der Erzeugungsmethode entscheidend.

---

**Verwandt** · [[Abstract Factory]] · [[Template Metdod|Template Method]]
