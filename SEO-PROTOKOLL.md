# SEO-Protokoll – Bleeding Edge Corns

Laufendes Protokoll aller Suchmaschinen-Maßnahmen. Neueste Einträge oben.

---

## 05.11.2026 – Grundausstattung SEO

### Ausgangslage (Analyse)

- **Keywords waren nirgends festgelegt.** Es gab keine Liste, keine Notiz und keinen Commit dazu. Die Schwerpunkte ergaben sich nur aus den Texten: Kornnatter(n), Bielefeld, Pied-Sided/Motley/Striped, Nachzuchten, Cornnector.
- **Kaufbegriffe fehlten:** „Kornnatter kaufen“ kam 0× vor, „Züchter“ 1×.
- Seitentitel nach dem Muster „Bleeding Edge Corns – Startseite“: Marke vorn, „Startseite“ als Suchbegriff wertlos.
- Es fehlten Canonical, absolute hreflang mit x-default, Sitemap, Open Graph/Twitter und strukturierte Daten.
- 4 Bilder hatten leere Alt-Texte (App-Screenshots).
- Projektseiten haben wenig Text: ca. 230–280 Wörter inklusive Navigation.
- Die Galerie ist mit 4,7 MB recht groß. **Wird später erledigt.**

### Entscheidung zur Ausrichtung

- **Priorität 1 ist der Verkauf.** Verkauft wird überwiegend über MorphMarket, und das bleibt vorerst so.
- Daraus folgt: Die Website soll bei Kaufsuchen gefunden werden („Kornnattern kaufen“, „Kornnatter Züchter“, „Nachzuchten“, „corn snakes for sale“) und Besucher zu MorphMarket bzw. zum Kontaktformular weiterleiten. Eigene Detailseiten pro Tier gibt es bewusst nicht.
- Die Kornnatter-Seite bedient Ratgeber-Suchen (Haltung, Futter, Zucht) und bringt zusätzlich Besucher.

### 1. Seitentitel (umgesetzt)

Neues Muster: **Suchbegriff zuerst, Marke hinten** („… | Bleeding Edge Corns“). Gepflegt wird das über `seo_title` je Seite in `content.py` bzw. `content_en.py`. Fehlt `seo_title`, wird `title` genommen (z. B. Impressum, Datenschutz).

| Seite | DE | EN |
|---|---|---|
| Startseite | Kornnattern kaufen vom Züchter aus Bielefeld | Corn Snakes for Sale – Breeder in Germany |
| Nachzuchten | Kornnattern-Nachzuchten kaufen | Corn Snake Hatchlings for Sale |
| Projekte | Zuchtprojekte: Pied-Sided Kornnattern | Breeding Projects: Pied-Sided Corn Snakes |
| Projekt-Details | {Projekt} Kornnattern | {Projekt} Corn Snakes |
| Kornnatter | Kornnatter: Haltung, Futter, Zucht & FAQ | Corn Snake Care, Feeding & Breeding Guide |
| App | Cornnector – die Kornnattern-App | Cornnector – the Corn Snake App |
| Kontakt | Kontakt – Kornnatter kaufen oder anfragen | Contact – Buy or Ask About a Corn Snake |
| Impressum/Datenschutz | Impressum / Datenschutz | Legal notice / Privacy policy |

Länge: ca. 50–65 Zeichen inklusive Marke. Bei längeren Titeln kürzt Google eventuell die Marke am Ende, das ist unkritisch.

### 2. Canonical und hreflang (umgesetzt)

- `SITE_URL = 'https://www.bleeding-edge-corns.com'` steht oben in `build.py`. **Vor dem Livegang prüfen**, ob die Domain genau so lautet (mit www, https).
- Jede Seite hat ein `<link rel="canonical">` mit absoluter URL.
- Die hreflang-Verweise sind jetzt absolut, de + en + **x-default** (x-default zeigt auf Deutsch).
- Der DE/EN-Schalter im Header bleibt relativ. Die Seite läuft daher weiter in jedem Unterordner (localhost, GitHub Pages).
- Im Teststand stehen diese Tags auch schon drin. Das schadet nicht, weil alles `noindex` ist.

### 3. Sitemap und robots.txt (umgesetzt)

- `dist/sitemap.xml` wird bei jedem Build erzeugt: 22 URLs (11 Seiten × DE/EN), jeweils mit hreflang-Verweisen.
- `robots.txt`:
  - Teststand: weiter `Disallow: /`
  - `--live`: `Allow: /` + `Sitemap: https://www.bleeding-edge-corns.com/sitemap.xml`
- Kein `lastmod`, weil der Build kein verlässliches Änderungsdatum je Seite kennt. Google ignoriert ungenaue Werte ohnehin.

### 4. Open Graph und Twitter (umgesetzt)

