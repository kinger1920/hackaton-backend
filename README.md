# BauAssist – AI Site Manager Assistant

BauAssist unterstützt Bauleiter bei der Baustellendokumentation: Notizen und Diktate werden zu strukturierten Informationen, Tagesberichte und Bauzeitenpläne lassen sich auswerten, und aus Abweichungen können überprüfbare Entwürfe für formelle Schreiben entstehen.

> **Wichtig:** BauAssist ist eine Dokumentations- und Formulierungshilfe, keine Rechtsberatung. KI-generierte Inhalte sind Entwürfe und müssen vor Verwendung von einer verantwortlichen Person geprüft und freigegeben werden. Die Anwendung versendet Schreiben nicht autonom.

## Funktionen

- **Erfassen:** Baustellennotizen per Text oder Sprache; Sprachtranskription über Groq, wenn ein API-Key konfiguriert ist.
- **Berichte und Auswertung:** Tagesberichte, Fortschritt je Planaufgabe sowie Soll-Ist- und Verzugsanalyse.
- **Schreiben:** Bearbeitbare Entwürfe für Behinderungs-, Mehrkosten-, Bedenken- und Mängelanzeigen.
- **Baustellenorganisation:** Projekte, Firmen, Verträge, Bauzeitenpläne, Termine, Fotos und Mängel verwalten.
- **Zusammenfassen und fragen:** Projektbezogene Zusammenfassungen und ein Assistent mit nachvollziehbaren Quellen.
- **Export:** Berichte, Mängellisten und Schreiben als Word-Datei; PDF-Export mit installierter Pango-Systembibliothek.
- **Mobil nutzbar:** Responsive Oberfläche mit mobiler Navigation und schneller Aufnahme.

## Projektstruktur

```text
.
├── backend/       # FastAPI-API, SQLModel-Datenbank, KI-/Offline-Dienste und Tests
├── frontend/      # React-, TypeScript- und Vite-Webanwendung
├── API_CONTRACT.md
├── Dockerfile     # Baut Frontend und Backend in ein gemeinsames Image
└── render.yaml    # Render-Deployment als Blueprint
```

## Voraussetzungen

- Python **3.15 oder neuer** und [uv](https://docs.astral.sh/uv/)
- Node.js und npm
- Optional für KI-Funktionen: eigener [Groq API-Key](https://console.groq.com/keys)
- Optional für PDF-Export: Pango (unter macOS z. B. `brew install pango`; Linux/Docker benötigt `libpango-1.0-0` und `libpangoft2-1.0-0`)

## Lokal starten

1. Für KI-Funktionen eine lokale Konfigurationsdatei anlegen und den eigenen Key eintragen. Ohne Key startet die Anwendung im Offline-Modus mit regelbasierten Funktionen:

   ```bash
   cp backend/.env.example backend/.env
   ```

   `GROQ_API_KEY` in `backend/.env` setzen. Die Datei enthält Secrets und darf nicht committet oder weitergegeben werden.

2. Backend starten:

   ```bash
   cd backend
   uv sync
   ./scripts/dev.sh
   ```

   API und interaktive Dokumentation: <http://localhost:8000/docs>. Der Healthcheck unter <http://localhost:8000/health> zeigt unter anderem, ob PDF-Export verfügbar ist.

3. In einem zweiten Terminal Frontend starten:

   ```bash
   cd frontend
   npm install
   npm run dev
   ```

   Vite zeigt die lokale Frontend-Adresse im Terminal an (standardmäßig <http://localhost:5173>). Bei lokaler Entwicklung verbindet sich das Frontend automatisch mit dem Backend unter Port 8000. Nur bei einer abweichenden API-Adresse `frontend/.env.example` nach `frontend/.env.local` kopieren und `VITE_API_URL` anpassen. Dort keine Secrets eintragen: `VITE_`-Werte werden im Browser veröffentlicht.

## Demo-Daten und Datenbank

Die Anwendung verwendet standardmäßig SQLite. Für eine separate Demo-Datenbank zuerst eine Kopie anlegen und in `backend/.env` deren absoluten Pfad konfigurieren:

```bash
cp backend/data/site_assistant.db ~/bauassist-demo.db
cd backend
DATABASE_URL=sqlite:////home/<benutzername>/bauassist-demo.db uv run python scripts/seed_reports.py
```

Dieselbe `DATABASE_URL` in `backend/.env` eintragen, damit auch der Entwicklungsserver diese Datenbank verwendet.

**Achtung:** Das Skript kann ohne `DATABASE_URL` die standardmäßige lokale Datenbank verwenden. Den Demo-Reset (`POST /api/demo/reset`) nur in einer entbehrlichen Demo-Datenbank ausführen: Er löscht sämtliche Daten dieser Datenbank und lädt den Demo-Stand neu. Für Umgebungen mit echten Daten `DEMO_RESET_ENABLED=false` setzen.

## Entwicklung und Tests

Backend-Tests:

```bash
cd backend
uv run pytest
```

Frontend-Produktionsbuild:

```bash
cd frontend
npm run build
```

## Deployment

Das Dockerfile baut das Frontend und liefert es zusammen mit der FastAPI-Anwendung unter einer Adresse aus:

```bash
docker build -t bauassist .
docker run --rm -p 8000:8000 --env-file backend/.env bauassist
```

Danach ist die Anwendung unter <http://localhost:8000> und die API-Dokumentation unter <http://localhost:8000/docs> erreichbar. `GROQ_API_KEY` und andere Secrets ausschließlich als Umgebungsvariablen der Deployment-Plattform konfigurieren. `render.yaml` kann in Render als Blueprint verwendet werden. Bei Render Free ist die lokale Dateispeicherung nicht dauerhaft; Datenbank und Uploads benötigen für dauerhafte Nutzung geeigneten persistenten Speicher.

## API und Datenquellen

Die API-Dokumentation unter `/docs` ist die maßgebliche, automatisch erzeugte Referenz. Ergänzende Payload- und Modellinformationen stehen in [`API_CONTRACT.md`](API_CONTRACT.md). Die API umfasst unter anderem Projekte, Berichte, Pläne, Termine, Fotos, Mängel, Zusammenfassungen, Wetter, Assistent und Dokumentexporte.

KI-gestützte Verarbeitung kann Projektdaten an den konfigurierten Groq-Dienst übermitteln. Wetterdaten werden über Open-Meteo bezogen. Ohne Groq-Key bleiben die lokalen Offline- und Regel-Fallbacks verfügbar.
