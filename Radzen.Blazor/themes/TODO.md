# Theme-Refactoring — offene Punkte

Arbeitsliste für den Umbau der QB-Theme-Familie. Stand: 2026-08-10.

Ziel der Architektur: **eine QB-Basis, davon abgeleitet Produkte (InvyFlow) und
Kunden (Odysys), optional darunter Projekte.** Jede Ableitung besteht nur aus
Deltas, nie aus Kopien.

**Schritte 1–4 sind abgeschlossen**, ebenso Paletten-Vererbung und Dark Mode.
Das Zielmodell steht: `themes/README.md` beschreibt es. Was hier noch offen
ist, sind Einzelposten — keiner davon blockiert einen anderen.

**Arbeitsweise:** Nach jedem abgeschlossenen Schritt ein Commit — nicht erst am
Ende. Ein Schritt gilt als abgeschlossen, wenn das Kompilat gegen die Baseline
geprüft ist (siehe unten). Der Commit nennt, was sich am *Kompilat* geändert
hat, nicht nur was am SCSS.

---

## Verifikation

Jede Änderung am SCSS lässt sich gegen ein Baseline-Kompilat prüfen. Das hat
sich bewährt und sollte bei jedem Schritt gemacht werden.

```bash
cd Radzen.Blazor/themes
SASS="$HOME/.nuget/packages/dartsassbuilder/1.1.0/tool/DartSassBuilder.exe"
FILES=$(ls *.scss | grep -v '^_' | sed "s|^|$(pwd -W)/|")

# 1. Baseline VOR der Änderung
"$SASS" files $FILES --outputstyle compressed
mkdir -p /tmp/baseline && cp *.css /tmp/baseline/ && rm -f *.css

# 2. Nach der Änderung erneut kompilieren und vergleichen
"$SASS" files $FILES --outputstyle compressed
for f in *.css; do
  cmp -s "$f" "/tmp/baseline/$f" && echo "OK  $f" || {
    echo "ABWEICHUNG $f:"
    diff <(sed 's/}/}\n/g;s/;/;\n/g' "/tmp/baseline/$f") \
         <(sed 's/}/}\n/g;s/;/;\n/g' "$f") | grep '^[<>]'
  }
done

# 3. Erzeugte .css wieder löschen — der Build legt sie sonst doppelt an
rm -f *.css
```

Nur `*.scss` ohne führenden Unterstrich werden kompiliert
(`Radzen.Blazor.csproj`, Zeile 70) — derzeit **34** Entry Points, davon 14
aus der QB-Familie. Hier stand lange „14"; das war die QB-Familie allein,
der Baseline-Vergleich läuft aber über alle 34.

Der regelgranulare `diff` (Aufsplitten an `}` und `;`) ist wichtig: ohne ihn
landet der komplette `:root`-Block auf einer Zeile und jede Abweichung sieht
aus wie eine Totaländerung.

---

## Schritt 1 — CSS-Blöcke aus den Tokens ziehen ✅

Abgeschlossen. `_qb-shared-tokens.scss` enthält keine CSS-Selektoren mehr
(1036 → 910 Zeilen). Die Regeln stehen dokumentiert in `_qb-patches.scss`.

- [x] 13 CSS-Blöcke nach `_qb-patches.scss` extrahiert, byte-identisches Kompilat
- [x] Kategorie A entfernt (Patch 1 `.rz-tree-toggler`, Patch 9 `.rz-tabview-nav > li > a`)
- [x] Kategorie C entfernt (Patch 5 `.sidebar-toggle`, Patch 6 `.panel-menu`)
- [x] Patch 7 durch `$panel-menu-item-active-indicator: $text-brand` ersetzt
- [x] Selektor-Override für den Panel-Menü-Indikator aus `odysys-dark.scss` entfernt

Die Datei lag zunächst flach als `themes/_qb-patches.scss` und ist mit
Schritt 2 nach `qb/_patches.scss` gewandert.

---

## Schritt 2 — §1 aufteilen ✅

§1 ist in eigene Dateien zerlegt. Der wertvollste Teil war die Farb-Map:
dort saß die Ursache mehrerer Dark-Mode-Fehler.

- [x] `qb/_constants.scss` — Schattierungen, Theme-Konstanten, semantische
      Text-/Rahmen-/Schattenwerte (97 Zeilen)
- [x] `qb/_colors-map.scss` — `$rz-theme-colors-map` (203 Zeilen)
- [x] `qb/_typography.scss` — die `$text`-Map (30 Zeilen)
- [x] `_qb-patches.scss` → `qb/_patches.scss` verschoben (Ordner-Entscheidung)
- [x] Tree, DataList und Scheduler lagen fälschlich oberhalb der §2-Grenze und
      stehen jetzt bei den übrigen Komponenten-Tokens
- [x] Kompilat gegen Baseline geprüft: alle fünf Themes byte-identisch,
      484 Variablen vorher wie nachher

### Dabei zu erledigen (der eigentliche Zweck)

- [x] **Farb-Map: Basis-Einträge** → `$fill-*-strong` (7 Stück, byte-identisch)
- [x] **Farb-Map: `on-*-lighter`** → `$text-*` (7 Stück). Behebt Kontraste im
      Dark-Theme, die alle unter AA lagen: primary 1.08:1 → 6.02:1,
      success 2.11 → 5.68, warning 2.16 → 6.31, info 2.19 → 5.65,
      danger 2.38 → 6.11.
- [x] **Vordergrund-Tokens** → `$text-brand` (7 Stück), dadurch sieben
      Overrides in `_odysys-dark.scss` ersatzlos entfallen.

- [x] **Rahmen- und Flächen-Tokens** → `$stroke-selected` / `$fill-brand-strong` /
      `$stroke-brand-strong` (6 Stück, byte-identisch)
- [x] **Grid-Auswahl und Pager-Rahmen** (2 Stück, ändern nur Dark).
      Markierte Grid-Zeile: Unterschied zur normalen Zeile 1.013:1 → 1.097:1.

- [x] **Die zwei offenen Primitiv-Referenzen** haben sich mit der
      Rollen-Benennung von selbst gelöst — genau die Rollenunterscheidung hatte
      gefehlt: `$rz-toc-link-hover-color` → `$brand-accent-800` (Text),
      `$upload-choose-active-background-color` → `$brand-fill-800` (Fläche).

- [ ] **Nebenbefund: `$pager-numeric-button-selected-border` rendert nicht.**
      `components/blazor/_pager.scss:204` konsumiert den Token als Shorthand
      (`border: var(--rz-…)`). Radzens Default liefert dort `1px solid <farbe>`,
      QB setzt nur eine Farbe ohne Stil — ohne `border-style` entfällt der
      Rahmen. Entweder auf ein vollständiges Shorthand umstellen (ändert das
      Aussehen) oder den Token streichen.

### `-light` bleibt fill, `-lighter` wurde korrigiert

Hier stand ursprünglich, **beide** Gruppen blieben auf der fill-Rampe, weil
`--rz-primary-light` auch im Dark dunkles Navy ist und weissen Text trägt.
Für `-light` stimmt das. Für `-lighter` war es eine unbelegte Verallgemeinerung
und falsch — aufgefallen erst beim Test in der App.

| | Aufgabe | Maßstab |
|---|---|---|
| `-light` (80 %) | Fläche mit weissem Text | Paar Fläche+Text ✓ |
| `-lighter` (20 %) | Tint, der sich abheben soll | **gegen den Hintergrund** |

Geprüft worden war nur Text-auf-Tint (6.02:1). Tint-gegen-Hintergrund lag bei
1.046:1 — die Tree-Auswahl war im Dark unsichtbar, erkennbar nur an der
Schriftfarbe. Seit dem Wechsel auf die accent-Rampe: 1.487:1.

**Lehre für ähnliche Fälle:** Bei einem Farbwert zuerst fragen, *wogegen* er
lesbar sein muss. Ein Kontrastwert allein beweist nichts, wenn er gegen das
falsche Gegenüber gemessen wurde.

