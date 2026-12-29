# Interface-Segregation-Prinzip

[[Übersicht]] · [[Beschreibung|SOLID]] / Interface Segregation Principle

> [!abstract] Schnittstellen nach Bedarf aufteilen
> Clients sollen nur von den Operationen abhängen, die sie tatsächlich brauchen.

## Kleine Verträge aus Sicht der Nutzer

Ein gemeinsames Interface für Lesen, Schreiben und Löschen zwingt selbst reine Leser zur Abhängigkeit von Änderungsoperationen. Das Interface Segregation Principle (ISP) trennt solche Rollen. Eine konkrete Klasse kann weiterhin mehrere Rollen gleichzeitig übernehmen.

## C#-Ausschnitt

SMS und E-Mail können Text versenden. Nur der E-Mail-Client braucht Anhänge. Er kann beide Verträge implementieren.

```csharp
interface ITextSender { void Send(string text); }
interface IAttachmentSender { void SendFile(string path); }
```

## Weitere Einsatzsituationen

### Datenzugriff

Ein Bericht benötigt nur Suchfunktionen. Ein Bearbeitungsdialog benötigt zusätzlich Speichern. Getrennte Verträge machen sichtbar, welche Operationen der jeweilige Aufrufer verwendet. Eine Berechtigungsprüfung bleibt trotzdem erforderlich.

### Bürogeräte

Ein einfacher Drucker kann drucken, ein Multifunktionsgerät zusätzlich scannen. Getrennte Verträge für Druck und Scan ersparen dem einfachen Modell eine Scan-Methode, die immer fehlschlägt.

## Grenzen und Besonderheiten

Eine SMS-Klasse, die bei SendFile immer NotSupportedException wirft, deutet auf einen zu breiten Vertrag hin. Gemeinsam verwendete Methoden können in einer Schnittstelle bleiben.

---

**Verwandt** · [[Liskovsches Substitutionsprinzip]] · [[Abstrakte Klassen vs. Interfaces in Csharp|Abstrakte Klassen vs. Interfaces in C#]]
