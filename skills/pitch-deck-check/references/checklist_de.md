# KI-Pitch-Deck-Checkliste (Angel- & DeepTech-Standard)

> **Quellen-Basis:** Arnas Bräutigam (*So geht Angel Fundraising*, Kap. 7), Pjotr van Schothorst (*PVS Investments*, DeepTech-/Hardware-Kriterien) sowie gängige Frühphasen-Standards (Sequoia, Y Combinator, Point Nine)
> **Zweck:** Gewichtetes Prüfraster für die strukturierte KI-Vorprüfung von Pitch Decks und Deal-One-Pagern

---

## 0. Praxis-Setup: Wie man das Prüfraster mit KI nutzt

1. **Input bündeln:** Diese Markdown-Datei zusammen mit dem **Startup-Pitch-Deck (PDF)** und - falls vorhanden - dem **Syndikats-Teaser** (enthält oft erst Cap Table und echte Runden-Terms) in ein Modell mit Web-Suche laden (Claude, Gemini oder ChatGPT mit Thinking/Research)
2. **Auftrag an die KI (Kurz-Prompt):**
   *"Prüfe dieses Startup strikt anhand der beigefügten Pitch-Deck-Checkliste. Rechne alle Zahlen über alle Folien hinweg gegeneinander nach, recherchiere fehlende Wettbewerber aktiv im Web, ergänze bei Hardware/Physik Modul 5, rechne in Modul 7 den realistischen Exit-MOIC nach Verwässerung durch und formuliere am Ende die 5 härtesten Fragen für den Gründer-Call."*
3. **Wichtigster Mehrwert:** Die KI deckt in 2 Minuten interne Folien-Widersprüche (z. B. Fläche vs. Ertrag, ARR-Sprünge, Netto-Kunden-ROI nach Gutscheinen/Hardware) sowie verschwiegene Wettbewerber auf, bevor man Zeit in einen Deep Dive investiert

---

## 1. Prioritäten-Matrix (Ampel-Logik)

| Stufe | Fokus | Konsequenz bei Verstoß |
|---|---|---|
| **🔴 High-Relevance (Dealbreaker)** | Zahlen-Konsistenz, Why Now, Unit Economics, Kunden-ROI, Use of Funds, Cap Table, Team-Fit, Wettbewerb, Physik/IP | Sofortige Klärung im Gründer-Call oder direkter Pass |
| **🟡 Medium (Substanz & Klarheit)** | Action Titles, Quellenpflicht, Euro-Schmerz, ICP & erste 10 Kunden, Markt-Logik, Historie & Fördermittel | Im Gespräch schärfen und nachhaken |
| **🟢 Minor (Design & Hygiene)** | QR-Code, Telefonnummer, Runden-Label, "Confidential", Layout-Details | Ignorieren (kein Investment-Kriterium) |

---

## 2. 🔴 High-Relevance Checks (Muss sitzen)

### A. Sanity-Check Korridore (30-Sekunden-Prüfung)
- **Zahlen-Konsistenz über alle Folien:** MRR/ARR, Kundenzahl, Preis, Wachstum, CAC, LTV und Funding-Ask überall rechnerisch widerspruchsfrei
- **Quellenpflicht (PVS):** Jede externe Markt-, Kosten- oder Einsparzahl sauber mit Quelle belegt
- **LTV / CAC im Korridor 3x - 5x:** Unter 3x unrentabel, über 10x meist geschönt gerechnet (Herleitung nach COGS einfordern)
- **Runway & Cash-Burn:** Funding-Ask deckt 12 - 24 Monate Runway bei transparentem monatlichem Netto-Burn
- **Wachstum vs. Ziel-ARR:** 12 - 24-Monats-Ziel aus heutigem Umsatz und monatlicher Wachstumsrate realistisch erreichbar
- **Bewertungssprung:** Meilensteine der aktuellen Runde rechtfertigen eine 2x - 3x höhere Bewertung in der Folgerunde

### B. Inhaltliche K.o.-Kriterien
- **"Why Now?"-Katalysator (Sequoia / YC):** Konkreter Auslöser genau heute (Techniksprung, Kostendegression, Regulierung oder Marktstruktur)
- **Funding Ask, Terms & Use of Funds:** Betrag, Bewertung/Cap, Instrument (Equity / CLA / SAFE; kein Uncapped-Risiko ohne Ausgleich), **absolute Euro-Beträge** je Kostenblock und mind. 3 messbare Meilensteine
- **Business Model & Netto-Kunden-ROI:** Nachvollziehbare Unit Economics plus echte Vollkostenrechnung beim Endkunden gegen die einfachste bestehende Alternative
- **Traction, Retention & Klumpenrisiko:** Echte bezahlte Umsätze und Wiederkehrraten (Kohorten, Churn, NRR) statt unverbindlicher Pipeline-/LOI-Summen
- **Team, Cap Table & Anreizstruktur:** Direkter Problembezug, alle Schlüsselrollen mit echtem Equity am Tisch (kein Schlüssel-Mitgründer mit 0 %, kein hoher Dead-Equity-Anteil, transparente Alt-CLAs/SAFEs)
- **Ehrlicher Wettbewerb (inkl. Web-Gegencheck):** Positionierung mit echten strukturellen Unterschieden, Funding-Volumen, Alter und Teamgröße relevanter Wettbewerber statt selektiver Auslassung

---

## 3. 🟡 Medium Checks (Story, Marktschärfe & Validierung)

