# PapAI ausprobieren

Ein Demo-Konto mit erfundenem Bestand: ein Haushalt (Jana und Tim Krüger), Janas Fotografie im
Nebenerwerb und der Sportverein, in dem sie Kassenwartin ist. Rund 380 Dokumente aus 2019–2026,
Briefe, Rechnungen, Verträge, Kontoauszüge, auch schiefe Handyfotos.

|             |                                                                         |
| ----------- | ----------------------------------------------------------------------- |
| **Adresse** | <https://papai.tettoria.de>                                             |
| **Zugang**  | E-Mail und Passwort stehen in meinen Bewerbungsunterlagen (Seite PapAI) |

Eine Authenticator-App brauchen Sie nicht: Für dieses eine Konto ist der zweite Faktor bewusst
abgeschaltet.

## In zehn Minuten

**1. Übersicht:** die Ablage nach Bereichen, offene Entwürfe und Fristen auf einen Blick.

![Übersicht mit Ablage nach Bereichen](../bilder/uebersicht.webp)

**2. Suchen:** oben „Zählerstand“ eingeben. Gefunden wird auch Text in Handyfotos.

![Suche nach „Zählerstand“](../bilder/suchen.webp)

**3. Vertragsakte:** ein Dokument öffnen und „Akte öffnen“ wählen. Alles zu einem Vertrag über die
Jahre, mit Laufzeit und Kündigungstermin.

![Akte der Kfz-Versicherung](../bilder/vertragsakte.webp)

**4. Eingang:** einen Entwurf öffnen. Die Markierungen im Dokument zeigen, woher die KI jeden Wert
hat; was sie nicht sicher lesen konnte, steht oben.

![Entwurf prüfen](../bilder/zu-pruefen.webp)

**5. Selbst hochladen:** eines der Testdokumente unten über „Hochladen“, gern auch als Handyfoto
vom Bildschirm.

## Testdokumente

Diese Dokumente sind **nicht im Demo-Konto**. Sie können sie selbst hochladen und zusehen, wie
PapAI sie liest und einordnet. Weil das Konto jede Nacht zurückgesetzt wird, sind sie am nächsten
Tag wieder neu. Der Ordner [testdokumente](testdokumente/) ist wie die Ablage nach Bereich und
Thema geordnet.

**Passend zu Verträgen im Bestand:**

| Datei                                                                                                                            | Inhalt                                        | Darauf achten                                                           |
| -------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- | ----------------------------------------------------------------------- |
| [strom-preisaenderung-2027.pdf](testdokumente/privat/strom/strom-preisaenderung-2027.pdf)                                        | Stromanbieter erhöht die Preise ab 01.01.2027 | Zuordnung zum Stromvertrag, Frist für die Sonderkündigung               |
| [internet-rechnung-2026-11.pdf](testdokumente/privat/internet/internet-rechnung-2026-11.pdf)                                     | Rechnung des Glasfaseranbieters, November     | Betrag, Rechnungsnummer, Zuordnung über die Kundennummer                |
| [vers-haftpflicht-beitragsanpassung-2027.jpg](testdokumente/privat/vers-haftpflicht/vers-haftpflicht-beitragsanpassung-2027.jpg) | Handyfoto: Versicherung erhöht den Beitrag    | Foto wird gerade gerückt, Zuordnung über die Versicherungsschein-Nummer |

**Neue Absender, die das Konto noch nicht kennt:**

| Datei oder Ordner                                                                                                                                                                  | Inhalt                                      | Darauf achten                                                                                                              |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| [privat/streaming/](testdokumente/privat/streaming/) (6 Dateien)                                                                                                                   | Ein ganzes Streaming-Abo von 2024 bis 2026  | Nach Datum nacheinander hochladen: Kontakt und Vertrag entstehen, die Akte füllt sich, die Preiserhöhung bringt eine Frist |
| [kauf-handy-rechnung.pdf](testdokumente/privat/kauf/kauf-handy-rechnung.pdf)                                                                                                       | Rechnung für ein Smartphone                 | Garantie bis wann?                                                                                                         |
| [kassenbon-baumarkt.jpg](testdokumente/privat/belege/kassenbon-baumarkt.jpg), [kassenbon-supermarkt.jpg](testdokumente/privat/belege/kassenbon-supermarkt.jpg)                     | Kassenbons als Handyfoto, einer schief      | Betrag und Datum vom Bon                                                                                                   |
| [spende-kinderhospiz-2024.jpg](testdokumente/privat/spende/spende-kinderhospiz-2024.jpg)                                                                                           | Spendenbescheinigung, kopfüber fotografiert | Wird das Foto trotzdem gelesen?                                                                                            |
| [arzt-laborbefund.pdf](testdokumente/privat/arzt/arzt-laborbefund.pdf)                                                                                                             | Laborbefund Blutbild                        | Gesundheitsdaten: eher etwas für den Tresor                                                                                |
| [erste-hilfe-bescheinigung.pdf](testdokumente/privat/bescheinigungen/erste-hilfe-bescheinigung.pdf)                                                                                | Teilnahmebescheinigung                      | Einordnung als Bescheinigung                                                                                               |
| [werbung-pizzeria.jpg](testdokumente/privat/werbung/werbung-pizzeria.jpg)                                                                                                          | Werbeflyer als Foto                         | Erkennt PapAI Werbung?                                                                                                     |
| [bewirtung-cafe.jpg](testdokumente/fotografie/belege/bewirtung-cafe.jpg), [kassenbon-speicherkarten.pdf](testdokumente/fotografie/belege/kassenbon-speicherkarten.pdf)             | Belege der Fotografin                       | Bereich Fotografie statt Privat                                                                                            |
| [eingang-visitenkarten.pdf](testdokumente/fotografie/eingang/eingang-visitenkarten.pdf), [cloud-rechnung-2026-10.pdf](testdokumente/fotografie/eingang/cloud-rechnung-2026-10.pdf) | Rechnungen an das Gewerbe                   | Neuer Kontakt, Bereich Fotografie                                                                                          |

Diese Testdokumente sind in etwa einer Minute analysiert: Nur für genau diese erfundenen Dateien
nutzt die Demo einen externen KI-Dienst (OpenRouter, ohne Speichern und Training). Alles andere
analysiert die KI auf dem eigenen Server, das dauert einige Minuten. Das Ergebnis erscheint im
**Eingang**, die Glocke meldet es.

## Gut zu wissen

- **Das Konto teilen sich alle Besucher.** Bitte keine echten Unterlagen hochladen.
- **Ändern ist erlaubt:** hochladen, bearbeiten, löschen. Jede Nacht wird der Bestand
  zurückgesetzt.
- **Einiges ist gesperrt**, damit niemand das Konto übernimmt: Passwort, zweiter Faktor, Export,
  Konto löschen, Tresor einrichten. Diese Stellen sind ausgegraut.
- **Hilfe** zu jeder Funktion: Menü hinter dem Personen-Symbol oben rechts.

Mehr zu Aufbau, Sicherheit und Messungen: [Deep Dive](../README.md)
