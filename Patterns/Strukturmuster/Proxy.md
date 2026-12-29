# Proxy

[[Übersicht]] · Strukturmuster

> [!abstract] Zugriff auf ein Objekt steuern
> Ein Proxy bietet dieselbe Schnittstelle wie das Ziel und entscheidet, wann er einen Aufruf weiterleitet.

## Ausgangsproblem und Lösung

Eine Galerie hat tausend Einträge. Wenn jeder Eintrag sofort das Originalbild lädt, wartet der Nutzer auch auf Bilder, die er nie öffnet. Würde jede Ansicht selbst prüfen, ob schon geladen wurde, wäre dieselbe Logik mehrfach vorhanden.

Ein Proxy ist ein Stellvertreter. Die Ansicht kann ihn wie ein Bild aufrufen. Erst bei Bedarf besorgt er das echte Bild. Hier übernimmt `Lazy<T>` die einmalige Erzeugung beim ersten Zugriff auf Value.

## Kontrollierter Zugriff auf ein Zielobjekt

Ein Proxy lohnt sich, wenn mehrere Aufrufer dieselbe Zugriffsregel einhalten sollen. Er erhält den Vertrag des Zielobjekts und entscheidet vor der Weiterleitung, ob ein Aufruf nötig oder zulässig ist.

## Beispiel in C#

```csharp
IImage image = new ImageProxy();
Console.WriteLine("Galerie bereit");
image.Show();
image.Show();

interface IImage { void Show(); }
class Photo : IImage
{
    public Photo() => Console.WriteLine("Laden");
    public void Show() => Console.WriteLine("Anzeigen");
}
class ImageProxy : IImage
{
    private readonly Lazy<Photo> photo = new(() => new Photo());
    public void Show() => photo.Value.Show();
}
```

> [!example] Ausgabe
> `Galerie bereit`
>
> `Laden`
>
> `Anzeigen`
>
> `Anzeigen`

## Ablauf im Beispiel

1. Der Konstruktor des Proxys speichert die Erzeugungsfunktion. Noch existiert kein Photo.
2. Der erste Zugriff auf Value erzeugt das Foto. Sein Konstruktor simuliert das Laden durch eine Ausgabe.
3. Der zweite Zugriff liefert dasselbe Foto. Show läuft erneut, der Konstruktor bleibt diesmal aus.

## Weitere Einsatzsituationen

### Zwischenspeicher

Ein Wetterdienst erhält mehrfach dieselbe Anfrage für einen Ort. Der Proxy liefert für fünf Minuten das gespeicherte Ergebnis. Danach fragt er erneut beim Dienst an. Ort und Maßeinheit müssen in den Schlüssel einfließen.

### Entfernter Dienst

Ein lokales Objekt übersetzt einen Methodenaufruf in eine Netzwerkanfrage und wandelt die Antwort zurück. Zeitüberschreitungen und Verbindungsfehler bleiben mögliche Ergebnisse, auch wenn die Methode wie ein lokaler Aufruf aussieht.

## Grenzen und Besonderheiten

Ein Proxy kontrolliert den Zugriff. Ein Decorator ergänzt das Ergebnis oder Verhalten. Wenn das Foto ohnehin immer sofort gebraucht wird, spart das verzögerte Laden hier nichts.

---

**Verwandt** · [[Decorator]] · [[Facade]]
