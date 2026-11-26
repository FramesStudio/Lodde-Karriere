# Müller-Lodde · Karriere-Landingpage (Prototyp v3)

**Idee:** „Ein Job, der zurücklächelt.“ Lachende Gesichter aus dem Team wischen nacheinander in einen Torbogen (Zahnform aus dem Logo). Der Bogen ist die Tür in die Praxis: Beim Scrollen öffnet er sich (WebGL) und man erlebt in fünf Kapiteln einen Tag bei uns, mit fließenden Übergängen. Danach fliegt man durch die Gesichter des Teams. Das Kurzformular steht sofort im Hero.

**Live:** https://framesstudio.github.io/Lodde-Karriere/

- `index.html` – aktuelle Version (v3)
- `media/n2-*.webp`, `media/n4-*.webp` – Bilder für v3, aus den **Originaldateien** der Picdrop-Galerie (bis 6048 px) zugeschnitten

Starten: `index.html` im Browser öffnen oder lokal servieren (`python3 -m http.server`). Veröffentlicht über GitHub Pages (Branch `main`, Ordner `/`).

## Bildausschnitte
Jeder Ausschnitt wurde mit automatischer Gesichtserkennung (Apple Vision) berechnet und anschließend per Sichtkontrolle geprüft:
- Kein Gesicht und kein Kopf angeschnitten – auch nicht bei 16:9, Ultrawide oder breiteren Handys.
- Eigene Zuschnitte je Format: **Desktop** 16:10 (2560 px), **Tablet hochkant** 3:4 (1536 × 2048), **Handy** 9:19,5 (1080 × 2340). Der Browser wählt automatisch (`<picture>` nach Seitenverhältnis).
- Jedes Bild hat einen **Fokuspunkt** auf den Gesichtern (`data-f` / `data-ft` / `data-fm`). WebGL und CSS schneiden darum herum zu statt stur mittig, auch beim langsamen Hineinzoomen.
- Auf dem Handy liegen die Gesichter oben, damit der Text unten frei bleibt. Dort sind teils andere Motive gewählt, die im Hochformat besser funktionieren (z. B. „Feierabend“: zwei Kolleginnen in 1986-Shirts statt Gruppenbild).
- Finale: das komplette Team (rund 45 Personen, bearbeitete Webseiten-Fassung des Gruppenfotos) **ungeschnitten** im Originalformat, 2560 bzw. 1600 px breit. Die Überschrift überlappt nur den Boden.
- Porträts (Hero, Teamflug): Kopf vollständig mit Luft darüber, Gesicht mittig, 1200 × 1600 bzw. 840 × 1120.
- Handy-Hero: vier kleine Torbögen mit Gesichtern (wie die vier Zähne im Logo), damit kein Gesicht in einen flachen Streifen gequetscht wird.

## Aufbau
1. **Intro** – die vier Logo-Zähne zeichnen sich (einmal pro Sitzung)
2. **Hero** – Claim, Porträts im Torbogen, feine Lime-Rahmenlinie, **Kurzbewerbung direkt sichtbar**
3. **Ein Tag bei uns** (WebGL) – „Komm [Bogen] rein.“ → Praxis → Team → Fachlichkeit → Miteinander → Feierabend
4. **Vorteile auf einen Blick** – ruhiges Raster, gleich hohe Kacheln, je Vorteil ein 3D-Objekt oder echtes Logo: Teamevents 3–4× im Jahr (Weihnachtsbaum, Party, Kreuzfahrtschiff, Palme), Epassi-Logo (kostenlos trainieren), givve Card (50 € im Monat steuerfrei), Wochenende frei, Unbefristet, Vergütung, Weiterbildung, Einarbeitung, bKV, bAV, digitale KFO.
5. **Teamflug** – 20 Gesichter: „Das sind wir.“ → „Fehlt nur noch du.“
6. **Stimmen** – zwei Zitate
7. **Finale** – „Wir freuen uns auf dich.“, offene Stellen, Kurzbewerbung als große Lime-Karte, darunter „So geht’s weiter“ in drei Schritten

## Anpassen
Konstanten unten im `<script>`: `PORTAL` (Öffnung, Zoom, Übergänge), `ZW` (Teamflug), `FORM_ENDPOINT`.
Bewusst ohne Verzerrung: Bildwechsel im Portal als ruhige weiche Blende von unten nach oben, kein Wabbeln, kein Filmkorn, kein Kippen/Magnet-Effekt.
Logos liegen in `media/logos/` (SVG, Originalfarben). Die 3D-Objekte in `media/3d/` stammen aus Microsofts „Fluent Emoji“ (MIT-Lizenz, kommerziell frei; Lizenztext liegt daneben in `LICENSE-fluent-emoji.txt` und muss beim Hosting mit hochgeladen werden).
Schrift: Satoshi, austauschbar über `--f` in `:root`.

## Formular & Anzeigen-Links
- Pflicht: Stelle, Name, Handynummer → bestehender Formspree-Endpunkt. In der Mail: Stelle, Name, Handynummer, Formular (Hero/Finale/Sheet), Quelle inkl. `utm_source`/`utm_campaign`.
- `…/?stelle=zfa` · `azubi` · `praktikum` · `initiativ` → Stelle vorausgewählt · `…/#bewerben` → Finale

## Vor dem Livegang
- [ ] **Bildfreigabe:** Fotos von Picdrop (Fotograf dschoening). Nutzung für Recruiting/Social Ads und ggf. Fotocredit klären; Einverständnis der abgebildeten Mitarbeitenden (v. a. Teamflug) einholen.
- [ ] **Epassi statt Hansefit:** Hansefit heißt inzwischen Epassi (hansefit.de leitet um). Die Seite zeigt das Epassi-Logo mit dem Hinweis „ehemals Hansefit“ – bitte mit der Praxis bestätigen, dass der Vertrag weiterläuft.
- [ ] **Vorteile gegenprüfen:** 50 € givve monatlich, kostenlose Epassi-Partner (Fitnessstudio, Schwimmbad, Wasserski), 3–4 Teamevents inkl. Kreuzfahrt und Mallorca – Angaben stammen aus dem Briefing, bitte von der Praxis bestätigen lassen. Falls die Praxis Fotos von Kreuzfahrt oder Mallorca hat, könnten sie später zusätzlich eingebunden werden.
- [ ] **Logos:** Epassi- und givve-Logo sind Marken der Anbieter; Nutzung als Hinweis auf die Leistung ist üblich, im Zweifel kurz beim Anbieter bzw. in deren Partner-Unterlagen nachsehen.
- [ ] **Stimmen prüfen:** „Lena K., 19“ und „Sandra M., 34“ stammen von der alten Seite – nur mit Freigabe verwenden.
- [ ] **Impressum / Datenschutz / Barrierefreiheit:** Links auf die neue Praxis-Website setzen (aktuell Platzhalter-Pfade).
- [ ] **Satoshi** und **Lenis** lokal hosten statt CDN (DSGVO).
- [ ] **Google for Jobs:** JobPosting-Daten im `<head>` prüfen.
- [ ] Bildgewicht: Desktop lädt rund 5 MB Bilder (bewusst hohe Qualität). Bei Bedarf `n2-s5.webp` (890 KB) etwas stärker komprimieren.
