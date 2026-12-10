# Mini Ticket-System (CRU statt CRUD)

Ein schlankes, webbasiertes Ticket-System auf Basis von **PHP**, **MySQL/MariaDB (PDO)** und modernem **CSS (Grid & Dark/Light Mode)**. 
Die Anwendung setzt bewusst das **CRU-Prinzip** (*Create, Read, Update*) um – Tickets werden angelegt, eingesehen und aktualisiert, aber nicht gelöscht, um eine lückenlose Nachvollziehbarkeit zu gewährleisten.

## Features

- **Tickets erstellen (Create):** Neue Tickets mit Titel, Beschreibung und Priorität (`Niedrig`, `Mittel`, `Hoch`, `Kritisch`) anlegen.
- **Dashboard & Übersicht (Read):** Alle Tickets in absteigender Reihenfolge anzeigen, inklusive farblicher Kennzeichnung von Priorität und Status (`Neu`, `In Bearbeitung`, `Geschlossen`).
- **Tickets bearbeiten (Update):** Bestehende Tickets über eine eigene Bearbeitungsansicht (`edit.php`) aktualisieren.
- **Sichere Datenbankanbindung:** Nutzt PHP `PDO` mit Prepared Statements sowie `htmlspecialchars()` zum Schutz vor SQL-Injection und XSS.
- **Responsives UI & Dark Mode:** Zweispaltiges CSS-Grid-Layout mit automatischer Anpassung an das System-Farbschema (`prefers-color-scheme: light/dark`) und mobile Viewports.

## Voraussetzungen

- **Webserver:** Apache oder Nginx (z. B. über XAMPP, Laragon oder Docker)
- **PHP:** Version 8.0 oder höher (wegen Union Types `array|false`) mit aktivierter `pdo_mysql`-Erweiterung
- **Datenbank:** MySQL oder MariaDB

## Installation & Einrichtung

1. **Repository klonen:**
   ```bash
 git clone https://github.com/ScalRise/Ticket-System.git
   cd Ticket-System
   ```

2. **Datenbank anlegen:**
   - Öffne phpMyAdmin oder dein MySQL-CLI-Tool und führe die beiliegende SQL-Datei aus, um die Datenbank `ticket_system` sowie die Tabelle `tickets` anzulegen:
     ```bash
     mysql -u root -p < database.sql
     ```
     *(Hinweis: Pass den Dateinamen ggf. an deine `.sql`-Datei an.)*

3. **Datenbankzugang prüfen (`inc/config.php`):**
   - Passe bei Bedarf die Zugangsdaten in `inc/config.php` an deine lokale Umgebung an:
     ```php
     const DB_HOST = 'localhost';
     const DB_NAME = 'ticket_system';
     const DB_USER = 'root';
     const DB_PASS = '';
     ```

4. **Anwendung starten:**
   - Lege den Projektordner in dein Webserver-Verzeichnis (z. B. `htdocs`) und rufe `http://localhost/DEIN-ORDNER/public/index.php` im Browser auf.

## Projektstruktur

```text
├── app/                       # Öffentlich erreichbares Web-Verzeichnis
│   ├── index.php              # Hauptansicht: Formular & Ticket-Liste
│   ├── edit.php               # Bearbeitungsformular für einzelne Tickets
│   └── assets/
│       ├── css/
│       │   └── style.css      # Styling inkl. Light/Dark Mode & Responsive Grid
│       └── js/
│           └── app.js         # Clientseitige Interaktionen & UI-Logik
├── inc/
│   ├── config.php             # Datenbank-Konstanten (Host, Name, User, Passwort)
│   ├── database.php           # Singleton-PDO-Verbindung (UTF-8 / utf8mb4)
│   ├── functions.php          # CRU-Funktionen (createTicket, getTickets, getTicketById, updateTicket)
│   ├── header.php             # HTML-Kopfbereich & Navigation
│   └── footer.php             # HTML-Fußbereich
└── sql/
    └── database.sql           # SQL-Skript zum Erstellen der Datenbank & Tabelle
```