- **Bildmaß: 1200 × 630 px (1,91 : 1)**, JPEG, unter 100 KB. Das ist das Standardmaß für Facebook, WhatsApp, LinkedIn und X (`summary_large_image`). Wichtige Motive mittig halten: WhatsApp und manche Apps schneiden quadratisch zu.
- Bilder in `src/img/og/`:
  - `standard.jpg` (aus dem Hero-Bild) – für alle Seiten ohne eigenes Bild
  - `hypo-diffused-high-pieds.jpg` (aus galerie/pied-1.jpg)
  - `diffused-motley-striped-pieds.jpg` (aus galerie/pied-motley-3.jpg)
  - `vanishing-motley-striped.jpg` (aus galerie/vanish-2.jpg)
- Projektseiten nehmen automatisch `img/og/<slug>.jpg`, wenn die Datei existiert. Ein neues Projekt braucht also nur ein neues Bild mit dem Slug als Namen.
- Tags: og:type, site_name, locale (+ alternate), url, title, description, image (+ type, width, height, alt), twitter:card/title/description/image/image:alt.
- Alt-Text des Teilen-Bildes: `SEO['og_image_alt']` in content.py/content_en.py; auf Projektseiten der Projekttitel.
- Die Bilder wurden einmalig mit Pillow erzeugt (mittiger Zuschnitt). Der Build selbst bleibt ohne Abhängigkeiten.

### 5. Strukturierte Daten / Schema.org (umgesetzt)

Als JSON-LD im `<head>`, erzeugt aus den vorhandenen Inhalten. Sie bleiben automatisch aktuell, wenn sich Texte ändern.

| Seite | Typen |
|---|---|
| Startseite | `Organization` (Name, Logo, E-Mail, Bielefeld/DE, sameAs MorphMarket + Socials mit echter URL), `WebSite` |
| Nachzuchten | `ItemList` (aktuelle Tiere mit MorphMarket-Link), `FAQPage` (FAQ der Seite), `BreadcrumbList` |
| Kornnatter | `FAQPage` (12 Fragen aus dem FAQ-Thema), `BreadcrumbList` |
| App | `MobileApplication` (Cornnector, iOS/Android, kostenlos), `BreadcrumbList` |
| alle Unterseiten | `BreadcrumbList` (Startseite → … → Seite) |

Hinweise:
- **FAQ-Rich-Results** zeigt Google seit 2023 nur noch für ausgewählte Behörden- und Gesundheitsseiten an. Das Markup ist trotzdem korrekt und hilft beim Verständnis der Seite (auch für KI-Suchen). Es bringt aber keine aufklappbaren Fragen in den Suchergebnissen.
- `MobileApplication` zeigt erst Sterne bzw. Rich Results, wenn es Bewertungen gibt. Sobald `APP['cta_url']` gesetzt ist, wird sie als `url` übernommen.
- Bewusst **kein `Product`/`Offer`** für Tiere: Ohne Preis ist es ungültig, und Preise sollen nicht ins öffentliche Repository.
- Social-Links mit `#` werden ausgelassen. Nach dem Eintragen der echten URLs erscheinen sie automatisch in `sameAs`.

### 6. Alt-Texte App-Screenshots (umgesetzt)

`screenshot_alt` je Funktion in `APP_FEATURES` (DE und EN). Der Alt-Text beschreibt, was auf dem Screenshot tatsächlich zu sehen ist:
- **Hub:** fällige Fütterungen, Tiere in Häutung, Schlupf-Countdown im Inkubator, Liste „Heute füttern“
- **Zucht:** Verpaarung mit Partnerwahl, Datum, Notiz, erwartete Nachzucht in Prozent
- **Genetikrechner:** Cinder × Sunkissed, vier Phänotypen, erwartete Anzahl pro Gelege

Startseite und App-Seite nutzen diese Texte. Jetzt gibt es auf allen Seiten keine leeren Alt-Texte mehr.
**Hinweis:** Wenn die Screenshots ausgetauscht werden, die Alt-Texte mit anpassen.

### Prüfung

