# Observer

[[Übersicht]] · Verhaltensmuster

> [!abstract] Mehrere Empfänger benachrichtigen
> Ein Herausgeber meldet Änderungen an registrierte Empfänger. Jeder Empfänger entscheidet selbst, wie er reagiert.

## Ausgangsproblem und Lösung

Ein Börsendienst informiert zuerst nur eine Anzeige. Später kommen eine Bank und ein Alarm hinzu. Direkte Aufrufe aller Empfänger würden den Dienst mit jeder Erweiterung verändern.

Der Dienst veröffentlicht ein Ereignis. Interessierte Empfänger melden ihre Methoden an. Der Herausgeber kennt nur die Signatur der Methoden, also welche Daten sie entgegennehmen und welchen Rückgabewert sie haben.

## Ereignisse an wechselnde Empfänger verteilen

Observer passt, wenn eine Zustandsänderung mehrere voneinander unabhängige Reaktionen auslösen kann. Der Sender beschreibt, was passiert ist. Jeder Empfänger entscheidet selbst, ob und wie er reagiert. Eine feste fachliche Reihenfolge zwischen den Reaktionen spricht eher für eine explizite Koordination.

## Beispiel in C#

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

> [!example] Ausgabe
> `105`
>
> `Alarm`
>
> `110`

## Ablauf im Beispiel

1. Mit += abonnieren zwei Methoden das Ereignis. `Action<int>` bedeutet, dass jede einen int erhält und nichts zurückgibt.
2. Bei 105 laufen beide Methoden in Anmeldereihenfolge. Der Alarm reagiert, weil 105 größer als 100 ist.
3. Der Operator `-=` entfernt das Alarm-Abonnement. Die Anzeige erhält 110 weiterhin. Das Fragezeichen vor Invoke schützt den Fall ohne Abonnenten.

## Weitere Einsatzsituationen

### Warenkorb

Nach einer Mengenänderung aktualisieren sich Gesamtpreis und Artikelsymbol. Eine geschlossene Seitenleiste kann ihr Abonnement beenden, während die Preisberechnung weiter reagiert.

### Temperaturmessung

Eine Anzeige zeigt jeden Messwert. Ein Warnmodul reagiert erst oberhalb von 80 °C. Bei 65 °C erhalten beide die Meldung, obwohl nur die Anzeige sichtbar reagiert.

## Grenzen und Besonderheiten

Ein langlebiger Herausgeber kann kurzlebige Abonnenten im Speicher halten. Eine Abmeldung mit `-=` löst die Verbindung. Normale C#-Events rufen die Handler synchron auf.

---

**Verwandt** · [[Mediator]] · [[Command]]
