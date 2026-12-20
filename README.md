# Klar und Rein – Website

Website der **Klar und Rein GmbH** (Adliswil ZH): Umzugsreinigung mit Abnahmegarantie, Wohnungs-, Büro-, Treppenhaus- und Baureinigung.
Redesign der bisherigen Hostinger-Baukasten-Seite: Texte, Bilder, Video, Logo, Farben (Navy/Logo-Blau) und Schrift (Poppins) übernommen, Layout hochwertiger und technisch neu gebaut (schwebender Header mit Mega-Menü, Vollbild-Menü auf dem Handy, Bento-Raster für Leistungen, Ablauf, Einzugsgebiet, FAQ, Kontaktkarte). Fokus: lokale Auffindbarkeit (SEO), KI-Antworten (AEO/GEO) und Anfragen.

**Stack:** Vite · React 19 · TypeScript · Tailwind CSS 4 · react-router · lucide-react · Poppins (selbst gehostet)
**Hosting:** Netlify (inkl. Netlify Forms für das Anfrageformular)

## Entwicklung

```bash
npm install
npm run dev     # http://localhost:5173
npm run build   # Typecheck + Build + Prerendering aller Seiten + sitemap.xml
npm run og      # Logo-Varianten, Favicons und OG-Bild aus design/logo-original.png neu erzeugen
```

## Seiten & SEO

- `/` Startseite + je eine Seite pro Leistung (10): Umzugs-, Wohnungs-, Büro-, Fenster-, Unterhalts-, Treppenhaus-, Bau-, Hochdruck- und Fassadenreinigung sowie Hauswartung (`/<leistung>-adliswil`), dazu `/impressum`, `/datenschutz`
- Alle Seiten werden beim Build vorgerendert (echtes HTML für Google und KI-Crawler), `sitemap.xml` wird automatisch erzeugt
- Strukturierte Daten: LocalBusiness (in `index.html`), Service + BreadcrumbList pro Leistungsseite, FAQPage für jede FAQ
- `public/robots.txt` erlaubt Suchmaschinen und KI-Bots, `public/llms.txt` fasst die Firma für KI-Assistenten zusammen
- Alte URLs (`/datenschutzerklarung`, `/geschaftsbedingungen`, `/en`) werden in `netlify.toml` per 301 umgeleitet

Alle Inhalte (Firmendaten, Leistungen, FAQ, Einzugsgebiet) stehen zentral in `src/data/site.ts`, Meta-Titel in `src/seo.ts`.

## Bilder & Video

- Fotos und Hero-Video stammen von der bisherigen Website (Unsplash bzw. Pexels, beide frei nutzbar) und liegen optimiert als WebP/MP4 in `public/images/`
- **Echte Fotos von Klar und Rein** (Instagram @klar.und.rein.gmbh, Nov. 2026): `umzug*` (Küche nach Umzugsreinigung), `fenster*` (Fenstertür in Horgen), `hochdruck*` (Deckenreinigung mit Hochdruck) sowie die Galerie «Einblicke» auf der Startseite (`einsatz-*.webp`, Vorher/Nachher Lichtschacht von Esma)
- `unterhalt*` (Eingangsbereich mit Parkett) und Lichtschacht vorher/nachher: Fotos von Esma per WhatsApp (25.11.2026)
- Noch Platzhalter (Unsplash/alte Seite): Wohnung, Büro, Treppenhaus, Bau, Hauswartung, Fassade, Über uns, Hero
- Das Hero-Video ist ein 12-Sekunden-Ausschnitt (720p, ca. 0.8 MB). Es lädt erst im Browser und nicht bei «Bewegung reduzieren» oder Datensparmodus, das Standbild `hero.webp` ist das LCP-Bild
- Original-Logo: `design/logo-original.png`

## Qualität (PageSpeed, 1.12.2026)

- Mobil: Leistung 97, Barrierefreiheit 100, Best Practices 100, SEO 100 (CLS 0, LCP 1,7 s) – Start- und Leistungsseiten
- Desktop: 100 / 100 / 100 / 100 (LCP 0,5 s)
- Seitentitel ≤ 62, Beschreibungen ≤ 156 Zeichen; Kontrast überall ≥ 4,5:1 (weisse Schrift nur auf brand-600/700)
- Poppins mit massgleicher Ersatzschrift (`Poppins Fallback`) und Preload von 400/600 → kein Layout-Shift
- Rest (ca. 200 ms render-blockierendes CSS, ungenutztes JS von React) ist bei diesem Aufbau normal und kostet kaum Punkte