- `python3 build.py --live` läuft durch: 22 Seiten, alle JSON-LD-Blöcke sind gültiges JSON, keine leeren Alt-Texte.
- Danach wieder `python3 build.py` gebaut: Der Teststand ist gesperrt (`noindex`, `Disallow: /`).
- **Nach dem Livegang testen:**
  - Google Rich Results Test (https://search.google.com/test/rich-results)
  - Schema Validator (https://validator.schema.org)
  - Facebook Sharing Debugger (https://developers.facebook.com/tools/debug/)

### 05.11.2026 – Projektseiten: Button und Bildunterschriften (umgesetzt)

- **Kein automatischer Nachzuchten-Block je Projekt.** Der MorphMarket-Export enthält keine Projekt-Zuordnung. Eine Zuordnung über den Titel wäre unsicher, und aktuell hätte nur 1 von 3 Projekten Tiere.
- Stattdessen hat jede Projektseite unter dem Text einen Button **„Aktuelle Nachzuchten ansehen“** (EN: „See current hatchlings“) zur Nachzuchten-Seite. Das ist ein interner Link und führt Interessenten zum Kauf. Text: `PROJEKT_DETAIL['hatchlings_button']`, CSS `.detail-cta`.
- **Bildunterschriften:** Ist in `PROJECTS[*]['gallery']` keine Unterschrift eingetragen, wird die aus `data/galerie.csv` für dieselbe Datei genommen, sonst der Projekttitel. Die Unterschrift ist zugleich der Alt-Text.
  - Mit Morph-Namen: pied-1, pied-2, pied-3, pied-motley-6
  - Noch offen (11 Fotos, Morph-Namen von Torben): pied-4, pied-5, pied-motley-1/2/3/4/5/7, vanish-1/2/3
  - **Nachtrag:** Die bisherigen Namen passen noch nicht. Torben liefert alle Morph-Namen als Spalte, wenn er die Galerie-Liste mit Filtern erstellt.

### Entscheidung zu Punkt 8 (05.11.2026)

- **Kein Ausbau mit Text, nur um die Seiten länger zu machen.** Die Projekte laufen jedes Jahr gleich, nur mit anderen Tieren, und die Ergebnisse sind sehr ähnlich. Saison-Updates und zusätzliche Texte wären aufgeblähter Inhalt ohne Mehrwert. Die Wortzahl ist kein Ranking-Faktor.
- Die Seiten bleiben schlank. Sinnvoll wären höchstens Ergänzungen, die keine Pflege brauchen: der automatische Block „Aktuelle Nachzuchten aus diesem Projekt“ (Verkauf) und aussagekräftige Bildunterschriften. Noch nicht entschieden.

### Ursprünglicher Vorschlag zu Punkt 8 (verworfen bis auf Block 1 und 5)

Ziel: etwa 500–700 Wörter je Projektseite, mit Verkaufsbezug.

1. **„Aktuelle Nachzuchten aus diesem Projekt“:** Tiere aus `nachzuchten.csv` automatisch nach Projekt filtern (z. B. „High Pied“, „Motley“/„Striped“, „Vanish“) und als Slider mit MorphMarket-Button zeigen. Das ist der stärkste Hebel für den Verkauf und läuft ohne Pflegeaufwand.
2. **Genetik-Abschnitt:** Welche Gene stecken drin (Hypo, Diffused, Pied Sided, Charcoal …), wie werden sie vererbt (rezessiv), was kommt bei einer typischen Verpaarung heraus. Dazu Links zur Kornnatter-Seite (#genetik) und zum Cornnector-Genetikrechner.
3. **Projekt-Stand / Saison-Update:** 2–3 Sätze pro Saison, z. B. „2026: 3 Gelege, erste F2 mit …“. Regelmäßig neue Inhalte, die Google gern sieht.
4. **Projekt-FAQ (2–3 Fragen):** z. B. „Was ist ein High Pied?“, „Wann gibt es wieder Nachzuchten?“, „Kann ich ein Tier reservieren?“. Dazu FAQPage-Markup.
5. **Bildunterschriften** mit Morph, Geschlecht und Jahrgang (ist ohnehin noch offen, siehe README). Das hilft der Google-Bildersuche.

### Offene Punkte / nächste Schritte

- [ ] Punkt 8: Nachzuchten-Block je Projekt ja/nein? Kein zusätzlicher Text (entschieden 05.11.2026)
- [ ] Bilder optimieren (WebP, Größen) – **später** (Punkt 11)
- [ ] Meta-Descriptions verkaufsorientiert nachziehen (z. B. Startseite: „Kornnattern kaufen …“, „Abholung in Bielefeld oder Terraristika Hamm“)
- [ ] `SITE_URL` vor dem Livegang prüfen
- [ ] Nach dem Livegang: Google Search Console einrichten, Sitemap einreichen
- [ ] Im MorphMarket-Shopprofil auf die Website verlinken (Backlink + Vertrauen)
- [ ] Social-URLs und Cornnector-URL eintragen (werden automatisch ins Markup übernommen)
- [ ] Bildunterschriften (Morph-Namen) aus der neuen Galerie-Liste übernehmen
- [ ] Website und Cornnector gegenseitig verlinken (Ziel: beide pushen sich): App-Seite → Cornnector-Seite (`APP['cta_url']`), Cornnector-Seite + App-Store-/Play-Store-Eintrag → bleeding-edge-corns.com, Link in der App (z. B. Einstellungen/Über)
