# 📄 PapAI – Verschlüsseltes Dokumentenarchiv mit selbstgehosteter KI

> **Eigenprojekt seit September 2026, live seit 18.11.2026** auf einem eigenen Server in der EU.
> PapAI macht aus Handyfotos und PDFs ein durchsuchbares, verschlüsseltes Archiv. Texterkennung
> und KI laufen auf dem eigenen Server; kein Nutzerdokument geht an einen KI-Anbieter.
>
> **👉 [Selbst ausprobieren](ausprobieren/)** (Demo-Zugang und Testdokumente) ·
> **Live:** <https://papai.tettoria.de> ·
> **Das Warum hinter den Entscheidungen:** [Projektseiten](https://papai.tettoria.de/projekt)
>
> Der Quellcode ist privat. Diese Seite ist das technische Datenblatt: Aufbau, Zahlen, Grenzen.

---

## 🏠 Problem & Ansatz

Rechnungen, Verträge und Bescheide liegen unsortiert in Ordnern. Digitale Lösungen schicken diese
sensiblen Daten meist an Cloud-Dienste und externe KI-APIs. PapAI macht es umgekehrt:

1. Foto oder PDF hochladen; Fotos werden automatisch zugeschnitten und ausgerichtet.
2. OCR erzeugt ein durchsuchbares Archiv-PDF.
3. Ein selbstgehostetes Sprachmodell erkennt den Dokumenttyp, liest Beträge, Nummern und Fristen
   und ordnet das Dokument dem richtigen Vertrag zu.
4. Der Nutzer prüft und gibt frei; PapAI erinnert an Fristen.

Dateien, OCR-Text und Feldwerte liegen durchgehend **verschlüsselt** auf dem Server.

---

## 📺 Einblick

![Übersicht mit Ablage nach Bereichen](bilder/uebersicht.webp)

**Übersicht:** Ablage nach Bereichen (Privat, Gewerbe, Verein), offene Entwürfe und Fristen.

![Entwurf prüfen: Dokument mit markierten Fundstellen und erkannten Feldern](bilder/zu-pruefen.webp)

**Entwurf prüfen:** Jeder KI-Wert ist im Dokument markiert; Unsicheres steht oben.

![Akte eines Vertrags mit Eckdaten und Kündigungstermin](bilder/vertragsakte.webp)

**Akte je Vertrag:** alle Schreiben auf einem Zeitstrahl. Den Kündigungstermin rechnet die App
nach festen Regeln, nicht die KI.

> Alle gezeigten Dokumente sind erfunden.

---

## 📐 Architektur

```mermaid
flowchart TB
    browser["Browser<br/>PC / Handy"] --> web["web<br/>Next.js"]
    web -->|"/api/*"| api["api<br/>Fastify"]
    api -->|"Daten, Aufträge"| db[("PostgreSQL<br/>verschlüsselte Inhalte, RLS<br/>+ Auftrags-Warteschlange")]
    api -->|"Dateien"| nc[("Nextcloud / NAS<br/>nur verschlüsselte Dateien")]
    db -->|"Aufträge"| worker["worker<br/>OCR + KI-Analyse"]
    worker -->|"Ergebnisse"| db
    worker -->|"Dateien"| nc
    worker -->|"OCR-Text"| llm["llm<br/>llama.cpp, nur intern"]
```

- **web:** nur Oberfläche. **api:** Anmeldung, Eingabeprüfung (Zod), OpenAPI; lange Arbeit geht
  als Auftrag in eine Warteschlange in der Datenbank (pg-boss).
- **worker:** entschlüsselt im Arbeitsspeicher, macht OCR und KI-Analyse; Konten werden reihum
  bedient, jedes hat Kontingente.
- **llm:** llama.cpp mit Qwen 3.5 9B im selben Stack.
- **@papai/shared:** Schemas, Dokumenttyp-Katalog und Prüfregeln für Frontend und Backend.

Alle Dienste laufen in Containern **ohne Internetzugang**; nur ein eigener Weiterleiter erreicht
freigegebene Ziele (z. B. die Nextcloud eines Nutzers), ein Egress-Test prüft das.
Mehr: [Architektur](https://papai.tettoria.de/projekt/architektur),
[Netzsperre](https://papai.tettoria.de/projekt/features/netzsperre).

---

## 🛠️ KI-Analyse: „KI liest, App entscheidet“

- **Zwei Schritte:** Erst erkennt das Modell einen von 27 Dokumenttypen, dann bekommt es nur die
  Felder dieses Typs mit festem Antwortschema.
- **Belegprüfung gegen Halluzinationen:** Jeder Wert muss im Text stehen, nah an seiner
  Beschriftung und im richtigen Format, sonst wird er verworfen.
- **Regeln statt KI, wo es geht:** Kündigungstermine, feste Formulierungen und die Richtung einer
  Rechnung (Eingang/Ausgang) bestimmt die App selbst.
- **Zuordnung:** Kunden- und Vertragsnummern verbinden ein Dokument mit Kontakt und Vertrag.
- **Robust:** Fehler werden mit Backoff wiederholt; eine unbrauchbare Antwort ergibt einen
  Teil-Entwurf statt eines Abbruchs.
- **Upload:** Dateityp über Magic Bytes, Duplikate per HMAC, OCR (OCRmyPDF, Tesseract) nur im
  Arbeitsspeicher.

Mehr: [KI-Analyse](https://papai.tettoria.de/projekt/features/ki-analyse).

---

## 🔐 Sicherheit

- **Envelope Encryption (AES-256-GCM):** eigener Schlüssel je Datei, gesichert mit einem
  Master-Schlüssel. Die Datenbank kennt im Klartext nur Status und Zeitstempel.
- **Konten getrennt per Row Level Security** in PostgreSQL, durch Integrationstests geprüft.
- **Anmeldung:** Argon2id, zweiter Faktor (TOTP) Pflicht, Sperre nach Fehlversuchen, Registrierung
  nur mit Einladung.
- **Tresor (Zero Knowledge):** Sensibles wird schon im Browser verschlüsselt; der Server sieht
  weder Inhalt noch Titel.
- **Container** ohne root, schreibgeschützt, ohne Internet.
- **Ehrliche Grenze:** Außerhalb des Tresors liegt der Master-Schlüssel auf dem Server. Das
  schützt Datenbank, Backups und Speicher, nicht gegen jemanden im laufenden Server.
- **Demo-Konto:** ohne zweiten Faktor; nur die veröffentlichten, erfundenen Testdokumente
  analysiert es zur Zeitersparnis über einen externen KI-Dienst. Beide Ausnahmen stehen in der
  Projektverfassung.

**Bewusst ohne Keycloak und Kong:** Anmeldung schlank in der API, Rechte per RLS, TLS im Reverse
Proxy. Jeder weitere Dienst wäre Angriffsfläche ohne Nutzen.
Mehr: [Sicherheit](https://papai.tettoria.de/projekt/sicherheit),
[Tresor](https://papai.tettoria.de/projekt/features/tresor).

---

## 🚀 Betrieb

- **Server in der EU** (Ubuntu), alle Dienste in rootless Podman als systemd-Dienst.
- **Nur der Reverse Proxy ist erreichbar** (Caddy, Let's Encrypt); SSH nur über Tailscale.
- **Updates per Skript:** Datenbank-Sicherung, Migrationen, Wechsel mit ca. 4 s Unterbrechung,
  Rollback-Skript.
- **Überwachung** alle 5 Minuten, Mail bei Fehlern (nur Zahlen, keine Inhalte).
- **KI ohne Grafikkarte:** auf dem Server einige Minuten je Dokument statt rund 12 s mit GPU.
- **Demo-Konto** wird jede Nacht aus einem Abbild zurückgesetzt.

---

## 🧠 Qualität & Arbeitsweise

**Messbare KI-Qualität** mit erfundenen Testdokumenten und Sollwerten, getrennt gegen
Überanpassung (Qwen 3.5 9B, Radeon RX 9070 XT):

| Satz                          | Felder richtig | falsch eingetragen | Zeit je Dokument |
| ----------------------------- | -------------- | ------------------ | ---------------- |
| Optimierteil                  | 98,5 %         | 0                  | 14 s             |
| Prüfteil                      | 88,1 %         | 1                  | 13 s             |
| Unbekannte Dokumente (einmal) | 92,6 %         | 2                  | 11 s             |

Ein leeres Feld zählt als fehlend, nicht als falsch: Es fällt beim Prüfen auf, ein falscher Wert
nicht. Ein Satz mit echten Dokumenten steht noch aus.

- **Tests:** über 850 Unit- und Integrationstests (Vitest, echtes PostgreSQL mit RLS), Smoke-Test
  im Browser (Playwright); CI mit Lint, Typecheck, Tests, Build und Audit.
- **Spezifikationsgetrieben:** 36 Features, jedes über Spezifikation → Plan → Aufgaben (GitHub
  Spec Kit); eine Projektverfassung macht Privatsphäre unverhandelbar.
  Mehr: [Arbeitsweise](https://papai.tettoria.de/projekt/arbeitsweise).
- **KI-gestützt entwickelt** mit Claude Code; Architektur, Spezifikation, Sicherheit und Review
  liegen bei mir.
- **Demo-Bestand:** rund 380 erfundene Dokumente über sieben Jahre, absichtlich unordentlich
  (schiefe Fotos, Werbung, Doppel, Preisänderungen).
- **Eigenes Design-System** (Hell/Dunkel, Kontrastprüfung), getrennt von der Fachlogik.

---

## 🧰 Tech Stack

- **Frontend:** Next.js 16, React, TypeScript, Tailwind CSS, TanStack Query, pdf.js
- **Backend:** Node.js, Fastify, Zod, Drizzle ORM, pg-boss, pino
- **Daten & Dokumente:** PostgreSQL (RLS), Nextcloud/NAS über WebDAV, OCRmyPDF, Tesseract, OpenCV
- **KI:** llama.cpp-Server (OpenAI-kompatibel), Qwen 3.5 9B
- **Qualität & Betrieb:** Vitest, Playwright, GitHub Actions, Podman, Caddy, Tailscale

---

## 🔭 Als Nächstes

**Fragen statt Suchbegriffe:** ein Assistent, der das eigene Archiv beantwortet, etwa _„Wann wurde
zuletzt meine Miete erhöht?“_ oder _„Welche Verträge kann ich gerade kündigen?“_ – mit Quelle.
Geplant mit Embeddings auf dem eigenen Server, verschlüsselt gespeichert; Beträge und Daten kommen
aus den geprüften Feldern, nicht frei formuliert.

Danach: Beta mit echten Nutzern (Sicherung an zweitem Ort, Zugriffsprotokoll), weitere
Speicherziele (z. B. S3), Steuervorbereitung und Kalender-Export.
