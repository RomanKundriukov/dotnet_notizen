# Visitor

[[Übersicht]] · Verhaltensmuster

> [!abstract] Neue Operationen für stabile Typen ergänzen
> Jeder Elementtyp ruft in Accept die für ihn passende Visit-Überladung auf. So bestimmen Element und Besucher gemeinsam das Verhalten.

## Ausgangsproblem und Lösung

Eine Kundenliste enthält Personen und Firmen. Für Export, Statistik und Prüfung braucht jeder Typ andere Regeln. Wenn alle Operationen in den Kundentypen landen, wachsen die Klassen mit jedem neuen Bericht.

Ein Besucher bündelt eine Operation für alle Kundentypen. Jedes Element nimmt ihn über Accept entgegen und ruft dort Visit(this) auf. Der Umweg ist wichtig, weil der Compiler innerhalb von Person genau weiß, dass this eine Person ist.

## Neue Auswertungen für bekannte Elementtypen

Visitor eignet sich für eine stabile Gruppe unterschiedlicher Typen, auf die immer wieder neue Operationen angewendet werden. Alle Regeln einer Operation bleiben in einer Klasse zusammen. Die Reihenfolge des Durchlaufs ist davon unabhängig.

## Beispiel in C#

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

> [!example] Ausgabe
> `Name`
>
> `Firma`

## Ablauf im Beispiel

1. Die Schleife kennt nur ICustomer. Zur Laufzeit landet der erste Accept-Aufruf bei Person.
2. Innerhalb von Person wählt der Compiler die Überladung Visit(Person). Der konkrete Besucher Export führt sie aus.
3. Bei Company führt derselbe Weg zu Visit(Company). Dieses Zusammenspiel zweier Objekte heißt Double Dispatch.

## Weitere Einsatzsituationen

### Quellcodeanalyse

Ein Syntaxbaum enthält Variablen, Aufrufe und Bedingungen. Ein Besucher sammelt verwendete Namen, ein anderer berechnet die Verschachtelungstiefe. Beide arbeiten auf denselben Knoten.

### Versandberechnung

Pakete werden nach Gewicht und Sperrgut nach Abmessungen bewertet. Ein Preisbesucher bündelt beide Regeln. Ein weiterer Besucher erzeugt Versandetiketten. Ändern sich die Paketarten laufend, wächst der Pflegeaufwand aller Besucher.

## Grenzen und Besonderheiten

Neue Operationen brauchen nur einen weiteren Besucher. Ein neuer Elementtyp erfordert dagegen eine zusätzliche Visit-Methode in allen Besuchern.

---

**Verwandt** · [[Composite]] · [[Iterator]]
