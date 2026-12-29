# Observer

[[Roadmap]] · Lektion 15 von 23 · Verhaltensmuster

> [!abstract] Mehrere Empfänger benachrichtigen
> Ein Herausgeber meldet Änderungen an registrierte Empfänger. Jeder Empfänger entscheidet selbst, wie er reagiert.

## Wie erfahren mehrere Empfänger von einer Änderung?

Ein Börsendienst informiert zuerst nur eine Anzeige. Später kommen eine Bank und ein Alarm hinzu. Direkte Aufrufe aller Empfänger würden den Dienst mit jeder Erweiterung verändern.

Der Dienst veröffentlicht ein Ereignis. Interessierte Empfänger melden ihre Methoden an. Der Herausgeber kennt nur die Signatur der Methoden, also welche Daten sie entgegennehmen und welchen Rückgabewert sie haben.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

```csharp
var stock = new Stock();
stock.Changed += Display;
stock.Changed += Alarm;
stock.Update(105);
stock.Changed -= Alarm;
stock.Update(110);

void Display(int price) => Console.WriteLine(price);
void Alarm(int price)
{
    if (price > 100) Console.WriteLine("Alarm");
}
class Stock
{
    public event Action<int>? Changed;
    public void Update(int price) => Changed?.Invoke(price);
}
```

> [!example]- Ausgabe anzeigen
> `105`
>
> `Alarm`
>
> `110`

## Schritt für Schritt

1. Mit += abonnieren zwei Methoden das Ereignis. Action<int> bedeutet, dass jede einen int erhält und nichts zurückgibt.
2. Bei 105 laufen beide Methoden in Anmeldereihenfolge. Der Alarm reagiert, weil 105 größer als 100 ist.
3. Mit -= entfernst du den Alarm. Die Anzeige erhält 110 weiterhin. Das Fragezeichen vor Invoke schützt den Fall ohne Abonnenten.

## Worauf es ankommt

Melde kurzlebige Abonnenten mit -= ab, wenn der Herausgeber länger lebt. Normale C#-Events rufen die Handler synchron auf.

## Mini-Aufgabe

Was passiert, wenn du die Abmeldung entfernst und den zweiten Kurs auf 90 setzt?

> [!success]- Lösung vergleichen
> Die Anzeige zeigt 90. Alarm wird aufgerufen, gibt aber nichts aus. Die Entscheidung über den Grenzwert bleibt beim Empfänger.

---

**Verwandt** · [[Mediator]] · [[Command]]

[[Memento|← Memento]] · [[Roadmap|Lernpfad]] · [[Mediator|Mediator →]]
