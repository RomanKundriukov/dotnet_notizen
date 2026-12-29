# Adapter

[[Übersicht]] · Strukturmuster

> [!abstract] Eine fremde Schnittstelle übersetzen
> Ein Adapter implementiert die erwartete Schnittstelle und übersetzt Aufrufe für eine vorhandene Komponente.

## Ausgangsproblem und Lösung

Eine Anwendung verschickt Text. Eine vorhandene Bibliothek erwartet dagegen ein Byte-Array. Wenn jede aufrufende Stelle selbst umwandelt, kann eine Stelle UTF-8 verwenden und eine andere eine abweichende Kodierung.

Ein Adapter ist ein Übersetzer zwischen zwei Schnittstellen. Nach außen bietet er die erwartete Methode Send an. Intern besitzt er eine Referenz auf den alten Dienst und übersetzt Daten und Methodenaufruf an einer Stelle.

## Übersetzung zwischen zwei Verträgen

Das Muster eignet sich an Systemgrenzen, wenn vorhandener Code nicht geändert werden kann oder mehrere Anbieter hinter derselben fachlichen Schnittstelle stehen sollen. Die Übersetzung umfasst neben Datentypen auch die Bedeutung der Werte.

## Beispiel in C#

```csharp
ISender sender = new Adapter(new LegacyService());
sender.Send("Öl");

interface ISender { void Send(string text); }
class LegacyService
{
    public void Transmit(byte[] data) =>
        Console.WriteLine(data.Length);
}
class Adapter(LegacyService service) : ISender
{
    public void Send(string text) =>
        service.Transmit(System.Text.Encoding.UTF8.GetBytes(text));
}
```

> [!example] Ausgabe
> `3`

## Ablauf im Beispiel

1. Der Aufrufer übergibt zwei Buchstaben an Send. Er braucht keine Kenntnisse über die Bibliothek.
2. Der Adapter kodiert das Ö mit zwei UTF-8-Bytes und das l mit einem Byte.
3. Transmit erhält drei Bytes. Die Ausgabe zählt Bytes und erklärt damit, warum eine bloße Umbenennung der Methode hier nicht reicht.

## Weitere Einsatzsituationen

### Temperatursensor

Ein Sensor liefert Fahrenheit, die Anwendung erwartet Celsius. Der Adapter berechnet (F − 32) × 5 / 9. Aus 68 °F werden 20 °C. Damit bleibt die Umrechnung aus allen Anzeigen und Grenzwertprüfungen heraus.

### Versanddienst

Ein Anbieter meldet den Status als Zahl, ein anderer als Text. Je ein Adapter übersetzt die Angaben in gemeinsame Zustände wie Unterwegs und Zugestellt. Unbekannte Werte erhalten einen eigenen Fehlerfall.

## Grenzen und Besonderheiten

Auch Einheiten, Fehler und Rückgabewerte müssen zum erwarteten Vertrag passen. Ein passender Methodenname allein garantiert kein passendes Verhalten.

---

**Verwandt** · [[Facade]] · [[Decorator]]
