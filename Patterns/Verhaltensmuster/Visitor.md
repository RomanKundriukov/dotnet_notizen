# Visitor

[[Roadmap]] · Lektion 20 von 23 · Verhaltensmuster

> [!abstract] Neue Operationen für stabile Typen ergänzen
> Jeder Elementtyp ruft in Accept die für ihn passende Visit-Überladung auf. So bestimmen Element und Besucher gemeinsam das Verhalten.

## Wie ergänzt du neue Auswertungen für verschiedene Typen?

Eine Kundenliste enthält Personen und Firmen. Für Export, Statistik und Prüfung braucht jeder Typ andere Regeln. Wenn alle Operationen in den Kundentypen landen, wachsen die Klassen mit jedem neuen Bericht.

Ein Besucher bündelt eine Operation für alle Kundentypen. Jedes Element nimmt ihn über Accept entgegen und ruft dort Visit(this) auf. Der Umweg ist wichtig, weil der Compiler innerhalb von Person genau weiß, dass this eine Person ist.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

```csharp
ICustomer[] customers = [new Person(), new Company()];
var export = new Export();
foreach (var customer in customers) customer.Accept(export);

interface ICustomer { void Accept(IVisitor visitor); }
interface IVisitor
{
    void Visit(Person person);
    void Visit(Company company);
}
class Person : ICustomer
{
    public void Accept(IVisitor visitor) => visitor.Visit(this);
}
class Company : ICustomer
{
    public void Accept(IVisitor visitor) => visitor.Visit(this);
}
class Export : IVisitor
{
    public void Visit(Person person) => Console.WriteLine("Name");
    public void Visit(Company company) => Console.WriteLine("Firma");
}
```

> [!example]- Ausgabe anzeigen
> `Name`
>
> `Firma`

## Schritt für Schritt

1. Die Schleife kennt nur ICustomer. Zur Laufzeit landet der erste Accept-Aufruf bei Person.
2. Innerhalb von Person wählt der Compiler die Überladung Visit(Person). Der konkrete Besucher Export führt sie aus.
3. Bei Company führt derselbe Weg zu Visit(Company). Dieses Zusammenspiel zweier Objekte heißt Double Dispatch.

## Worauf es ankommt

Neue Operationen brauchen nur einen weiteren Besucher. Ein neuer Elementtyp erfordert dagegen eine zusätzliche Visit-Methode in allen Besuchern.

## Mini-Aufgabe

Warum funktioniert export.Visit(customer) direkt in der Schleife hier nicht?

> [!success]- Lösung vergleichen
> Der statische Typ von customer ist ICustomer. Dafür gibt es keine Visit-Überladung. Accept verlagert die Auswahl an den Ort, an dem der konkrete Elementtyp bekannt ist.

---

**Verwandt** · [[Composite]] · [[Iterator]]

[[Iterator|← Iterator]] · [[Roadmap|Lernpfad]] · [[Interpreter|Interpreter →]]
