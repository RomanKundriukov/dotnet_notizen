# Liskovsches Substitutionsprinzip

[[Übersicht]] · [[Beschreibung|SOLID]] / Liskov Substitution Principle

> [!abstract] Untertypen verlässlich einsetzen
> Ein Untertyp muss alle Zusagen des Basistyps einhalten. Er darf keine strengeren Voraussetzungen verlangen und keine schwächeren Ergebnisse liefern.

## Verlässliche Zusagen bei Untertypen

Das Liskov Substitution Principle (LSP) betrifft das beobachtbare Verhalten. Wenn ein Aufrufer die Bedingungen des Basistyps erfüllt, muss der Untertyp dieselben Garantien bieten. Dazu gehören erlaubte Eingaben, zugesagte Ergebnisse und dauerhaft gültige Regeln des Objekts.

## C#-Ausschnitt

Ein veränderbares Rechteck verspricht unabhängig setzbare Seiten. Ein Quadrat, das beide Seiten gleichzeitig ändert, verletzt diese Zusage.

```csharp
rectangle.Width = 5;
rectangle.Height = 4;
Debug.Assert(rectangle.Area == 20);
```

## Weitere Einsatzsituationen

### Bankkonto

Ein Vertrag erlaubt jede positive Einzahlung. Ein Spezialkonto lehnt Beträge unter 100 Euro ab. Damit verschärft es die Vorbedingung. Ein gemeinsamer Vertrag kann stattdessen ausdrücklich ein Prüfergebnis vorsehen, sofern alle Aufrufer Ablehnungen berücksichtigen.

### Dateispeicher

Ein Speicher verspricht nach erfolgreichem Speichern den sofortigen Lesezugriff. Ein verzögert synchronisierender Dienst verletzt diese Zusage, falls ein sofortiger Leseversuch scheitern kann. Identische Methodennamen reichen für Austauschbarkeit nicht aus.

## Grenzen und Besonderheiten

Gemeinsame Vertragstests prüfen die Zusagen für jeden Untertyp. Wenn nur die Fläche benötigt wird, können beide Formen ein gemeinsames IShape mit lesbarer Fläche anbieten.

---

**Verwandt** · [[Interface-Segregation-Prinzip]] · [[Open-Closed-Prinzip]]