Daraus folgt eine offene Design-Frage:

- [x] **Primitiv-Benennung: Brand nach Rolle statt nach Modus.**

      `$brand-light-*` / `$brand-dark-*` → `$brand-fill-*` / `$brand-accent-*`.

      | Rolle | Light | Dark |
      |---|---|---|
      | `fill` — Fläche, die weissen Text trägt | Navy | **Navy** |
      | `accent` — Text/Rahmen auf dem Seitenhintergrund | Navy | Periwinkle |

      In Light-Paletten sind die accent-Werte Aliase der fill-Werte; im Dark
      laufen sie auseinander. Reine Umbenennung, byte-identisch.

      Das ursprünglich geplante simple Rename auf `$brand-1000` wäre falsch
      gewesen: es hätte die beiden Rollen vermengt und im Dark-Theme weissen
      Text auf hellen Grund gesetzt.

- [x] **Severity-Familien auf dasselbe Schema.** `red`/`amber`/`teal`/`green`
      folgen exakt derselben Rollenverteilung. Damit gibt es außerhalb der
      Paletten keine modus-benannten Farb-Primitive mehr. Die Grey-Familien
      behalten `-light-`/`-dark-` — dort *ist* der Modus das Unterscheidende.

**Korrektur einer früheren Annahme:** In dieser Liste stand, die Dark-Palette
würde durch die Umbenennung von 192 auf ~144 Variablen schrumpfen, weil sie
ein „Fake-Set" loswerde. Das war falsch. Die Zahl bleibt bei 185.

Die zweite Rampe ist kein Workaround, sondern notwendig: die Dark-Palette
braucht 20 accent- und 16 fill-Primitive gleichzeitig, weil Fläche und Akzent
im Dark-Theme verschiedene Farben sind. Die Umbenennung macht das sichtbar und
erklärbar — sie entfernt nichts. Wer hier später „aufräumen" will, sollte das
wissen.
- [ ] **§4-Mapping der Paletten prüfen.** Das `$rz-*`-Mapping am Ende jeder
      Palette ist teilweise wirkungslos: `$rz-secondary` wird nur noch für die
      berechneten `-dark`/`-darker`-Schattierungen gelesen, der Basiswert kommt
      aus der Farb-Map. Das TODO steht schon in den Paletten.

---

## Schritt 3 — §2 pro Komponente aufteilen ✅

§2 lag als 61 Abschnitte in einer Datei und liegt jetzt in `qb/tokens/`.
Rein mechanisch, keine Wertänderungen.

`_qb-shared-tokens.scss` ist damit reiner Orchestrator mit fünf Imports:
**1036 → 24 Zeilen** über die drei Schritte.

- [x] 61 Abschnitte nach `qb/tokens/_<komponente>.scss` aufgeteilt
- [x] Benennung 1:1 wie `components/blazor/`. Zwei Ausnahmen ohne
      gleichnamiges Bauteil, benannt nach dem Variablen-Präfix, Konsument im
      Dateikopf vermerkt: `_timepicker.scss` (gelesen von `_datepicker.scss`),
      `_validator.scss` (gelesen von `_form.scss`).
- [x] Sammel-Import in `qb/_tokens.scss`, Reihenfolge wie im Original
- [x] Kompilat geprüft: alle fünf Themes byte-identisch, 484 Variablen
      vorher wie nachher

**Warum §2 überhaupt existiert:** `components/blazor/` ist Radzen-Upstream und
hat null eigene Commits — das soll so bleiben, damit Updates mergebar sind.
§2 ist die Override-Ebene dafür. 338 der 352 Variablen existieren auch in
`components/blazor/`; das ist kein Fehler, sondern der Zweck der Datei.

---

## Schritt 4 — `themes/README.md` schreiben ✅

Geschrieben, nachdem Struktur und Paletten-Vererbung standen. Alle Zahlen
und Codeauszüge sind gegen den Code geprüft; zwei waren beim Schreiben
falsch und wurden korrigiert.

Zielgruppe: eine Entwicklerin, die das Repo zum ersten Mal öffnet, oder ein
neuer Chat ohne Kontext. Nach dem Lesen muss klar sein, wofür jede Datei da ist
und wo man für eine gegebene Änderung hinfassen muss.

- [x] `themes/README.md` anlegen

### Was drinstehen muss

- [x] **Das Schichtenmodell** — wer erbt von wem, und warum:
      `Radzen-Core → QB-Basis → Produkt/Kunde → Projekt`.
      Konkret einordnen: Radzen = Fremdcode, QB = unsere Basis,
      InvyFlow = eigenes Produkt, Odysys = Kunde, SKAI4 = dessen Projekt.
      Wichtig: die Projektebene ist **optional** — soll beim Kunden alles gleich
      aussehen, existiert schlicht keine Projektdatei. Kein Flag, kein Sonderfall.
- [x] **Die Kaskade über `!default`** — das Kernprinzip. Paletten definieren
      Farben *ohne* `!default` und gewinnen dadurch immer; alles darunter nutzt
      `!default` und füllt nur Lücken. Wer zuerst kommt, gewinnt.
      Reihenfolge: Palette → Shared Tokens → Component-Defaults → CSS-Variablen.
- [x] **Entry Points vs. Partials** — nur `*.scss` ohne führenden Unterstrich
      werden kompiliert (`Radzen.Blazor.csproj`, Zeile 70), jede wird eine
      eigene `.css` in `wwwroot/css/`. Partials (`_*.scss`) werden nur importiert.
      Erklären, warum ein Entry Point nur ~9 Zeilen hat.
- [x] **Die Dateitypen** je eine Zeile: Paletten (nur Farbe, §1 Primitive /
      §2 Semantic / §3 Chart Series / §4 Radzen-Mapping), Shared Tokens
      (Struktur), `components/blazor/` (Radzen-Upstream, **unangetastet**),
      `_css-variables.scss` (übersetzt SCSS → `--rz-*` in `:root`),
      `_qb-patches.scss` (was sich nicht als Token ausdrücken lässt).
- [x] **Die Theme-Varianten** — was `-base`, `-dark` und `-wcag` bedeuten.
      `$base: true` = nur `.rz-*`-Klassen, keine nackten `h1`/`body`/Scrollbars;
      für Host-Apps mit eigenem CSS-Reset.
- [x] **Entscheidungstabelle: "Ich will X ändern — wo fasse ich hin?"**
      Farbe → Palette. Abstand/Radius/Struktur für alle QB-Themes →
      Shared Tokens. Nur für einen Kunden → dessen Palette. Komponente stylen →
      Token-Datei. Regel, die sich nicht als Token ausdrücken lässt → Patches
      (und dort begründen, warum).
- [x] **Kochrezept: neues Produkt / neuer Kunde / neues Projekt anlegen.**
      Palette mit `@import` der Elternpalette + Deltas, dazu die Entry Points.
      `palettes/_invyflow.scss` als Vorbild nennen.
- [x] **Warum `components/blazor/` tabu ist** — 85 Upstream-Dateien, null eigene
      Commits, damit Radzen-Updates mergebar bleiben. Deshalb existiert die
      Override-Ebene in den Tokens.
- [x] **Der Verifikations-Workflow** (Baseline-Compile + regelgranularer Diff) —
      aus dieser TODO übernehmen, sobald sie abgearbeitet ist.
- [x] **Auslieferung** — wie das kompilierte CSS in eine App kommt. Sobald der
      Punkt unter „Auslieferungskette" geklärt ist, hier den Soll-Weg
      dokumentieren statt des heutigen Handkopie-Zustands.

### Nicht vergessen

- [x] Konkrete Beispiele statt Abstraktion. Ein durchgerechneter Pfad sagt mehr
      als drei Absätze Theorie — z. B. wie `$brand-1000` aus der Odysys-Palette
      über die Farb-Map und `_css-variables.scss` als `--rz-primary` im Button
      landet.
