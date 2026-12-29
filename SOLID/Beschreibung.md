# SOLID

[[Übersicht]] · Entwurfsprinzipien

Welches Problem tritt im Code auf? Die fünf Prinzipien helfen dir, die Ursache einzugrenzen.

### S · [[Prinzip der einzigen Verantwortlichkeit|Single Responsibility]]

Ändert sich dieselbe Klasse wegen fachlich unabhängiger Anforderungen?

### O · [[Open-Closed-Prinzip|Open/Closed]]

Musst du für jede neue Variante mehrere bestehende Fallunterscheidungen ändern?

### L · [[Liskovsches Substitutionsprinzip|Liskov Substitution]]

Scheitert ein Test des Basistyps, sobald du einen Untertyp einsetzt?

### I · [[Interface-Segregation-Prinzip|Interface Segregation]]

Müssen Implementierungen Methoden anbieten, die sie nie sinnvoll ausführen können?

### D · [[Dependency-Inversion-Prinzip|Dependency Inversion]]

Kennt die Fachlogik konkrete Datenbank- oder Ausgabeklassen?

> [!tip] Anwendung
> Beginne mit einer konkreten Änderung, die heute schwierig ist. Prüfe danach, ob der nächste vergleichbare Fall einfacher wird.
