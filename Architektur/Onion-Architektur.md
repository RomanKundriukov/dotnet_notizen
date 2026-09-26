# Was ist Onion Architecture?

Der Begriff **Onion Architecture** („Zwiebelarchitektur“) wurde von **Jeffrey Palermo** im Jahr 2008 geprägt.

Die Grundidee besteht darin, eine Anwendung in mehrere **Schichten** aufzuteilen.

Dabei gibt es eine zentrale, unabhängige Schicht. Um diese herum liegen weitere Schichten, die von den inneren Schichten abhängig sein können.

```
┌─────────────────────────────────────┐
│          Äußere Schichten           │
│                                     │
│   ┌─────────────────────────────┐   │
│   │     Application Services    │   │
│   │                             │   │
│   │   ┌─────────────────────┐   │   │
│   │   │   Domain Services   │   │   │
│   │   │                     │   │   │
│   │   │  ┌───────────────┐  │   │   │
│   │   │  │ Domain Model  │  │   │   │
│   │   │  └───────────────┘  │   │   │
│   │   └─────────────────────┘   │   │
│   └─────────────────────────────┘   │
└─────────────────────────────────────┘
```

Die genaue Anzahl der Schichten kann je nach Anwendung unterschiedlich sein.

> [!IMPORTANT]  
> **Im Zentrum befindet sich das Domain Model.**
> 
> Äußere Schichten dürfen von inneren Schichten abhängen, aber nicht umgekehrt.

---

# Domain Model

Im Zentrum der Architektur befindet sich das **Domain Model**.

Dafür wird in der Solution ein Ordner `Domain` und darin ein Class-Library-Projekt angelegt:

```
OnionApp.Domain.Core
```

Beispiel für eine Domain-Klasse:

```
namespace OnionApp.Domain.Core
{
    public class Book
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public decimal Price { get; set; }
    }
}
```

Die Klasse `Book` gehört zum Domain Model.

---

# Domain Services

Die nächste Schicht enthält Interfaces, die mit dem Domain Model arbeiten.

Typischerweise gehören dazu Repository-Interfaces.

Dafür wird ein weiteres Class-Library-Projekt erstellt:

```
OnionApp.Domain.Interfaces
```

Dieses Projekt referenziert:

```
OnionApp.Domain.Core
```

Repository-Interface:

```
using System;
using System.Collections.Generic;
using OnionApp.Domain.Core;

namespace OnionApp.Domain.Interfaces
{
    public interface IBookRepository : IDisposable
    {
        IEnumerable<Book> GetBookList();
        Book GetBook(int id);
        void Create(Book item);
        void Update(Book item);
        void Delete(int id);
        void Save();
    }
}
```

Dieses Interface bildet die Domain-Services-Schicht und hängt vom Domain Model ab.

```
Domain.Interfaces
        │
        ▼
Domain.Core
```

---

# Grundregel der Abhängigkeiten

Die Zahl der Schichten ist nicht fest vorgeschrieben.

Entscheidend ist die Richtung der Abhängigkeiten:

```
Infrastructure
      │
      ▼
Application Services
      │
      ▼
Domain Services
      │
      ▼
Domain Model
```

> [!IMPORTANT]  
> Ein äußerer Layer darf einen inneren Layer kennen.
> 
> Ein innerer Layer soll den äußeren Layer jedoch nicht kennen.

---

# Application Services

Zwischen Domain Services und den äußeren Infrastruktur-Komponenten kann eine weitere Schicht liegen:

```
Application Services
```

Sie beschreibt Anwendungs- beziehungsweise Geschäftsprozesse.

Dafür wird ein Projekt angelegt:

```
OnionApp.Services.Interfaces
```

Beispiel:

```
using OnionApp.Domain.Core;

namespace OnionApp.Services.Interfaces
{
    public interface IOrder
    {
        void MakeOrder(Book book);
    }
}
```

`IOrder` beschreibt einen Bestellvorgang.

Auch dieses Projekt hängt vom Domain Model ab:

```
Services.Interfaces
        │
        ▼
Domain.Core
```

---

# Warum Interfaces im Inneren?

Die inneren Bereiche enthalten hauptsächlich:

- Domain-Klassen
- Interfaces
- Abstraktionen

Die konkreten technischen Implementierungen befinden sich außen.

Beispiel:

```
Innen:
IBookRepository

Außen:
BookRepository
```

Dadurch kennt die Domain nur die Abstraktion und nicht die konkrete Datenbanktechnik.

---

# Infrastructure Layer

Nun wird die äußere Schicht aufgebaut.