- [x] Zeilennummern-Verweise sparsam einsetzen, die veralten. Dateinamen und
      Variablennamen sind stabiler.
- [x] Kurz halten. Wer das liest, will loslegen, nicht ein Handbuch durcharbeiten.

---

## Umbau auf die `--qb-*`-Ebene

Neuer Arbeitsstrang, angestoßen durch die **SKAI4 UI-UX-Grundlage** (20
Kapitel, verbindlich) und den Prototyp „Kompakt-Konzept v3". Ziel: die
Werte leben künftig als `--qb-*`, `--rz-*` wird daraus abgeleitet.
Rollen-Landkarte, Werte und offene Punkte: [qb/TOKENS.md](qb/TOKENS.md).

Der Fork bleibt vorerst Quelle der Wahrheit — mittelfristig übernimmt das
eine eigene QB-UI-Bibliothek. Deshalb ist die neue Ebene bewusst so
gebaut, dass sie sich unverändert herausheben lässt: `qb/_scales.scss`
und `qb/_qb-vars.scss` enthalten kein `$rz-`, kein `odysys` und keinen
Verweis auf `components/blazor/`.

### Phase 0 — Rollen-Landkarte ✅

- [x] [qb/TOKENS.md](qb/TOKENS.md): je Rolle der Ist-Wert aus Fork,
      QB-Designsystem und Grundlage, dazu der Zielname.
- [x] Namensvokabular entschieden: **das des QB-Designsystems**
      (`--qb-background`, `--qb-surface`, `--qb-primary`), nicht das der
      Grundlage. Kapitel 6 dort ist entsprechend nachzutragen.
- [x] Eine Abweichung davon begründet: die aufgehellte Dark-Variante heißt
      `-accent`, nicht `-light`. Der DocumentServer meint mit `-light`
      eine hellere *Fläche* — genau die Verwechslung, die oben unter
      „`-light` bleibt fill" schon einmal Kontrastfehler verursacht hat.

### Phase 1 — die Ebene existiert ✅

Zwei neue Partials, zwei Paletten ergänzt, `--rz-*` unberührt.

- [x] `qb/_scales.scss` — Abstände (4-px-Raster in rem), Radien, die
      verbindliche Ebenenordnung aus Kapitel 5, Bewegung, Schrift-Rollen
      und die drei Dichtestufen.
- [x] `palettes/_qb.scss` / `_qb-dark.scss` §2b — `$qb-interactive*` und
      `$qb-signal*`. Bewusst **nicht** in die `$text-`/`$fill-`-Familien
      einsortiert: dort stehen die Severities, und ein `$text-signal`
      würde die Signalfarbe zur sechsten Severity machen.
- [x] `palettes/_odysys*.scss` — Signal-Delta (Odysys-Gelb `#F7A600`
      statt QB-Orange).
- [x] `qb/_qb-vars.scss` — schreibt 84 `--qb-*` nach `:root`, dazu die
      zwei Dichte-Blöcke an `data-density`.
- [x] Baseline-Vergleich über alle 34 Entry Points: `--rz-*`-Ausgabe in
      jeder Datei unverändert.

Zwei Befunde, die dabei entstanden sind:

- **`$qb-on-signal` muss dunkel sein.** Weisser Text auf dem Signalgelb
  erreicht rund 2:1. Mit `$grey-solid-900` sind es 9.6:1 (light) bzw.
  11.0:1 (dark). Die Signalfläche bleibt in beiden Modi hell.
- **Der Baseline-Vergleich braucht jetzt einen Filter.** Das reine `cmp`
  oben meldet sonst alle QB-Themes als abweichend, weil die `--qb-*`-Zeilen
  legitime Ergänzungen sind.

### Phase 2 — Richtung drehen ◐ teilweise

Die Brücke steht und ist wirksam, die eine Datei ist noch nicht erreicht.
Grund und Weg dorthin stehen weiter unten.

**Gemessener Ausgangszustand.** `odysys-base.css` gegen
`odysys-dark-base.css`: 1786 `--rz-*` in `:root`, davon **241
modusabhängig**; 6243 Regeln außerhalb `:root`, davon nur **32**
modusabhängig und 18 mit eingebackener Farbe. Der Modusunterschied sitzt
also fast vollständig in der Variablenebene — das war die Voraussetzung
dafür, dass der Umbau überhaupt klein sein kann.

- [x] **Brücke `--rz-*` → `var(--qb-*)`.** 21 Einträge in
      `qb/_colors-map.scss` (Marke, Severity, alle `on-*` und
      `on-*-lighter`) und 7 Konstanten in `qb/_constants.scss` (Text,
      Body-Hintergrund, Outline). Ergebnis: 29 `--rz-*` lesen jetzt die
      QB-Ebene, modusabhängige Variablen 241 → 226.
- [x] **Eingebackene Farben in unseren Patches beseitigt: 18 → 2.**
      `.rz-header a` und `.rz-accordion-content` auf `var(--qb-text)`,
      die vier Tabview-Indikatoren über
      `$tabs-tab-selected-bottom-border-color: var(--qb-primary-accent)`,
      die vier Panel-Rahmen über `color-mix()`.
- [x] **D3.Web setzt `data-theme` am Wurzelelement.** `App.razor` rendert
      `data-theme="light"` serverseitig, `ThemeSelectorCombo` setzt es
      nach dem ersten Render und bei jedem Wechsel per
      `window.skai4SetTheme`. Läuft derzeit **zusätzlich** zum
      Stylesheet-Tausch, nicht an seiner Stelle.
- [x] Beide Projekte gebaut: 0 Fehler. Kompilat nach `D3.Web/wwwroot/css/`
      kopiert.

#### Der eigentliche Befund: warum es noch zwei Dateien sind

Eine SCSS-Kompilierung kennt genau **einen** Satz Variablenwerte. Light
und Dark in eine Datei zu bekommen heißt also, beide Wertesätze in einem
Durchlauf verfügbar zu haben — mit `@import` und `!default` geht das nicht.

Der Ausweg braucht keinen Umbau der Paletten, und das ist die gute
Nachricht: **`qb/_qb-vars.scss` liest ausschließlich die Palette und
`qb/_scales.scss` — nicht `components/blazor/`.** Ein winziger eigener
Entry Point kann deshalb allein den Dark-Block erzeugen:

```scss
// odysys-dark-vars.scss — erzeugt ~4 KB statt 740 KB
$qb-scope: '[data-theme="dark"]';
@import 'palettes/odysys-dark';
@import 'qb/scales';
@import 'qb/qb-vars';        // muss $qb-scope beachten
```

Die App lädt dann `odysys-base.css` **plus** diese kleine Datei, dauerhaft
beide, und `data-theme` schaltet um. Der Stylesheet-Tausch entfällt.

- [ ] `qb/_qb-vars.scss` um `$qb-scope` erweitern, Entry Points
      `<marke>-dark-vars.scss` anlegen.
- [x] **Grau-Rampe erledigt — als benannte Primitiv-Ebene `$qb-neutral-*`.**
      Zehn Stufen plus vier Aliase, Werte 1:1 aus `$rz-base-*`; §4 beider
      Paletten liest jetzt die Rampe statt eigener Hex-Werte, die Doppelung
      ist damit weg. Die Farb-Map überbrückt 18 Einträge auf
      `var(--qb-neutral-*)`.

      Die Ebenenfrage ist damit regelkonform gelöst statt umgangen:
      Kapitel 16 der Grundlage nennt eine nummerierte Farbskala
      (`--qb-navy-700`) ausdrücklich als Beispiel für ein **Primitiv**, und
      die zugehörige Regel „nur die semantische Ebene liest sie" ist
      erfüllt — einziger Leser ist die Farb-Map. Der Name kommt aus dem
      QB-Designsystem (`neutral`), nicht von Radzen (`base`), damit die
      Ebene den Unterbau überlebt.

