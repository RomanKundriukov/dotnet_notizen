# Adapter

[[Roadmap]] · Lektion 4 von 23 · Strukturmuster

> [!abstract] Eine fremde Schnittstelle übersetzen
> Ein Adapter implementiert die erwartete Schnittstelle und übersetzt Aufrufe für eine vorhandene Komponente.

## Wie passt ein alter Dienst in eine neue Anwendung?

Deine Anwendung verschickt Text. Eine vorhandene Bibliothek erwartet dagegen ein Byte-Array. Wenn jede aufrufende Stelle selbst umwandelt, kann eine Stelle UTF-8 verwenden und eine andere eine abweichende Kodierung.

Ein Adapter ist ein Übersetzer zwischen zwei Schnittstellen. Nach außen bietet er die erwartete Methode Send an. Intern besitzt er eine Referenz auf den alten Dienst und übersetzt Daten und Methodenaufruf an einer Stelle.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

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

> [!example]- Ausgabe anzeigen
> `3`

## Schritt für Schritt

1. Der Aufrufer übergibt zwei Buchstaben an Send. Er braucht keine Kenntnisse über die Bibliothek.
2. Der Adapter kodiert das Ö mit zwei UTF-8-Bytes und das l mit einem Byte.
3. Transmit erhält drei Bytes. Die Ausgabe zählt Bytes und erklärt damit, warum eine bloße Umbenennung der Methode hier nicht reicht.

## Worauf es ankommt

Prüfe auch Einheiten, Fehler und Rückgabewerte. Ein passender Methodenname allein garantiert kein passendes Verhalten.

## Mini-Aufgabe

Welche Ausgabe erwartest du für ABC und für ÖÖ?

> [!success]- Lösung vergleichen
> ABC benötigt drei Bytes, ÖÖ vier. Der Client ruft in beiden Fällen dieselbe Send-Methode auf.

---

**Verwandt** · [[Facade]] · [[Decorator]]

[[State|← State]] · [[Roadmap|Lernpfad]] · [[Decorator|Decorator →]]
