# Interface-Segregation-Prinzip

[[Übersicht]] · [[Beschreibung|SOLID]] / Interface Segregation Principle

> [!abstract] Schnittstellen nach Bedarf aufteilen
> Clients sollen nur von den Operationen abhängen, die sie tatsächlich brauchen.

## Beispiel in C#

SMS und E-Mail können Text versenden. Nur der E-Mail-Client braucht Anhänge. Er kann beide Verträge implementieren.

```csharp
interface ITextSender { void Send(string text); }
interface IAttachmentSender { void SendFile(string path); }
```

## Worauf es ankommt

Wenn eine SMS-Klasse bei SendFile immer NotSupportedException wirft, prüfe den Zuschnitt der Schnittstelle. Gruppiere zusammen genutzte Methoden.

---

**Verwandt** · [[Liskovsches Substitutionsprinzip]] · [[Abstrakte Klassen vs. Interfaces in Csharp|Abstrakte Klassen vs. Interfaces in C#]]