- [x] **Die 209 sind durch. Die Variablenebene ist modusfrei.**
      `odysys-base.css` gegen `odysys-dark-base.css`: von 1786 `--rz-*` in
      `:root` unterscheidet sich **keine einzige** mehr; die 64
      verbleibenden Unterschiede sind ausschliesslich `--qb-*`-Zeilen.
      274 `--rz-*` lesen die QB-Ebene.

      | Anzahl | Gruppe | Weg |
      |---|---|---|
      | 121 | Komponenten-Token, ganzer Wert | auf `var(--qb-*)` umgehängt. Die Zuordnung wurde **nicht geraten**, sondern über das Wertpaar (light, dark) gesucht — nur ein exakter Treffer in beiden Modi wurde übernommen. |
      | 40 | Shorthand-Rahmen | Farbteil auf `var(--qb-*)`, Präfix (`1px solid`) unverändert. |
      | 13 | Flächen mit asymmetrischer Bindung | fünf neue Rollen, siehe unten. |
      | 20 | Schattierungen | `-lighter` auf die Tint-Rollen, `-dark`/`-darker` per `color-mix()` auf `var(--qb-<f>-accent)` — die Ableitung erfolgt aus der **accent**-Rampe, nicht aus fill (an `--rz-primary-dark` und `--rz-info-dark` nachgerechnet). |
      | 24 | Chart-Serien | als `--qb-series-1…24` in die Ebene aufgenommen. Sechs sind im Dark angehoben, damit sie 3:1 gegen die hellste Fläche erreichen — deshalb gehören sie hierher und nicht in eine modusunabhängige Konstante. |

      Dabei sind **33 wirkungslose Palette-Overrides entfallen**: was in
      `qb/tokens/` auf eine Rolle zeigt, darf in der Palette nicht mehr
      gesetzt sein, sonst gewinnt dort das `!default`.

      Fünf Rollen waren neu, weil ihr Light- und Dark-Wert aus
      verschiedenen §2-Token kommt: `$qb-surface-overlay`,
      `$qb-surface-header`, `$qb-link-hover`, `$qb-toc-link-hover`,
      `$qb-sidebar-toggle-hover`. Diese Asymmetrie ist **gewachsen, nicht
      entworfen** — im Light nutzen Eingabefelder, Overlays und Menüs noch
      Radzens rohes Weiss, weil sie dort nie auf ein QB-Token gehoben
      wurden; der Dark-Modus hat das nachgeholt. Geraderücken ist ein
      Phase-3-Posten.

### Dark als Modus — Overlay-Datei ✅

Die Regelebene ließ sich **nicht** in SCSS lösen: `themes/_mixins.scss`
verzweigt zur Compile-Zeit auf `$theme-dark` (`variant-hover-bg`,
`outlined-shades`, `text-color-shades`), und die Datei ist Fremdcode.

**Wichtig, weil es hier fast schiefging:** tabu ist nicht nur
`components/blazor/`, sondern auch fünf Wurzel-Partials —
`_mixins.scss`, `_css-variables.scss`, `_components.scss`,
`_variables.scss`, `_fonts.scss`. Alle fünf haben ausschliesslich
Upstream-Commits. Prüfen lässt sich das mit
`git log --format='%an' -- <datei> | sort -u`.

Deshalb ein Build-Schritt statt einer SCSS-Lösung:

- [x] `Radzen.Blazor/Directory.Build.targets` — neu, QB-eigen. MSBuild
      importiert sie automatisch, damit `Radzen.Blazor.csproj` (ebenfalls
      Fremdcode) unangetastet bleibt.
- [x] `themes/tools/QbDarkOverlay.targets` — Inline-Task
      (`RoslynCodeTaskFactory`, keine externe Abhängigkeit), läuft zwischen
      `CompileSass` und `MoveCss`. Zieht die Differenz beider Kompilate und
      schreibt `<marke>[-base]-dark-overlay.css`.
- [x] Ergebnis: **~4,9 KB statt 740 KB**, 18 Regeln, 97 Deklarationen.
      Davon 64 `--qb-*`-Werte, 16 Regeln aus den `$theme-dark`-Zweigen und
      `:root { color-scheme: dark }`.
- [x] Geprüft: Light + Overlay reproduziert **alle 1912** `:root`-Variablen
      des Dark-Themes, für alle drei Marken, mit 0 Abweichungen.

Der Diff der Overlay-Datei ist zugleich ein Frühwarnsystem: taucht upstream
eine neue `$theme-dark`-Verzweigung auf, wächst sie sichtbar.

#### Drei Fehler, die der Generator erst nach Messung richtig machte

Alle drei erzeugten *falsches* CSS und sind als Kommentar in der Task
festgehalten, damit sie nicht zurückkommen:

1. **`@keyframes` ist keine Regel.** Als solche behandelt liefen die inneren
   `from`/`to`-Blöcke in den Regelstrom, verschoben alle folgenden
   Ordinalzahlen und erzeugten Scheindiffs an unbeteiligten Regeln — es
   entstand `[data-theme="dark"] @keyframes …`, also ungültiges CSS.
2. **Doppelte Eigenschaftsnamen.** Vendor-Prefix-Fallbacks
   (`position:-webkit-sticky;position:sticky`) brachen den Diff je
   Deklaration, weil eine Map nur den letzten Wert behält. Jetzt werden
   erst die Rümpfe verglichen; bei Mehrfachnennung wird der ganze Rumpf
   gesetzt.
3. **Zehn Regeln lagen nur im Dark-Entry-Point.** `odysys-dark-base.scss`
   trug handgeschriebene Selektor-Overrides für die outlined/text-Varianten
   der Severity-Buttons — genau die Rolle, die jetzt `--qb-*-accent` heißt.
   Sie sind als Patch 14 in die geteilte Ebene gewandert und dort in **Light
   wertgleich**, weil accent und fill sich dort nicht unterscheiden.
   Nebeneffekt: `qb` und `invyflow` bekommen die Korrektur erstmals auch —
   dort fehlte sie.

#### D3.Web umgestellt ✅

Radzens `ThemeService` schaltet den Modus nicht mehr — einziger Zustand ist
`ThemeHandler`, einziger Schalter `data-theme` am Wurzelelement.

- [x] `App.razor` lädt `css/odysys-base-dark-overlay.css` dauerhaft, nach dem
      Theme (damit es gewinnt).
- [x] `ThemeHandler` hat jetzt ein `Current`, damit Komponenten den Modus
      synchron beim Rendern lesen können.
- [x] `ThemeSelectorCombo` ruft kein `ThemeService.SetTheme` mehr.
- [x] `MainLayout` abonniert `ThemeHandler.ThemeChanged` statt
      `ThemeService.ThemeChanged`. **Ohne das wäre der Umbau still
      kaputtgegangen:** ThemeService feuert nie mehr, das Skaila-Icon wäre
      nach jedem Wechsel in der alten Farbe stehen geblieben.
- [x] `Login` zwingt hell über `data-theme="light"` statt über einen
      Stylesheet-Tausch.
- [x] Toter Code entfernt: `Profil.ChangeTheme` (im Markup nie aufgerufen)
      und die ungenutzten `ThemeService`-Injections in `Profil`, `Sonstiges`
      und `ThemeSelectorCombo`.

- [ ] `D3.Web/wwwroot/css/odysys-dark-base.css` wird nicht mehr geladen und
      kann weg (740 KB). Bewusst nicht mit gelöscht — erst nach einem Test
      im laufenden Betrieb.

#### Im Browser nachgewiesen

Gegen die laufende App (`localhost:5110`), Umschaltung per Attribut:

| | Light | Dark | zurück |
|---|---|---|---|
| `--qb-background` | `#F5F6FA` | `#1D2426` | ✓ |
| `--qb-primary-accent` | `#2b3556` | `#97adfc` | ✓ |
| `--rz-base-300` (abgeleitet) | `#D7E2E2` | `#3A474D` | ✓ |
| `--rz-text-color` (abgeleitet) | `rgba(57,84,84,.9)` | `white` | ✓ |
| `color-scheme` | `normal` | `dark` | ✓ |
| `.rz-button.rz-variant-text.rz-light` | `rgb(235,240,240)` | `rgb(255,255,255)` | ✓ |

