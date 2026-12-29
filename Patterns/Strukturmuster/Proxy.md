# Proxy

[[Roadmap]] · Lektion 6 von 23 · Strukturmuster

> [!abstract] Zugriff auf ein Objekt steuern
> Ein Proxy bietet dieselbe Schnittstelle wie das Ziel und entscheidet, wann er einen Aufruf weiterleitet.

## Wann soll ein teures Objekt wirklich entstehen?

Eine Galerie hat tausend Einträge. Wenn jeder Eintrag sofort das Originalbild lädt, wartet der Nutzer auch auf Bilder, die er nie öffnet. Würde jede Ansicht selbst prüfen, ob schon geladen wurde, wäre dieselbe Logik mehrfach vorhanden.

Ein Proxy ist ein Stellvertreter. Die Ansicht kann ihn wie ein Bild aufrufen. Erst bei Bedarf besorgt er das echte Bild. Hier übernimmt Lazy<T> die einmalige Erzeugung beim ersten Zugriff auf Value.

## Zum Ausprobieren

Welche Ausgabe erwartest du?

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

> [!example]- Ausgabe anzeigen
> `Galerie bereit`
>
> `Laden`
>
> `Anzeigen`
>
> `Anzeigen`

## Schritt für Schritt

1. Der Konstruktor des Proxys speichert die Erzeugungsfunktion. Noch existiert kein Photo.
2. Der erste Zugriff auf Value erzeugt das Foto. Sein Konstruktor simuliert das Laden durch eine Ausgabe.
3. Der zweite Zugriff liefert dasselbe Foto. Show läuft erneut, der Konstruktor bleibt diesmal aus.

## Worauf es ankommt

Ein Proxy kontrolliert den Zugriff. Ein Decorator ergänzt das Ergebnis oder Verhalten. Wenn das Foto ohnehin immer sofort gebraucht wird, spart das verzögerte Laden hier nichts.

## Mini-Aufgabe

Wie oft erscheint Laden, wenn zwei verschiedene ImageProxy-Objekte jeweils einmal Show aufrufen?

> [!success]- Lösung vergleichen
> Zweimal. Jeder Proxy besitzt ein eigenes Lazy-Objekt. Für die gemeinsame Nutzung über mehrere Proxys bräuchtest du etwa einen gemeinsamen Cache pro Bildpfad.

---

**Verwandt** · [[Decorator]] · [[Facade]]

[[Decorator|← Decorator]] · [[Roadmap|Lernpfad]] · [[Facade|Facade →]]
