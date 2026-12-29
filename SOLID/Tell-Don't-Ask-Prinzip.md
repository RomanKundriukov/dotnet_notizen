# Tell-Don't-Ask-Prinzip

[[Übersicht]] · Entwurfsprinzipien

> [!abstract] Entscheidungen bei den zugehörigen Daten lassen
> Gib einem Objekt einen fachlichen Auftrag. Es kennt seinen Zustand und kann selbst prüfen, ob die Aktion zulässig ist.

## Entscheidungen beim zuständigen Objekt

Wenn mehrere Aufrufer dieselben Felder auslesen, dieselbe Bedingung prüfen und danach Werte zurückschreiben, verteilen sich die Regeln über die Anwendung. Ein fachlicher Methodenaufruf fasst Prüfung und Zustandsänderung am Objekt zusammen. So lässt sich eine geänderte Regel zentral umsetzen.

## C#-Ausschnitt

Der Aufrufer müsste Weckzeit und Aktivierung auslesen, um den Alarm auszulösen. Der Wecker kann diese Regel selbst anwenden.

```csharp
public void Tick(DateTime now)
{
    if (!enabled) return;
    if (now < alarmTime) return;
    enabled = false;
    Ring();
}
```

## Weitere Einsatzsituationen

### Lagerbestand

Kasse und Webshop rufen Reserve(3) auf. Der Bestand prüft die Menge und lehnt eine unzulässige Reservierung ab. Bei gleichzeitigen Datenbankzugriffen ist zusätzlich eine atomare Aktualisierung erforderlich.

### Bankkonto

Withdraw prüft Betrag und verfügbaren Rahmen vor der Abbuchung. Die Kontoübersicht darf weiterhin den Saldo lesen. Sie benötigt lediglich die Information und trifft keine Abbuchungsentscheidung.

## Grenzen und Besonderheiten

Lesende Abfragen für Berichte und Anzeigen bleiben sinnvoll. Ein Warnsignal ist dieselbe Entscheidungslogik an mehreren Aufrufstellen.

---

**Verwandt** · [[State]] · [[Prinzip der einzigen Verantwortlichkeit]]
