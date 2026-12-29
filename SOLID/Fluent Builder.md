# Fluent Builder

[[Übersicht]] · Erzeugungsmuster

> [!abstract] Objekte mit lesbaren Aufrufketten erzeugen
> Jeder Konfigurationsschritt liefert einen Builder zurück. `Build()` schließt die Erstellung ab.

## Beispiel in C#

Für ein Benutzerkonto setzt du Pflichtwerte und optionale Angaben in einer lesbaren Reihenfolge.

```csharp
var user = new UserBuilder()
    .WithName("Ada")
    .WithEmail("ada@example.org")
    .Build();
```

## Worauf es ankommt

Eine typische Methode setzt ein Feld und gibt this zurück. Prüfe im letzten Schritt, ob das Objekt gültig ist. Bei wenigen Feldern reicht ein Objektinitialisierer.

---

**Verwandt** · [[Builder]] · [[Prototype]]