Dafür wird ein Ordner erstellt:

```
Infrastructure
```

Darin wird ein weiteres Class-Library-Projekt angelegt:

```
OnionApp.Infrastructure.Data
```

Dieses Projekt implementiert die Interfaces aus den inneren Schichten und verbindet sie mit dem konkreten Datenspeicher.

In der Quelle wird verwendet:

```
MS SQL Server
+
Entity Framework
```

Das Projekt referenziert:

```
OnionApp.Domain.Core
OnionApp.Domain.Interfaces
```

---

# Datenbankkontext

```
using System.Data.Entity;
using OnionApp.Domain.Core;

namespace OnionApp.Infrastructure.Data
{
    public class OrderContext : DbContext
    {
        public DbSet<Book> Books { get; set; }
    }
}
```

`OrderContext` stellt den Entity-Framework-Kontext dar.

Die Property:

```
public DbSet<Book> Books { get; set; }
```

repräsentiert die gespeicherten Bücher.

---

# Repository-Implementierung

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Data.Entity;
using OnionApp.Domain.Core;
using OnionApp.Domain.Interfaces;

namespace OnionApp.Infrastructure.Data
{
    public class BookRepository : IBookRepository
    {
        private OrderContext db;

        public BookRepository()
        {
            db = new OrderContext();
        }

        public IEnumerable<Book> GetBookList()
        {
            return db.Books.ToList();
        }

        public Book GetBook(int id)
        {
            return db.Books.Find(id);
        }

        public void Create(Book book)
        {
            db.Books.Add(book);
        }

        public void Update(Book book)
        {
            db.Entry(book).State = EntityState.Modified;
        }

        public void Delete(int id)
        {
            Book book = db.Books.Find(id);

            if (book != null)
            {
                db.Books.Remove(book);
            }
        }

        public void Save()
        {
            db.SaveChanges();
        }

        private bool disposed = false;

        public virtual void Dispose(bool disposing)
        {
            if (!disposed)
            {
                if (disposing)
                {
                    db.Dispose();
                }
            }

            disposed = true;
        }

        public void Dispose()
        {
            Dispose(true);
            GC.SuppressFinalize(this);
        }
    }
}
```

`BookRepository` implementiert `IBookRepository`.

```
Domain.Interfaces
      │
      │ definiert
      ▼
IBookRepository
      ▲
      │ implementiert
      │
Infrastructure.Data
      │
      ▼
BookRepository
```

---

# Externe Ressourcen

Datenbanken, Dateien und externe Webservices gelten als äußere Komponenten der Architektur.

Beispiele:

```
SQL Server
Dateisystem
REST API
externe Webservices
```

Sie sollen die zentrale Domain nicht bestimmen.

---

# Application Core

Die inneren Schichten lassen sich als **Application Core** betrachten:

```
Domain Model
Domain Services
Application Services
```

Diese enthalten vor allem fachliche Modelle und Abstraktionen.

Die äußeren Schichten enthalten konkrete technische Implementierungen.

---

# Gesamtstruktur des Beispiels

```
OnionApp
│
├── Domain
│   ├── OnionApp.Domain.Core
│   │   └── Book
│   └── OnionApp.Domain.Interfaces
│       └── IBookRepository
│
├── Services
│   └── OnionApp.Services.Interfaces
│       └── IOrder
│
└── Infrastructure
    └── OnionApp.Infrastructure.Data
        ├── OrderContext
        └── BookRepository
```

---

# Zentrale Idee

Die Onion Architecture trennt:

```
Fachlogik
```

von:

```
technischen Details
```

Die Domain soll möglichst unabhängig bleiben von:

```
Datenbank
UI
Framework
Dateisystem
externen Services
```

Die Abhängigkeiten zeigen nach innen:

```
UI / Infrastructure
        │
        ▼
Application
        │
        ▼
Domain
```

---

# Kurzfassung

> [!SUMMARY]  
> **Onion Architecture = Die Domain liegt im Zentrum, technische Details liegen außen.**

Die wichtigsten Regeln aus der Quelle:

```
1. Domain Model befindet sich im Zentrum.

2. Interfaces und fachliche Abstraktionen
   liegen in inneren Schichten.

3. Konkrete Implementierungen befinden
   sich in äußeren Schichten.

4. Äußere Schichten dürfen von inneren
   Schichten abhängen.

5. Innere Schichten sollen nicht von
   äußeren Schichten abhängen.

6. Datenbanken, Dateien und externe
   Services gelten als äußere Details.
```

### Merksatz

> **Die Abhängigkeiten zeigen nach innen – zur Domain.**