## Offene Punkte (vom Kunden bestätigen lassen)

- [x] Impressum: Arxhend Hoxha, Geschäftsführer und Inhaber
- [x] 076 561 17 79 ist auch auf WhatsApp erreichbar
- [ ] Weitere echte Fotos (Team, Wohnung, Treppenhaus, Büro, Bau, Hauswartung, Fassade) – Umzug, Fenster, Hochdruck, Unterhalt und die Galerie «Einblicke» sind schon echt. Esma schickt mehr, sobald sie welche hat
- [x] Kennzahlen «120+» und «15» der alten Seite entfernt (Esma kannte die Bedeutung nicht)
- [x] Abnahmegarantie nur auf Wunsch und als Zusatzleistung (nicht gratis, Preis in der Offerte), laut Esma 25.11.2026
- [x] Leistungen als «Leistungen nach Wahl» + «Weitere Leistungen nach Absprache möglich» (Wunsch von Esma)
- [x] Reinigungsmittel: je nach Kunde – Aussage «bringen alles mit» entfernt
- [x] Einzugsgebiet: an Esmas Google-Profil angeglichen (inkl. Wädenswil, Richterswil, Wollerau)
- [x] Öffnungszeiten: Mo–Fr 07:30–18:00 (aus dem Google-Profil, `company.hours`, Schema)
- [x] Umfang der neuen Leistungen mit Esma geklärt (25.11.2026): Winterdienst raus, Lichtschachtreinigung rein
- [x] Maler/Renovation: bieten sie nur nebenbei an, keine eigene Seite – Fokus auf Reinigung (Esma, 25.11.2026)
- [x] Winterdienst/Schneeräumen entfernt (Esma, 25.11.2026), dafür Lichtschachtreinigung bei der Hauswartung. Im Google-Profil bei «Hauswartungsservice» am 27.11.2026 ebenfalls angepasst
- [ ] Echte Google-Bewertungen einbinden, sobald vorhanden. Die Vorlagen-Bewertungen der alten Seite («Lisa B.», «Sarah R.») wurden bewusst nicht übernommen, an ihrer Stelle steht der Bereich «Darauf können Sie sich verlassen»
- [x] Google-Unternehmensprofil: von Esma erstellt und verifiziert, Lion ist Administrator
- [x] Google-Profil optimiert (24.11.2026): Kategorien, 10 Leistungen mit Beschreibung, Beschreibung, Einzugsgebiet, Öffnungszeiten, Instagram, WhatsApp
- [x] Antworten auf alle Google-Bewertungen gepostet (5 am 24.11., Hassan Kinani am 27.11.2026; Stefan Beyeler hat Esma selbst beantwortet). Stand 27.11.: 7 Bewertungen, 5,0
- [x] Google-Profil: Logo ersetzt (`design/google/logo-google.png`, das alte war abgeschnitten) und Titelbild durch echtes Foto ersetzt (`design/google/titelbild-google.jpg`)
- [x] Cylex: Korrektur eingereicht (24.11.2026) und umgesetzt (Stand 1.12.2026: 052 weg, nur noch 076 561 17 79, E-Mail info@klarundrein.ch drin). Cylex hat sie aus dem Unsplash-Dateinamen der alten Seite gelesen (`photo-1760527072562`). Korrektur über «Fehlerhafte Daten melden»
- [x] Bing Places (27.11.2026): von Esma mit ihrem Google-Konto aus Google importiert, Überprüfung abgeschlossen, «mit Google synchronisiert», Veröffentlichung in 7–12 Tagen. E-Mail-Feld noch leer
- [ ] local.ch: Eintrag existiert, «nicht beansprucht». Beanspruchen braucht ein **localsearch-Konto** (Formular leitet auf auth.local.ch weiter) → Esma macht es selbst mit ihrem Login (Vorname Esma, Nachname Haxhaj, +41765611779, info@klarundrein.ch, Änderungstext). Danach prüft Swisscom Directories per Telefon/E-Mail; Werbepaket ablehnen. **Stand 27.11.:** Es gibt schon ein localsearch-Konto mit info@klarundrein.ch (nur Passwort-Login, E-Mail-Login «nicht verfügbar») → Passwort zurücksetzen. Den Basiseintrag hat localsearch Customer Care am 1.10.2026 auf Anfrage erstellt (Case #01650324) – Änderungen gehen alternativ per Antwort auf dieses Mail
- [x] search.ch geprüft (27.11.2026): Daten korrekt, Quelle ist derselbe localsearch-Eintrag wie local.ch (place_id 3Pvuz-cyWxCLm9mwH6Euhw) → wird über local.ch/my.localsearch.ch mitverwaltet. Kurztext sagt «Abgabegarantie» ohne «auf Wunsch»
- [x] Ofri geprüft (27.11.2026): eigenes Profil von Esma/Arxhend (Maler, Reinigungsfirma, Tapezierer; 2 Bewertungen 5 Sterne), Daten korrekt. Optional für Esma: «Abnahmegarantie auf Wunsch», fehlende Leistungen (Hochdruck, Fassade, Hauswartung, Bau, Lichtschacht) ergänzen

## Bewertungen

`design/bewertung/`: QR-Code und Bewertungskarte (85 × 55 mm, 3 mm Beschnitt, 300 dpi) für den Google-Bewertungslink https://g.page/r/CRP9dkwBEaVrEAI/review

## Go-live (20.12.2026) – live auf https://klarundrein.ch

Entscheid: Die Seite bleibt auf **Netlify** (Team «mustafa-sagaaro», Free-Plan). Domain und E-Mail liegen im Infomaniak-Konto von Klar und Rein.

- [x] Netlify: Domain klarundrein.ch (primär) + www (leitet weiter), Let's-Encrypt-Zertifikat aktiv
- [x] Netlify-Formular «anfrage»: Mail-Benachrichtigung an info@klarundrein.ch, von Esma bestätigt (21.12.2026)
- [x] Infomaniak: DNS-Server von dns-parking.com (Hostinger) auf ns11/ns12.infomaniak.ch umgestellt
- [x] DNS-Zone: A @ 75.2.60.5, CNAME www → klarundrein.netlify.app, MX 5 mta-gw.infomaniak.ch, SPF `v=spf1 include:spf.infomaniak.ch -all`, DMARC `p=none` (wie vorher), autodiscover/autoconfig → infomaniak.com
- [x] Weiterleitungen alter URLs (netlify.toml) geprüft: /datenschutzerklarung, /geschaftsbedingungen, /en/* → 301
- [x] DKIM (21.12.2026): neuer 2048-Bit-Schlüssel im Mail-Service erzeugt, Selektoren 20261221 und 20251013 werden ausgeliefert. DMARC bleibt vorerst `p=none`
- [x] klarundrein.netlify.app leitet per 301 auf klarundrein.ch um (netlify.toml, 21.12.2026)
- [x] Google Search Console (20.12.2026): Domain-Property `klarundrein.ch` im Google-Konto von Lion, bestätigt per DNS-TXT (`google-site-verification=…` bei Infomaniak – nicht löschen), Sitemap «Erfolgreich» (13 Seiten), Startseite (20.12.) und alle 10 Leistungsseiten (21.12.) zur Indexierung beantragt
- [x] Search Console: Google-Konto von Arxhend (Inhaber des Google-Profils, Esma nutzt es) als Nutzer «uneingeschränkt» hinzugefügt (21.12.2026)
- [x] Bing Webmaster Tools (21.12.2026): mit Lions Google-Konto angemeldet, klarundrein.ch aus der Search Console importiert, Sitemap direkt bei Bing eingereicht
- [x] Projektdokumentation mit Übergabe (Claude Docs, 21.12.2026): alles Umgesetzte, wer hat was, offene Punkte
- [ ] Esma: Mail-Test nach der Umstellung, Hostinger/alten Entwickler kündigen (ab 23.12.2026)
- [ ] Eqiro: Anfang Januar 2027 in der Search Console prüfen, ob alle 13 Seiten indexiert sind
- Hinweis: Im Infomaniak-Manager hat das Bearbeiten eines alten Zonen-Eintrags einmal einen Serverfehler und einen Zonen-Reset ausgelöst – nach Änderungen immer mit `dig @ns11.infomaniak.ch` prüfen