- **Action Titles:** Ergeben die Folienüberschriften hintereinander gelesen eine schlüssige Geschichte
- **Problem mit Euro-Bezug:** Wer ist der zahlende Entscheider und wie hoch ist sein konkreter Euro-Schmerz pro Jahr
- **Solution als Kundennutzen:** Klarer 1:1-Bezug zu den Engpässen des Kunden statt reiner Feature-Aufzählung
- **Go-to-Market & Buyer-Wechsel:** Spitzes Ideal-Kundenprofil (ICP), klarer Vertriebskanal und sauberer Übergang vom Piloten in den bezahlten Enterprise-Rollout (IT, Einkauf, Datenschutz)
- **Markt-Logik (Bottom-up vor Top-down):** Zuerst spitzer Einstiegsmarkt (Beachhead), danach realistischer 5 - 7-Jahres-SOM aus Kundenzahl mal Jahrespreis
- **Incumbent- & Nachbau-Risiko:** Belastbarer Schutz gegen etablierte Marktführer, Einkaufsverbünde und schnellen Inhouse-Nachbau
- **Historische Zahlen & Grants (PVS):** Bisherige GuV/Cash-Historie, Darlehenslasten und Fördermittel transparent dargestellt
- **IP-Zuweisung:** Saubere Rechteübertragung aller Gründer, Hochschulen und externen Entwickler auf die Gesellschaft

---

## 4. 🟢 Minor Checks (Design & Kosmetik - zweitrangig)

- **Cover-Hygiene:** Datum, Website-URL und Runden-Label auf der Titelfolie
- **Kontakt-Folie:** Direkte Kontaktdaten, LinkedIn-Links und Terminbuchung
- **Optik:** Kleinere Layout-Brüche oder Monats- statt Jahreswerte (solange rechnerisch konsistent)
- **NDA-Hygiene:** Kein NDA vor dem ersten Kennenlernen verlangen

---

## 5. Zusatzmodul: DeepTech, Hardware & Uni-Spin-offs (PVS + Hardware-VC)

Zusätzlich anwenden bei physischen Geräten, IoT, Robotik, Energie, Chemie/Biotech und Ausgründungen:

- **🔴 Physik & Lab-to-Scale:** Funktion außerhalb des Labors unter realer Last, echte Energie- und Massenbilanz bei Skalierung
- **🔴 TRL- & Wartungs-Realitätscheck:** Reifegrad im Feld inkl. Stromversorgung/Akkuwechsel, Verschleiß, Reinigung und Service-Aufwand vor Ort
- **🔴 5-Jahres-Obsoleszenz-Check:** Risiko durch deutlich billigere passive oder etablierte Alternativlösungen
- **🔴 Patente, IP & Freedom-to-Operate:** Konkrete Patentnummern, Länderschutz und FTO gegenüber großen Industriekonzernen
- **🔴 BOM, Fertigbarkeit & Ziel-Marge:** Realistische Stückliste (Bill of Materials), Serienfertigung (DFM) und Puffer für Gewährleistung/Inbetriebnahme
- **🔴 FOAK & Working Capital:** Kapitalbedarf für Erstserie, Hardware-Vorfinanzierung bei Miet-/Abo-Modellen und Lieferzeiten
- **🔴 Zertifizierung, Normen & Haftung:** Zeit- und Kostenbedarf für CE, Maschinenrichtlinie, Medizinprodukte (MDR/FDA), Brandschutz oder Produkthaftung
- **🔴 Uni-Spin-off-Fallen (TTO):** Hochschul-Anteile, Umsatzlizenzen, Hintergrund-IP und Vollzeit-Wechsel der Forscher

---

## 6. Schnell-Konter bei reinen Häkchen-Tabellen (✓ / ✗)

Wenn ein Deck den Wettbewerb nur als grüne-Häkchen-Matrix darstellt, im Call gezielt drei Fragen stellen:

1. **Trade-off-Frage:** *"Auf welchen Dimensionen sind eure stärksten Wettbewerber heute objektiv besser als ihr (Preis, Integration, Bestandskunden, Zertifizierung)?"*
2. **Kunden-Realität:** *"Warum kaufen große Kunden heute trotzdem bei diesen Anbietern?"*
3. **Kapital-Realität:** *"Wie viel Kapital haben eure drei wichtigsten Konkurrenten bereits eingesammelt?"*

---

## 7. Exit-Potenzial- & Return-Analyse (MOIC-Check)

Abschließender Realitätscheck, ob Einstiegsbewertung und Risikoprofil zusammenpassen (Zielgröße im Frühphasen-Bereich typischerweise ~10x Potenzial in 5 - 8 Jahren):

- **Strategische Käufer:** Konkrete Tier-1- und Tier-2-Erwerber mit klarem Kaufmotiv benennen
- **Realistische Branchen-Multiples:** Bewertung anhand der echten Produktkategorie (Hardware/Industrie meist 2x - 4x Umsatz, B2B-SaaS meist 5x - 8x ARR, dominante Marktplätze höher)
- **Exit-Szenarien (Bear / Base / Bull):** Realistische Umsatz- und Exit-Spanne in 5 - 7 Jahren ableiten
- **Verwässerungs- & MOIC-Rechnung:** Heutige Post-Money-Bewertung inkl. ~35 - 50 % Folgeverwässerung über spätere Runden gegen den Base- und Bull-Exit spiegeln (reicht der realistische Base-Case, oder ist der Deal eine reine Moonshot-Wette?)

---

## 8. Ergebnis-Output am Ende jeder Prüfung

1. **Ampel-Fazit in 3 Zeilen** (`🔴 / 🟡 / 🟢`) + klare Tendenz (*Deep Dive*, *Abwarten auf Meilenstein X* oder *Pass*)
2. **Die 5 entscheidenden Fragen** für den Gründer-Call (direkt auf die größten roten Punkte fokussiert)
3. **Sparring-Check:** Wer im eigenen Netzwerk kennt exakt diese Branche oder Zielkunden aus der operativen Praxis für einen 10-Minuten-Realitätscheck?