Damit ist die ganze Kette belegt: QB-Ebene → abgeleitete `--rz-*` →
`color-mix()`-Schattierungen → eine der 16 Regeln aus den
`$theme-dark`-Zweigen → die Dark-only-Regel. Overlay wird direkt nach dem
Theme geladen, `data-theme="light"` steht serverseitig, die Login-Seite
bleibt hell.

**Nicht geprüft, weil hinter der Anmeldung:** der Umschaltknopf selbst, das
Speichern der Wahl und die Skaila-Icon-Farbe nach dem Wechsel. Also genau
die Blazor-Verdrahtung — die CSS-Seite ist durch. Beim ersten Login prüfen.

- [ ] ~~Was jetzt noch zwischen hier und der einen Datei steht: 22 Regeln.~~
      Erledigt, siehe oben. Ursprünglicher Text zur Nachvollziehbarkeit:
      Nicht mehr die Variablenebene, sondern Regeln, die Upstream direkt
      aus SCSS-Maps erzeugt: `$severity-styles-map` und `$base-styles-map`
      in `components/blazor/_button.scss` plus die Pendants für Chip und
      Alert, dazu Selectbar und Chart-Legende. Betroffen sind die
      Varianten `outlined` und `text`.

      Beispiel: `.rz-button.rz-variant-outlined.rz-info.rz-shade-default`
      steht im Light auf `var(--rz-info)`, im Dark auf `#7ec0e6`.

      Drei Wege, keiner davon entschieden:
      1. Die Maps in `qb/tokens/_button.scss` (bzw. `_chip`, `_alert`) so
         belegen, dass beide Modi denselben `var()`-Ausdruck erzeugen.
         Sauber, erfordert Verständnis der Upstream-Mixins.
      2. Die 22 Regeln als `[data-theme="dark"]`-Block in
         `qb/_patches.scss`. Klein und sofort wirksam, aber acht neue
         Patches mit Upstream-Selektoren — gegen die Bibliotheksregel.
      3. Vorerst zwei Dateien behalten. Die Ebene ist trotzdem gewonnen:
         eine Farbe ändert man an genau einer Stelle.

- [ ] `prefers-color-scheme` als Vorgabe ergänzen, wenn kein Attribut
      gesetzt ist (Grundlage Kapitel 6).
- [ ] Danach: `ThemeService.SetTheme` in `ThemeSelectorCombo` entfernen und
      „Build-Matrix verkleinern" oben abhaken.

#### Nebenbefund

`$tabs-tab-panels-border` wird als Shorthand konsumiert
(`border-top: $tabs-tab-panels-border`), enthält aber nur eine Farbe ohne
`border-style` — es rendert also **kein** Rahmen. Derselbe Fehler wie bei
`$pager-numeric-button-selected-border` unter Schritt 2. Vorher schon so,
durch den `color-mix()`-Umbau nicht schlimmer geworden; gehört zu Phase 3,
weil die Behebung das Aussehen ändert.

### Phase 3 — Signaturwerte

- [x] **Radien angezogen: Karte 3 / Bedienelement 2.** `$rz-border-radius`
      liest `$qb-radius-control`, Karte / Dialog / Panel / Grid / Accordion /
      Carousel lesen `$qb-radius-card`. Gemessen im Browser: Knopf, Feld,
      Dropdown je 2 px.

      **Der dokumentierte Widerspruch ist aufgelöst, mit Beleg.** Hier stand
      „Kapitel 6 nennt 3/2/2, Kapitel 9.1 und 9.2 dagegen r 6". Der Prototyp
      v3 gibt `.iconbtn` und `.sb-item` — also genau Symbolknopf und
      Navigationseintrag — **2 px**. Die „r 6" ist ein Überrest aus v2; die
      Vergleichstabelle in Kapitel 6 sagt selbst „v2 war 9 / 6 / 5".
      Kapitel 6 gewinnt.

      Werteverteilung im Prototyp, nachgezählt: 51 × 2 px, 21 × 3 px,
      13 × 50 %, 3 × 4 px, dazu `5px 5px 0 0` für das Bottom Sheet.

- [x] **Drei Behälter lasen den falschen Radius.** `$fieldset-border-radius`,
      `$menu-border-radius` und `$datepicker-calendar-border-radius` standen
      auf `var(--rz-border-radius)`, also 2 px, obwohl sie Behälter sind.
      Aufgefallen an `/PersonalDetail/1`: das `RadzenFieldset` ist dort der
      sichtbare Kasten der Maske und rendete 2 statt 3 px. Jetzt
      `$qb-radius-card`.

- [ ] **Zwei Radien fehlen noch, weil ihre Bauteile fehlen.** Der Prototyp
      nutzt **4 px** für blockierende Overlays (Spotlight-Panel,
      Tastaturhilfe) und **`5px 5px 0 0`** für das Bottom Sheet. Beide
      gehören zu Kapitel 9.13–9.20, das noch zu lesen ist — deshalb hier
      noch kein Token. `--rz-border-radius-1` liegt zufällig schon bei 4 px.

- [ ] **Der Radzen-Scheduler liest an zehn Stellen `var(--rz-border-radius)`**
      (`qb/tokens/_scheduler.scss`). Nicht angefasst: das ist Radzens
      Scheduler, nicht die Bryntum-Plantafel, aber ohne Maske zum Nachmessen
      wäre die Rollenzuordnung geraten.
- [ ] Flächen flach, Schatten nur bei Overlays.
- [x] **Dichte-Token an Radzens Höhen gehängt — und im Browser gemessen.**

      | | Soll (Kompakt) | gemessen | |
      |---|---|---|---|
      | `.rz-textbox` | 30 px | 30 | ✓ |
      | `.rz-dropdown` | 30 px | 30 | ✓ |
      | `.rz-numeric` | 30 px | **36 → 30** | behoben |
      | Grid-Zeile / Zelle | 32 px | 32 | ✓ |
      | Grid-Filterfeld | — | 30 | folgt mit |

      **Der Befund, der das ausgelöst hat.** Belegt war die Höhe nur für
      Textfelder. Nachgemessen war `.rz-numeric` 36 px: Patch 18 hatte
      `.rz-numeric .rz-inputtext` (Spezifität 0,2,0), die Upstream-Regel
      `.rz-numeric input[type="text"] { height: 100% }` aber (0,2,1). Der
      Patch verlor also **durch Spezifität**, nicht durch Reihenfolge —
      `_patches-late.scss` hilft dagegen nicht. Genau die Fehlerklasse
      „Token gesetzt heißt nicht Token wirkt", nur mit einem dritten
      Mechanismus.

      **Radzen hat einen Höhen-Token.** Die Annahme im Kopf von Patch 18
      und in den Notizen war falsch: `_css-variables.scss` schreibt
      `--rz-input-height: var(--rz-input-size-md)`, und Upstream legt die
      Höhe damit auf die *ganze* Feldfamilie — Textbox, Dropdown, Numeric,
      Multiselect, Datepicker, Timespanpicker, Colorpicker, Lookup,
      Autocomplete. `$input-size-md: var(--qb-density-field-height)` in
      `qb/tokens/_input.scss` deckt alle ab; der Feldhöhen-Teil von
      Patch 18 ist entfallen.

      Zwei Werte mussten mitwandern, sonst rechnet Upstream die
      Zeilenhöhe zu eng (30 − 2·7 − 2 = 14 px = Schriftgröße):
      `$input-padding-block` und `$numeric-input-padding-block` auf
      `0.25rem`. Ergebnis 4 + 20 + 4 = 28 px Innenbox, kein Überlauf
      (`scrollHeight == clientHeight` an allen Feldern geprüft).

