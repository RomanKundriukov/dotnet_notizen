# Fluent Builder

[[Übersicht]] · Erzeugungsmuster

> [!abstract] Objekte mit lesbaren Aufrufketten erzeugen
> Jeder Konfigurationsschritt liefert einen Builder zurück. `Build()` schließt die Erstellung ab.

## Lesbare Konfiguration in mehreren Schritten

Bei vielen ähnlich typisierten Parametern ist am Aufruf schwer zu erkennen, wofür ein Wert steht. Ein Fluent Builder benennt jeden Schritt. Die Rückgabe des Builders ermöglicht den nächsten Aufruf direkt am bisherigen Ergebnis. Erst Build erzeugt das Zielobjekt.

## C#-Ausschnitt

Beim Anlegen eines Benutzerkontos benennen die Methoden die einzelnen Angaben.

```csharp
var user = new UserBuilder()
    .WithName("Ada")
    .WithEmail("ada@example.org")
    .Build();
```

## Weitere Einsatzsituationen

### Testdaten

Eine Standardbestellung enthält gültige Ausgangswerte. Ein Test verändert mit WithQuantity(0) genau den relevanten Wert. Für Tests ungültiger Eingaben darf der Builder diesen Fall nicht versehentlich normalisieren.

### Suchfilter

Eine Suche kombiniert InCategory, BelowPrice und SortBy. Jeder Schritt ergänzt Angaben. Build kann prüfen, ob eine Untergrenze größer als die Obergrenze ist. Die Verkettung allein erzwingt diese Prüfung nicht.

## Grenzen und Besonderheiten

Eine typische Methode setzt ein Feld und gibt this zurück. Im letzten Schritt prüft der Builder die Gültigkeit. Bei wenigen Feldern reicht ein Objektinitialisierer.

---

**Verwandt** · [[Builder]] · [[Prototype]]
