# Binäre Suche (Binary Search)

[[Übersicht]] · Algorithmen · Python

> [!abstract] Grundidee
> Die binäre Suche vergleicht den gesuchten Wert mit dem mittleren Element einer **aufsteigend sortierten Liste**. Nach jedem erfolglosen Vergleich bleibt höchstens die Hälfte des bisherigen Suchbereichs übrig. Die Funktion liefert den **Index** eines Treffers oder `None`, falls der Wert fehlt.

## Warum die Sortierung entscheidend ist

Eine lineare Suche prüft die Elemente der Reihe nach. Bei einer Million Einträgen kann sie alle eine Million prüfen müssen. Die binäre Suche benötigt für dieselbe Anzahl höchstens **20 Schritte**, sofern die Daten bereits sortiert sind und der Zugriff über einen Index direkt möglich ist.

Der Grund liegt in der Reihenfolge. Steht in der Mitte eine **5**, können links davon nur Werte kleiner oder gleich 5 stehen. Bei der Suche nach **7** scheiden deshalb die 5 und alle Elemente links davon gemeinsam aus.

In der unsortierten Liste `[7, 2, 5, 8, 9]` steht ebenfalls eine 5 in der Mitte. Dieselbe Entscheidung würde hier die 7 ganz links ausschließen. Der Algorithmus könnte also `None` liefern, obwohl der Wert vorhanden ist.

## Implementierung in Python

Quelldatei · [Code.py](Code.py)

```python
def binary_search(list, item):
    low = 0
    high = len(list) - 1

    while low <= high:
        mid = (low + high) // 2
        guess = list[mid]
        if guess == item:
            return mid
        elif guess > item:
            high = mid - 1
        else:
            low = mid + 1
    return None

my_list = [1,2,3,4,5,6,7,8,9,10]

print(binary_search(my_list, 7))
```

> [!example] Ausgabe
> `6` – Die 7 ist das siebte Element. Da Python ab 0 zählt, hat sie den Index 6.

## Wie sich der Suchbereich verändert

`low` und `high` sind die Indizes des ersten und letzten noch möglichen Treffers. Beide Grenzen gehören zum Suchbereich. Bei zehn Elementen reicht er anfangs von 0 bis 9.

`mid = (low + high) // 2` berechnet den mittleren Index. Die Ganzzahldivision `//` rundet ab. Bei zwei mittleren Positionen fällt die Wahl damit auf die linke. Erst `guess = list[mid]` liest den **Wert** an diesem Index.

| Schritt | `low` | `high` | `mid` | Wert `guess` | Entscheidung für `item = 7` |
| --- | ---: | ---: | ---: | ---: | --- |
| 1 | 0 | 9 | 4 | 5 | 5 ist zu klein. Weiter ab Index 5. |
| 2 | 5 | 9 | 7 | 8 | 8 ist zu groß. Weiter bis Index 6. |
| 3 | 5 | 6 | 5 | 6 | 6 ist zu klein. Weiter ab Index 6. |
| 4 | 6 | 6 | 6 | 7 | Treffer. Rückgabe von Index 6. |

Die Liste bleibt unverändert. Nur die beiden Grenzen verschieben sich. Nach jedem Schritt gilt weiterhin, dass ein vorhandener Treffer im verbleibenden Bereich liegen muss.

### Warum genau diese Schleifenbedingungen?

- **`low <= high`** schließt den letzten Kandidaten ein. Mit `low < high` würde im Beispiel der vierte Schritt ausfallen und die vorhandene 7 übersehen.
- **`mid + 1` und `mid - 1`** entfernen die geprüfte Mitte. Bei den Grenzen 5 und 6 ergibt sich `mid = 5`. Eine Zuweisung von `low = mid` würde hier dieselbe Mitte endlos erneut prüfen.
- **`low > high`** bedeutet, dass kein Kandidat mehr übrig ist. Erst dann endet die Schleife ohne Treffer.

## Beispiel ohne Treffer

Bei `binary_search([2, 4, 6, 8], 5)` liegt der gesuchte Wert zwischen zwei Einträgen.

1. Die Mitte liegt bei Index 1. Der Wert 4 ist zu klein. Damit steigt `low` auf 2.
2. Zwischen Index 2 und 3 liegt die abgerundete Mitte bei 2. Der Wert 6 ist zu groß. Damit sinkt `high` auf 1.
3. Jetzt gilt `2 > 1`. Der Suchbereich ist leer und die Funktion liefert `None`.

## Sonderfälle in Python

| Aufruf | Ergebnis | Begründung |
| --- | --- | --- |
| `binary_search([], 7)` | `None` | `high` ist von Anfang an −1. Die Schleife startet nie. |
| `binary_search([7], 7)` | `0` | Das einzige Element liegt am ersten Index. |
| `binary_search([1, 3, 3, 3, 9], 3)` | `2` | Die Mitte ist ein Treffer. Der erste Treffer läge bei Index 1. |

> [!warning] Index 0 ist ein gültiger Treffer
> Python behandelt `0` in einer Bedingung als falsch. Deshalb ist `if index is not None:` die passende Prüfung. Ein einfaches `if index:` würde einen Treffer an erster Stelle übersehen.

Der Parameter `list` verdeckt innerhalb der Funktion den eingebauten Python-Typ `list`. Das Beispiel funktioniert trotzdem. Ein Name wie `values` hält den Typnamen frei.

## Laufzeit und Speicher

| Fall | Aufwand | Erklärung |
| --- | --- | --- |
| Bester Fall | O(1) | Der erste Vergleich trifft. |
| Schlechtester Fall | O(log n) | Jeder weitere Schritt halbiert den Suchbereich. |
| Zusätzlicher Speicher | O(1) | Die iterative Funktion verschiebt Indizes und erzeugt keine Teillisten. |

Bei einer Verdopplung der Listengröße steigt die maximale Zahl der Schritte nur um eins. Die Angaben setzen voraus, dass ein Vergleich und ein Indexzugriff jeweils konstanten Aufwand haben. Eine vorherige Sortierung ist darin nicht enthalten.

## Typische Einsatzsituationen

**Artikelnummern in einem Katalog.** Ein bereits nach Nummern sortierter Katalog wird häufig durchsucht. Die binäre Suche findet die Position eines Artikels direkt in dieser Reihenfolge. Für eine einmalige Suche in einer unsortierten Liste ist ein linearer Durchlauf meist günstiger als vorheriges Sortieren.

**Messwerte nach Zeitstempel.** Für eine Auswertung ab 12 Uhr ist der erste Messwert ab 12 Uhr relevant, auch wenn erst um 12:03 Uhr gemessen wurde. Dafür eignet sich eine Variante der binären Suche, die die erste passende Position bestimmt. Die Funktion oben sucht dagegen eine exakte Übereinstimmung.

```python
from bisect import bisect_left

zeiten = ["11:50", "11:58", "12:03", "12:10"]
index = bisect_left(zeiten, "12:00")
if index < len(zeiten):
    print(zeiten[index])  # 12:03
```

`bisect_left` liefert die erste Position, an der der Suchwert eingefügt werden könnte, ohne die Sortierung zu verletzen. Liegt der Suchwert hinter allen Einträgen, entspricht die Position der Listenlänge. Die Prüfung vor dem Zugriff verhindert dann einen Indexfehler.