- [ ] **Zwei bewusste Abweichungen vom Prototyp, 1 px je.** Der Prototyp
      führt `--rowh: 33px` und `--gapy: 13px`, der Fork 32 px (`2rem`) und
      12 px (`0.75rem`). 33 und 13 liegen nicht auf dem 4-px-Raster, das
      Kapitel 6 der Grundlage verbindlich fordert. Hier gewinnt das Raster,
      weil 1 px unsichtbar ist und ein gebrochenes Raster nicht. Falls das
      anders entschieden wird, sind es zwei Werte in `qb/_scales.scss`.

- [ ] **Grid-Kopfzelle 37 px, Prototyp nennt 30 — kein Token erreicht sie.**
      Nachgemessen: die Zelle hat **schon** `padding: 0`, Rahmen 1 px, und
      ihr Titel (`.rz-column-title`) ist nur 16 px hoch. Die 37 px entstehen
      also im Innenaufbau der Zelle, nicht aus
      `$grid-header-cell-padding` — das steht auf `0.625rem 0` und kommt
      nirgends an.

      Damit gibt es drei Wege, und keiner ist gut: ein Patch auf
      Radzen-Interna (gegen Kapitel 16, für 7 px), ein Upstream-Beitrag
      (`$grid-header-cell-height`), oder liegen lassen. Vorerst liegen
      gelassen — bewusst, nicht vergessen.

      Zum Vergleich mitgemessen: Filtereingaben im Kopf sind 30 px, der
      Prototyp nennt dort 24 px (`table.lst thead tr.filters input`). Die
      folgen der globalen Feldhöhe; sie zu trennen hieße, eine eigene
      Dichtestufe für Filterfelder einzuführen.

### Bauteile: erster Durchgang gemessen (2026-08-13)

Die Bauteil-Arbeit liegt in `D3.Data`; hier steht nur, was am Theme hängt.
Vollständige Einordnung: [UI-INVENTAR.md](../../../D3.Data/D3.Web/UI-INVENTAR.md).

| Bauteil | Soll | gemessen |
|---|---|---|
| `Divider` | 1 px, `--qb-surface-border` | 1 px, `#D9E0E6` ✓ |
| `DividerHorizontal` | Höhe 1 px | 1 px, `#D9E0E6` ✓ |
| `DividerVertical` | Breite 1 px | 1 px, `#D9E0E6` ✓ |
| Spalten-Picker: Auslöser | Feldhöhe, r 2 | 30 px, 2 px ✓ (vorher 38 px, Komfort-Wert fest verdrahtet) |
| Spalten-Picker: Panel | über allem, r 3, Overlay-Schatten | z 71 über Backdrop 70, `elementFromPoint` liefert das Panel ✓ |
| Grid-Toolbar | flex, ohne `!important` | `flex`, Lücke 8 px ✓ |

`--qb-surface-border` ist heute `#D9E0E6` und damit **wertgleich mit
`--rz-base-300`** — die Umstellung der Divider war also nachweislich ohne
sichtbare Änderung. Das entkräftet zugleich einen Verdacht: die
Messtabelle unter „Entschieden: die Grau-Rampe ist ein benanntes Primitiv"
nennt für `$stroke-weak` noch `#EDEFEF` und eine Abweichung von 20 zur
Grundlage. Der Prototyp-Farbsatz aus `d31a44a5` hat das behoben; die
Tabelle dort beschreibt den Zustand davor.

#### Ein Mechanismus, der die *Messung* täuscht — nicht den Token

Bisher waren drei Mechanismen bekannt, die eine Wirkung verschlucken, und
in diesem Durchgang kam die **Spezifität** als vierter dazu (siehe oben
bei der Feldhöhe). Dieser hier ist anders gelagert: er lässt eine
funktionierende Regel als kaputt erscheinen.

Der offene Zustand des Spalten-Auslösers trägt
`border-color: var(--qb-interactive)`. `getComputedStyle` meldete
beharrlich den Ausgangswert `#BCC7D0` — auch nach Wartezeit, auch bei
einer eingeschobenen Testregel, und selbst bei einem Inline-Stil. Ein
Screenshot zeigte den Teal-Rahmen sofort und eindeutig.

Der Unterschied zu den anderen Regeln: auf dieser Eigenschaft liegt ein
`transition`. Bei einer Eigenschaft mit Übergang ist der berechnete Wert
kein verlässlicher Beleg — eine Eigenschaft ohne Übergang (`outline`) war
im selben Test sofort korrekt.

**Folge für die Arbeitsweise:** `getComputedStyle` bleibt richtig für
Maße, Farben ohne Übergang und Token-Auflösung. Für Zustände mit
`transition` — Hover, Fokus, offen/zu — ist das Bild das Beweismittel.
Sonst baut man eine funktionierende Regel wieder aus.
- [x] **Fokusring — war ein verletztes MUSS, jetzt erfüllt.** Die Grundlage
      nennt ihn zweimal: „2 px in Interaktionsfarbe, 1 px Abstand", „Er wird
      niemals entfernt." Gemessen war der Zustand schlechter als die Doku
      vermuten ließ:

      | | vorher | jetzt |
      |---|---|---|
      | Ring am Eingabefeld | **keiner** — `$input-focus-outline` liest `--rz-outline-normal`, und das ist `none` | 2 px `#1A86B0` |
      | Farbe (alle Ringe) | `#2B3455`, also die Marke | `var(--qb-interactive)` |
      | Abstand | 2 px | 1 px |
      | Feldrahmen bei Fokus | `--qb-primary-accent` (Marke) | `var(--qb-interactive)` |

      Am Feld liegt der Ring mit **−1 px** innen auf der Kante statt mit den
      globalen +1 px außen — sonst wüchse das Feld beim Fokus und das
      Formularraster würde springen. Genau so macht es der Prototyp:
      `.field input:focus { outline-offset: -1px }` gegen
      `:focus-visible { outline-offset: 1px }` für alles andere.

      Die Farbänderung wirkt auf **jeden** Fokusring im System, nicht nur auf
      Felder — Knöpfe, Akkordeon, Reiter, Baum. Das ist gewollt: „Der
      Fokusrahmen ist überall sichtbar."

      **Belegt per Bild, nicht per Messung.** `getComputedStyle` meldete am
      fokussierten Feld weiter `outline-style: none`. Ursache ist dieselbe wie
      beim Spalten-Auslöser: auf Feldern liegt `transition: all`. Zusätzlich
      ist der Kaskaden-Scan hier blind, weil `outline: var(…)` als
      Shorthand mit Variable über `getPropertyValue` einen **leeren String**
      liefert — die Regel sieht dann aus, als existiere sie nicht.

- [ ] Bewegung 0.1s linear → 0.2s ease. Liegt in
      `components/blazor/_utilities.scss`, also im Upstream, und ändert
      jede Animation im System.
- [ ] Schrift-Alias `'Source Sans 3'` in `_fonts.scss` ergänzen — die
      Variable-Font-Datei liegt schon dort, nur unter dem alten Namen.

### Fachlich entschieden am 2026-08-13

Vier der fünf Punkte sind beantwortet. Sie blockieren keine Tokens mehr;
was jetzt noch fehlt, ist Umsetzung an der Stelle, die den Wert liest.

- [x] **Interaktionsfarbe.** Die Werte des **Prototyps** gelten:
      `#1A86B0` / dark `#45A9D6`, dazu `-strong` `#116588` / `#6FC0E8` und
      `-background` `#E3F1F8` / `#14303F`. **War schon umgesetzt** —
      `palettes/_odysys.scss` trägt sie seit `d31a44a5`; nur
      [qb/TOKENS.md](qb/TOKENS.md) beschrieb noch den Zustand davor
      (Info-Ton `#1974A8`) und ist korrigiert.

      Die Grundlage führt das als Kapitel-6-Entscheidung 1 und empfiehlt
      dort, den Wert von `--rz-info` zu übernehmen. Ihr Ziel — Knopf und
      Link unterscheidbar — ist erfüllt; ihr Weg nicht: Interaktion ist
      eine eigene Rolle mit eigenem Wert. Bei Widersprüchen gewinnt das
      Konzept. Nebenbefund in TOKENS.md: `--qb-interactive` und
      `--qb-info` liegen jetzt 13 Punkte auseinander, also formal
      getrennt, sichtbar nicht.

