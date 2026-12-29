# Proxy

[[Übersicht]] · Strukturmuster

> [!abstract] Zugriff auf ein Objekt steuern
> Ein Proxy bietet dieselbe Schnittstelle wie das Ziel und entscheidet, wann er einen Aufruf weiterleitet.

## Beispiel in C#

Eine Galerie lädt ein großes Bild erst beim ersten Anzeigen. Weitere Aufrufe verwenden das geladene Bild.

```csharp
class ImageProxy(string path) : IImage
{
    private LargeImage? image;
    public void Show() => (image ??= new LargeImage(path)).Show();
}
```

## Worauf es ankommt

Bei parallelen Aufrufen kann das Bild mehrfach geladen werden. Lazy<T> eignet sich für eine synchronisierte Initialisierung.

---

**Verwandt** · [[Decorator]] · [[Facade]]
