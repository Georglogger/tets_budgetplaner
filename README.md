# Budgetplanungs-Software (MVP)

Eine moderne, cloud-basierte Budgetplanungs-Software mit Go-Backend und Svelte-Frontend.

## 🚀 Features

### MVP-Funktionen
- ✅ **Budget-Verwaltung**: Erstellen, Bearbeiten und Verwalten von Budgets
- ✅ **Flexible Budget-Zeilen**: Schlüssel-Wert-Paare für maximale Flexibilität
- ✅ **CSV-Import**: Import von Ist-Daten aus CSV-Dateien
- ✅ **Plan-Ist-Vergleich**: Visualisierung von Abweichungen
- ✅ **Dashboard**: Übersichtliche Darstellung von Budget-KPIs
- ✅ **Kategorien-Zusammenfassung**: Aggregierte Ansicht nach Kategorien

### Geplante Features (Post-MVP)
- 🔄 Szenario-Planung (What-If-Analysen)
- 🔄 Treiberbasierte Modelle mit Rule Engine
- 🔄 ERP/CRM/HR-Integrationen
- 🔄 Rollierende Budgets & Forecasts
- 🔄 Benutzer-Authentifizierung & Rollen
- 🔄 Erweiterte Dashboards mit Pivot-Ansichten

## 📋 Technologie-Stack

### Backend
- **Go 1.21+** - Moderne, performante Backend-Sprache
- **Gin** - Web-Framework für RESTful APIs
- **PostgreSQL** - Relationale Datenbank mit JSONB-Support
- **UUID** - Universelle IDs für Datensätze

### Frontend
- **Svelte** - Reaktives Frontend-Framework
- **Vite** - Schneller Build-Tool
- **Native CSS** - Keine zusätzlichen UI-Bibliotheken

## 🏗️ Projektstruktur

```
budgetplan/
├── backend/
│   ├── database/
│   │   ├── db.go          # Datenbankverbindung
│   │   └── schema.sql     # Datenbank-Schema
│   ├── handlers/
│   │   ├── budget_handler.go   # Budget-CRUD-Operationen
│   │   ├── import_handler.go   # CSV-Import
│   │   └── report_handler.go   # Berichts-APIs
│   ├── models/
│   │   └── models.go      # Datenmodelle
│   ├── main.go            # API-Server
│   ├── go.mod             # Go-Dependencies
│   └── .env.example       # Beispiel-Konfiguration
└── frontend/
    ├── src/
    │   ├── lib/
    │   │   └── api.js     # API-Client
    │   ├── routes/
    │   │   ├── BudgetList.svelte     # Budget-Übersicht
    │   │   ├── BudgetForm.svelte     # Budget-Formular
    │   │   ├── Dashboard.svelte      # Dashboard
    │   │   └── ImportActuals.svelte  # Import-Seite
    │   └── App.svelte     # Haupt-App mit Routing
    ├── package.json
    └── .env.example
```

## 🚦 Setup & Installation

### Voraussetzungen
- Go 1.21 oder höher
- Node.js 18 oder höher
- PostgreSQL 12 oder höher

### 1. Datenbank einrichten

```bash
# PostgreSQL-Datenbank erstellen
createdb budgetplan

# Schema importieren
psql budgetplan < backend/database/schema.sql
```

### 2. Backend starten

```bash
cd backend

# Dependencies installieren
go mod download

# Umgebungsvariablen konfigurieren
cp .env.example .env
# .env bearbeiten und Datenbankzugangsdaten anpassen

# Server starten
go run main.go
```

Der Backend-Server läuft nun auf `http://localhost:8080`

### 3. Frontend starten

```bash
cd frontend

# Dependencies installieren
npm install

# Umgebungsvariablen konfigurieren
cp .env.example .env

# Development-Server starten
npm run dev
```

Das Frontend ist nun verfügbar unter `http://localhost:5173`

## 📊 Datenmodell

### Budget
- Haupt-Entität für Budgetpläne
- Enthält Periode, Status, Metadaten

### BudgetLine
- Flexible Budget-Zeilen mit Kategorie/Unterkategorie
- Unterstützt Treiber-basierte Planung
- JSONB-Attribut-Feld für beliebige Metadaten

### Actual
- Ist-Daten aus verschiedenen Quellen (CSV, ERP, etc.)
- Zeitstempel für Tracking
- Referenz zum Budget

### Scenario (Post-MVP)
- What-If-Analysen
- Parametrisierte Szenarien

### Rule (Post-MVP)
- Treiberbasierte Berechnungsregeln
- Formel-Engine für dynamische Budgets

## 🔌 API-Endpunkte

### Budgets
- `POST /api/v1/budgets` - Budget erstellen
- `GET /api/v1/budgets` - Alle Budgets abrufen
- `GET /api/v1/budgets/:id` - Einzelnes Budget abrufen
- `PUT /api/v1/budgets/:id` - Budget aktualisieren
- `DELETE /api/v1/budgets/:id` - Budget löschen

### Budget-Zeilen
- `POST /api/v1/budget-lines` - Budget-Zeile erstellen
- `GET /api/v1/budgets/:budgetId/lines` - Budget-Zeilen abrufen

### Import
- `POST /api/v1/budgets/:budgetId/import/actuals` - CSV-Import von Ist-Daten
- `GET /api/v1/budgets/:budgetId/actuals` - Ist-Daten abrufen

### Reports
- `GET /api/v1/budgets/:budgetId/reports/plan-actual` - Plan-Ist-Vergleich
- `GET /api/v1/budgets/:budgetId/reports/category-summary` - Kategorien-Zusammenfassung

## 📁 CSV-Import-Format

Die CSV-Datei für den Import muss folgende Spalten enthalten:

```csv
category,subcategory,amount,date
Personal,Gehälter,50000.00,2025-01-01
Marketing,Online-Werbung,10000.00,2025-01-15
IT,Softwarelizenzen,5000.00,2025-01-20
```

- **category**: Kategorie (z.B. "Personal", "Marketing")
- **subcategory**: Unterkategorie (optional, z.B. "Gehälter")
- **amount**: Betrag als Dezimalzahl
- **date**: Datum im Format YYYY-MM-DD

## 🛣️ Roadmap

### Phase 1: MVP ✅
- [x] Grundlegende Budget-Verwaltung
- [x] CSV-Import von Ist-Daten
- [x] Plan-Ist-Vergleich
- [x] Basis-Dashboard

### Phase 2: Erweiterte Planung
- [ ] Szenario-Planung (What-If)
- [ ] Treiberbasierte Modelle
- [ ] Rule Engine für Berechnungen
- [ ] Rollierende Budgets

### Phase 3: Integration & Collaboration
- [ ] ERP-Integration (SAP, Dynamics)
- [ ] HR-System-Integration
- [ ] Kollaborations-Features (Kommentare, Workflows)
- [ ] Genehmigungs-Prozesse

### Phase 4: Enterprise Features
- [ ] Benutzer-Authentifizierung & Rollen
- [ ] Audit-Protokolle
- [ ] Multi-Tenant-Fähigkeit
- [ ] Erweiterte Berechtigungen

## 🔒 Sicherheit

- CORS-Middleware aktiviert
- Umgebungsvariablen für sensible Daten
- SQL-Parameter-Binding gegen SQL-Injection
- (Post-MVP: JWT-Authentifizierung, RBAC)

## 📝 Lizenz

Dieses Projekt ist ein Proof of Concept für eine moderne Budgetplanungs-Software.

## 🤝 Beitragen

Dieses Projekt befindet sich im MVP-Stadium. Feedback und Verbesserungsvorschläge sind willkommen!