- [x] **Ampelschwellen: nur Grün.** `--qb-ampel-green` wird angelegt
      (Erlös ≥ DB5), `-amber` und `-red` erst, wenn die Schwellen fachlich
      hinterlegt sind. Damit bleibt 9.7 (Nächste-Aktion-Zone) darstellbar,
      ohne geratene Grenzen zu behaupten.

- [x] **Positionsstatus: die fünf Chipsorten aus Kapitel 9.15.** laufend /
      zu erledigen / abgeschlossen / ruhend / Problem — **semantisch statt
      nach Phase**. Details in [qb/TOKENS.md](qb/TOKENS.md).

      Am selben Tag zuerst anders entschieden („auf vier Phasen bündeln",
      auf meinen Vorschlag) und nach dem Lesen von Kapitel 9.15 korrigiert.
      Die Lehre gehört hierher, nicht nur die Korrektur: **ich habe eine
      fachliche Frage zur Entscheidung gestellt, bevor ich das Kapitel
      gelesen hatte, das sie beantwortet.** Das Inventar wies ausdrücklich
      darauf hin, dass 9.13–9.20 ungelesen sind.

      Offen bleibt die Zuordnung der 13 Zustände zu den fünf Sorten —
      fachlich, nicht gestalterisch.

      Dabei zwei Zählfehler korrigiert, die durch beide Dokumente liefen:
      `statuscolors.css` hat **13** Statusklassen (nicht zwölf), und
      **acht** teilen `#881de3` (nicht sieben).

- [x] **Statusleitern: zwei unabhängige Leitern, keine Abbildung.**
      Achtstufige Auftragskette in der Auftragsmaske, vierschrittige
      Portalkette im Rechnungsportal — sie beschreiben verschiedene
      Vorgänge. Folge für 9.7: die Nächste-Aktion-Zone braucht **je
      Maskentyp eine eigene Regel**, es gibt keine gemeinsame Ableitung.
      Grundlage Kapitel 20 Punkt 2 nimmt eine Zuordnung an; die ist damit
      verworfen.

### Fachlich weiter offen

- [ ] **Breakpoints.** 600/960/1280/1600 im QB-Designsystem gegen
      1150/1100/760/480 in der Grundlage. Zwei unabhängige Entscheidungen.
      Nicht Teil der vier Punkte des Inventars — blockiert erst das
      Bottom-Sheet-Verhalten unter 760 px (9.4).

---

## Verbleibende Patches (`_qb-patches.scss`)

8 Stück, alle Kategorie B (Radzen bietet keine Variable). Jeder ist ein offener
Posten. Details und Begründung stehen in der Datei.

- [ ] Patch 2 `.rz-scheduler-nav .rz-button` — Upstream: `$scheduler-nav-button-shadow`
- [ ] Patch 3 `.rz-view-header` — Upstream: `$scheduler-view-header-border`
- [ ] Patch 4 `.rz-header a` — Upstream: `$header-link-color` / `-hover-color`
- [ ] Patch 8 `.rz-accordion-content` — Upstream: `$accordion-content-color`
- [ ] Patch 10 `.rz-tabview` — Indikator auf der Innenkante; Radzen legt ihn
      hart auf die Außenkante. Strukturell, evtl. nicht upstream-fähig.
- [ ] Patch 11 `.rz-pager-pages` — Upstream: `$pager-pages-max-height`
- [ ] Patch 12 `.rz-pager-element` — `@extend %button` ohne Opt-out
- [ ] Patch 13 `.rz-navigation-item-link` — Upstream: `$menu-transition`
- [ ] Patch 19 `[readonly]` — Upstream: `$input-readonly-background-color` /
      `-color`. Grundlage Kapitel 9.9 verlangt „gedämpfte Fläche, nicht
      fehlender Rahmen"; Radzen hat für ReadOnly **gar keine** Darstellung —
      `components/blazor/_input.scss` enthält das Wort kein einziges Mal. Ein
      schreibgeschütztes Feld sah aus wie ein bedienbares.

      Gemessen an einem rein schreibgeschützten Feld: Fläche `#F6F8FA`,
      Text `#51636F`, Rahmen 1 px `#BCC7D0` bleibt stehen. Gegen ein normales
      Feld (weiß, dunkler Text) klar unterscheidbar.

      Greift bewusst **nicht** bei Feldern, die zugleich `disabled` sind: dort
      gewinnt Radzens Sperr-Regel mit Spezifität (0,4,0) gegen (0,3,0). Das
      ist richtig — ein gesperrtes Feld soll gesperrt aussehen. Beim Messen
      zunächst für einen Fehler gehalten; die betroffene Maske hatte kein rein
      schreibgeschütztes Feld.

- [ ] **Patch-Import verschieben** hinter `@import 'components'` in
      `_components.scss`. Dann entfallen die `!important` in Patch 2, 3 und 12.
      Eigener Schritt, weil er die Kaskade ändert und visuell geprüft werden muss.

---

## Paletten-Vererbung ✅

**Das Zielmodell steht.** Keine Palette ist mehr eine Kopie; jede Ableitung
besteht aus Deltas.

- [x] `_qb.scss` auf `!default` umgestellt (163 Definitionen, byte-identisch)
- [x] `_odysys.scss` erbt: **253 → 78 Zeilen**, 164 → 22 Variablen
- [x] `_odysys-dark.scss` erbt: **361 → 46 Zeilen**, 185 → 11 Variablen
- [x] `_invyflow.scss` und `_invyflow-dark.scss` erben (derzeit ohne Deltas)

### Die Regel, die dabei entstanden ist

Sie steht im Kopf jeder Palette und ist der einzige nicht-offensichtliche
Teil des Modells:

| | |
|---|---|
| **VOR dem Import** | Primitive, aus denen §2 der Basis die semantischen Token berechnet. Danach gesetzt kommen sie dort **nicht** an — lautlos, ohne Compilerfehler. |
| **NACH dem Import** | Semantische Token und §4-Mapping. Die Basis liest sie nicht selbst, sie dürfen deren Primitive referenzieren. |

- [ ] ~25 Komponenten-Tokens aus `_odysys-dark.scss` nach oben ziehen
      (`$panel-menu-item-background-color`, `$input-focus-background-color`,
      `$dialog-title-background-color`, …). Die gehören in die Token-Ebene,
      nicht in eine Palette. **Achtung:** Sie stehen inzwischen in
      `_qb-dark.scss`, nicht mehr in der Kundenpalette — der Punkt hat sich
      also verschoben, nicht erledigt.

---

## Dark Mode ✅

Entschieden: Dark wird behandelt wie Light — QB-Basis, davon erben Produkt /
Kunde / Projekt per `@import` und überschreiben nur Deltas.

**Erledigt.** QB, Odysys und InvyFlow haben jeweils ein Dark-Theme; Odysys
und InvyFlow erben von der QB-Basis.

- [x] `palettes/_qb-dark.scss` anlegen — die fehlende Basis
- [x] Entry Points `qb-dark.scss` und `qb-dark-base.scss`

