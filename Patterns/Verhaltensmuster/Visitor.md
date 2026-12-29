# Visitor

[[Übersicht]] · Verhaltensmuster

> [!abstract] Neue Operationen für stabile Typen ergänzen
> Jeder Elementtyp ruft in Accept die für ihn passende Visit-Überladung auf. So bestimmen Element und Besucher gemeinsam das Verhalten.

## Beispiel in C#

Ein Export behandelt Personen und Firmen unterschiedlich. Ein weiterer Besucher kann dieselben Objekte unabhängig davon prüfen.

```csharp
class Person : IElement
{
    public void Accept(IVisitor visitor) => visitor.Visit(this);
}
```

## Worauf es ankommt

Neue Operationen brauchen nur einen weiteren Besucher. Ein neuer Elementtyp erfordert dagegen eine zusätzliche Visit-Methode in allen Besuchern.

---

**Verwandt** · [[Composite]] · [[Iterator]]