- [ ] **`on-primary` bei QB klären — Markenfrage, nicht Dark-spezifisch.**
      Weisser Text auf der QB-Markenfläche `#93D5D9` erreicht **1.65:1**,
      die Farb-Map setzt `"on-primary"` aber auf `$rz-white`. Schwarzer Text
      käme auf 12.76:1.

      Wichtig: Das **Light-Theme hat dieselbe Paarung** — der Befund ist beim
      Bau der Dark-Basis nur aufgefallen, nicht dort entstanden. Betrifft
      jeden gefüllten Primary-Button in beiden QB-Themes.

      Zwei Wege, beide brauchen eine Markenentscheidung:
      - QB bekommt einen dunkleren `$brand-fill-*`-Ton (Odysys-Modell)
      - oder `"on-primary"` wird pro Palette überschreibbar und QB setzt
        Schwarz

      Bei Odysys tritt das Problem nicht auf: `#2B3556` trägt weissen Text
      mit 12.03:1.
- [x] `palettes/_odysys-dark.scss` erbt von `qb-dark`: **361 → 46 Zeilen**,
      185 → 11 Variablen. Delta sind nur die beiden Brand-Rampen und die
      Amber-Fill-Rampe.
- [x] InvyFlow-Dark angelegt: `palettes/_invyflow-dark.scss` plus die zwei
      Entry Points. Ohne Deltas, weil InvyFlow die QB-Marke nutzt.

**Voraussetzung ist erfüllt.** Diese Arbeit war blockiert, solange Tokens und
Farb-Map auf modus-benannte Primitive zeigten: eine QB-Dark-Basis hätte den
Fehler nur vervielfacht. Mit Schritt 2b und der Rollen-Benennung ist das
erledigt.

**Erkenntnis aus dem Bau der QB-Dark-Basis:** Die beiden Marken verhalten sich
spiegelbildlich, und das Zwei-Rampen-Modell trägt beide Fälle.

| | als Fläche (weisser Text) | als Akzent auf Dunkel |
|---|---|---|
| Odysys `#2B3556` | 12.03:1 ✓ | 1.50:1 ✗ → braucht aufgehellten Akzent |
| QB `#93D5D9` | 1.65:1 ✗ | 9.58:1 ✓ → braucht dunklere Fläche |

Bei QB sind `accent` und `fill` deshalb identisch — die Marke *ist* schon der
Akzent. Eine Dark-Palette muss also nicht zwingend zwei verschiedene Rampen
haben; sie muss nur beide Rollen benennen können.

### Danach: Build-Matrix verkleinern

Aktuell 10 CSS-Dateien für 3 Marken, weil jede Marke × `base`/`full` ×
`light`/`dark` × `wcag` einen eigenen Build braucht. Mit QB-Dark und InvyFlow-Dark
kämen weitere dazu. Bei 5 Kunden mit je einem Projekt sind das 40+ fast
identische Dateien.

- [ ] Prüfen, ob Dark statt als eigener Build als **Modus** ausgeliefert werden
      kann — `@media (prefers-color-scheme: dark)` bzw. `.rz-dark`, sodass nur
      die CSS-Variablen umschalten. Halbiert die Matrix.
      Zu klären: Die Host-App wechselt das Theme heute durch Austausch des
      ganzen Stylesheets (siehe `MainLayout.razor.cs` in `D3.Web`) — ein
      Moduswechsel würde dort ebenfalls Anpassungen brauchen.
- [ ] `odysys-wcag.scss` ist leer (0 Bytes). Entweder füllen oder löschen.
      Bei Odysys wurden die WCAG-Korrekturen direkt in die Palette eingearbeitet
      (siehe `$amber-light-1000`), das Pendant `qb-wcag.scss` ist dagegen ein
      eigenständiges Overlay aus fertigen CSS-Variablen ohne Imports.

---

## Kleinkram

- [ ] `$pager-button-shadow` ist toter Token — definiert in den Tokens, im
      gesamten Baum nirgends gelesen. Entfernen.
- [ ] `$tabs-tab-selected-bottom-border-color` und `$tabs-tab-panels-border`
      sind QB-Erfindungen, die es in Radzen nicht gibt und die **nur** Patch 10
      liest. Beim Aufräumen nicht versehentlich als verwaist löschen.

---

## Auslieferungskette

**Entschieden und erprobt: Weg B.** Das kompilierte CSS wird von Hand nach
`D3.Web/wwwroot/css/` kopiert; `ThemeService` lädt es von dort.

Am 2026-08-11 einmal vollständig durchlaufen: Neubau aller 14 Themes,
`odysys-base.css` und `odysys-dark-base.css` nach D3.Web kopiert, in der
App geprüft. Damit sind auch die Änderungen dieser Session im Betrieb
angekommen — insbesondere die Dark-Mode-Kontraste.

Wie der Pfad zustande kommt — `ThemeService.cs:506–527`:

```csharp
internal string Href => $"{Path}/{Theme}-base.css?v={Version}";
private string Path => Embedded ? "_content/Radzen.Blazor/css" : "css";
internal bool Embedded => Theme switch { … "qb" => true, "odysys" => true, _ => false };
```

- [x] **`qb` und `odysys` aus der `Embedded`-Liste entfernt.** Alle sechs
      QB-Themes lösen jetzt einheitlich auf `css/<theme>-base.css` auf, die
      Radzen-eigenen unverändert auf `_content/`. Build grün.

      `Embedded` steuert über `RadzenTheme.razor.cs:44` auch den Preload-Pfad
      des Icon-Fonts — beide Pfade verbessern sich, weil D3.Web die vier
      Font-Dateien unter `wwwroot/fonts/` liegen hat und das kompilierte CSS
      intern `../fonts/` referenziert.

      Die Eigenschaft hat jetzt eine Doku: sie beschreibt, ob ein Theme **im
      Paket** liegt — nicht, ob es existiert. Diese Verwechslung hatte die
      Einträge dort hineingebracht.

- [ ] **Kopierschritt festhalten.** Aus `Radzen.Blazor/wwwroot/css/` nach
      `D3.Web/wwwroot/css/` gehören die `-base`-Varianten
      (`ThemeService` hängt immer `-base.css` an):
      `odysys-base.css`, `odysys-dark-base.css`.
      Als Skript oder Build-Target, damit niemand eine veraltete Kopie
      übersieht — `Radzen.Blazor/wwwroot/css/` war beim Prüfen selbst schon
      älter als die letzten SCSS-Commits.

- [ ] Offen bleibt, ob langfristig ein eigener NuGet-Feed oder eine
      ProjectReference sinnvoller ist als das Kopieren.

---

## Getroffene Entscheidungen

Festgehalten, damit sie nicht neu diskutiert werden. Stand 2026-08-10.

- **Dark wird wie Light behandelt.** Es gibt eine QB-Dark-Basis, von der
  Produkt / Kunde / Projekt per `@import` erben und nur Deltas überschreiben.
  Kein eigenständiges Dark-Theme je Kunde. → Aufgaben unter „Dark Mode".
- **Ordnerstruktur statt flach.** Ziel ist `themes/qb/*.scss`. `_qb-patches.scss`
  zieht als `qb/_patches.scss` mit um. → Teil von Schritt 2.
- **Patch 5 und 6 bleiben gelöscht.** Kein Wiederherstellen. Die nackten Klassen
  `.sidebar-toggle` / `.panel-menu` / `.navigation-item-wrapper-active` kommen
  weder in den 85 Radzen-Komponenten noch in `D3.Data` vor — geprüft
  case-insensitiv, inklusive Blazor-`Class=`-Parameter, über `.razor`/`.cs`/
  `.js`/`.ts` und zusätzlich als Wortsuche über den gesamten Baum. Alle Treffer
  waren `rz-`-präfixiert oder Variablennamen wie `--rz-panel-menu-icon-color`.
  Entscheidend: es handelt sich um eine *Bibliothek* — ungenutzte Regeln lädt
  jeder Kunde mit. Sollte doch ein Konsument auftauchen, gehören die Regeln in
  dessen App (scoped CSS), nicht ins Theme.

---

## Was bewusst NICHT angefasst wird

- **`components/blazor/`** — 85 Upstream-Dateien, null eigene Commits.
  Das ist der Grund, warum Radzen-Updates mergebar bleiben. Änderungen dort
  immer über die Token-Ebene, nie direkt.
