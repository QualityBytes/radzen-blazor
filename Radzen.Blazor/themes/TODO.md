# Theme-Refactoring — offene Punkte

Arbeitsliste für den Umbau der QB-Theme-Familie. Stand: 2026-08-10.

Ziel der Architektur: **eine QB-Basis, davon abgeleitet Produkte (InvyFlow) und
Kunden (Odysys), optional darunter Projekte.** Jede Ableitung besteht nur aus
Deltas, nie aus Kopien.

Reihenfolge der Schritte 1–4 ist bindend: Schritt 4 (README) dokumentiert die
Struktur, die Schritt 2 und 3 erst herstellen. Alles andere in dieser Liste
läuft unabhängig davon.

**Arbeitsweise:** Nach jedem abgeschlossenen Schritt ein Commit — nicht erst am
Ende. Ein Schritt gilt als abgeschlossen, wenn das Kompilat gegen die Baseline
geprüft ist (siehe unten). Der Commit nennt, was sich am *Kompilat* geändert
hat, nicht nur was am SCSS.

---

## Verifikation

Jede Änderung am SCSS lässt sich gegen ein Baseline-Kompilat prüfen. Das hat
sich bewährt und sollte bei jedem Schritt gemacht werden.

```bash
# 1. Baseline VOR der Änderung erzeugen
cd Radzen.Blazor/themes
"$HOME/.nuget/packages/dartsassbuilder/1.1.0/tool/DartSassBuilder.exe" \
  files "$(pwd -W)/qb.scss" "$(pwd -W)/qb-base.scss" "$(pwd -W)/odysys.scss" \
        "$(pwd -W)/odysys-dark.scss" "$(pwd -W)/invyflow.scss" \
  --outputstyle compressed
mkdir -p /tmp/baseline && cp *.css /tmp/baseline/ && rm -f *.css

# 2. Nach der Änderung erneut kompilieren, dann regelgranular vergleichen
diff <(sed 's/}/}\n/g;s/;/;\n/g' /tmp/baseline/qb.css) \
     <(sed 's/}/}\n/g;s/;/;\n/g' qb.css)

# 3. Erzeugte .css wieder löschen — der Build legt sie sonst doppelt an
rm -f qb.css qb-base.css odysys.css odysys-dark.css invyflow.css
```

Nur `*.scss` ohne führenden Unterstrich werden kompiliert
(`Radzen.Blazor.csproj`, Zeile 70).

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

- [ ] **Zwei Primitiv-Referenzen bleiben offen** — beide auf der 800er-Stufe,
      für die es kein passendes semantisches Token gibt. Auf 800 liegen nur
      `$stroke-brand-strong` und `$icon-brand`; beides sind falsche Rollen für
      diese zwei:
      - `$rz-toc-link-hover-color` — eine **Text**farbe. Es gibt kein
        „gedämpftes `$text-brand`".
      - `$upload-choose-active-background-color` — eine **Fläche**, die weissen
        Text trägt. Ein Umbiegen auf `$stroke-brand-strong` würde im Dark-Theme
        hellen Periwinkle als Hintergrund ergeben, also weiss auf hell.

      Ein Primitiv gegen ein gleich falsch benanntes Token zu tauschen bringt
      nichts. Braucht dieselbe Design-Entscheidung wie die Primitiv-Benennung
      unten: fehlt der Palette eine 80-%-Stufe je Rolle
      (`$text-brand-soft`, `$fill-brand-soft`)?

- [ ] **Nebenbefund: `$pager-numeric-button-selected-border` rendert nicht.**
      `components/blazor/_pager.scss:204` konsumiert den Token als Shorthand
      (`border: var(--rz-…)`). Radzens Default liefert dort `1px solid <farbe>`,
      QB setzt nur eine Farbe ohne Stil — ohne `border-style` entfällt der
      Rahmen. Entweder auf ein vollständiges Shorthand umstellen (ändert das
      Aussehen) oder den Token streichen.

### Nicht umstellen: die `-light`/`-lighter`-Einträge der Farb-Map

Die 14 Einträge `"<severity>-light"` und `"<severity>-lighter"` bleiben auf
den Primitiven. Sie sind **nicht** fehlerhaft: `--rz-primary-light` ist auch
im Dark-Theme dunkles Navy und trägt weissen Text (`--rz-on-primary-light`).
Das Paar Fläche/Text ist geschlossen. Ein Umbiegen auf die Dark-Primitive
(hellen Periwinkle) würde weissen Text auf hellem Grund ergeben.

Daraus folgt eine offene Design-Frage:

- [ ] **Primitiv-Benennung — braucht eine Design-Entscheidung, kein Rename.**

      Ursprünglich war geplant, schlicht `$brand-light-1000` → `$brand-1000`
      umzubenennen. Das greift zu kurz: Eine Dark-Palette braucht **zwei**
      Marken-Rampen, und zwar aus einem sachlichen Grund.

      | Rolle | Light | Dark |
      |---|---|---|
      | Fläche, die weissen Text trägt (Buttons, `--rz-primary`) | Navy | **Navy** |
      | Text/Rahmen auf dem Seitenhintergrund (`$text-brand`) | Navy | Periwinkle |

      Im Dark-Theme fallen die beiden Rollen auseinander — deshalb hat
      `_odysys-dark.scss` heute `$brand-light-*` *und* `$brand-dark-*`.
      Ein reines Rename auf `$brand-*` würde die Rollen wieder vermengen und
      weissen Text auf hellen Grund setzen.

      Vorschlag: nach **Rolle** benennen statt nach Modus, z. B.
      `$brand-fill-*` (trägt weissen Text) und `$brand-accent-*` (Text/Rahmen
      auf dem Theme-Hintergrund). In Light-Paletten sind beide identisch, in
      Dark-Paletten laufen sie auseinander. Erst danach lässt sich das
      Fake-Set in `_odysys-dark.scss` auflösen (192 → ~144 Variablen).

      Zu entscheiden: das Namensschema. Schritt 3 ist inzwischen durch, die
      Frage ist also der nächste Blocker — an ihr hängen sowohl die zwei
      offenen Primitiv-Referenzen oben als auch der gesamte Dark-Mode-Umbau.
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

## Schritt 4 — `themes/README.md` schreiben ⬜

**Bewusst als letzter Schritt.** Erst wenn Schritt 2 und 3 durch sind, stehen
Ordnerstruktur und Dateinamen fest — eine früher geschriebene README wäre
sofort veraltet.

Zielgruppe: eine Entwicklerin, die das Repo zum ersten Mal öffnet, oder ein
neuer Chat ohne Kontext. Nach dem Lesen muss klar sein, wofür jede Datei da ist
und wo man für eine gegebene Änderung hinfassen muss.

- [ ] `themes/README.md` anlegen

### Was drinstehen muss

- [ ] **Das Schichtenmodell** — wer erbt von wem, und warum:
      `Radzen-Core → QB-Basis → Produkt/Kunde → Projekt`.
      Konkret einordnen: Radzen = Fremdcode, QB = unsere Basis,
      InvyFlow = eigenes Produkt, Odysys = Kunde, SKAI4 = dessen Projekt.
      Wichtig: die Projektebene ist **optional** — soll beim Kunden alles gleich
      aussehen, existiert schlicht keine Projektdatei. Kein Flag, kein Sonderfall.
- [ ] **Die Kaskade über `!default`** — das Kernprinzip. Paletten definieren
      Farben *ohne* `!default` und gewinnen dadurch immer; alles darunter nutzt
      `!default` und füllt nur Lücken. Wer zuerst kommt, gewinnt.
      Reihenfolge: Palette → Shared Tokens → Component-Defaults → CSS-Variablen.
- [ ] **Entry Points vs. Partials** — nur `*.scss` ohne führenden Unterstrich
      werden kompiliert (`Radzen.Blazor.csproj`, Zeile 70), jede wird eine
      eigene `.css` in `wwwroot/css/`. Partials (`_*.scss`) werden nur importiert.
      Erklären, warum ein Entry Point nur ~9 Zeilen hat.
- [ ] **Die Dateitypen** je eine Zeile: Paletten (nur Farbe, §1 Primitive /
      §2 Semantic / §3 Chart Series / §4 Radzen-Mapping), Shared Tokens
      (Struktur), `components/blazor/` (Radzen-Upstream, **unangetastet**),
      `_css-variables.scss` (übersetzt SCSS → `--rz-*` in `:root`),
      `_qb-patches.scss` (was sich nicht als Token ausdrücken lässt).
- [ ] **Die Theme-Varianten** — was `-base`, `-dark` und `-wcag` bedeuten.
      `$base: true` = nur `.rz-*`-Klassen, keine nackten `h1`/`body`/Scrollbars;
      für Host-Apps mit eigenem CSS-Reset.
- [ ] **Entscheidungstabelle: "Ich will X ändern — wo fasse ich hin?"**
      Farbe → Palette. Abstand/Radius/Struktur für alle QB-Themes →
      Shared Tokens. Nur für einen Kunden → dessen Palette. Komponente stylen →
      Token-Datei. Regel, die sich nicht als Token ausdrücken lässt → Patches
      (und dort begründen, warum).
- [ ] **Kochrezept: neues Produkt / neuer Kunde / neues Projekt anlegen.**
      Palette mit `@import` der Elternpalette + Deltas, dazu die Entry Points.
      `palettes/_invyflow.scss` als Vorbild nennen.
- [ ] **Warum `components/blazor/` tabu ist** — 85 Upstream-Dateien, null eigene
      Commits, damit Radzen-Updates mergebar bleiben. Deshalb existiert die
      Override-Ebene in den Tokens.
- [ ] **Der Verifikations-Workflow** (Baseline-Compile + regelgranularer Diff) —
      aus dieser TODO übernehmen, sobald sie abgearbeitet ist.
- [ ] **Auslieferung** — wie das kompilierte CSS in eine App kommt. Sobald der
      Punkt unter „Auslieferungskette" geklärt ist, hier den Soll-Weg
      dokumentieren statt des heutigen Handkopie-Zustands.

### Nicht vergessen

- [ ] Konkrete Beispiele statt Abstraktion. Ein durchgerechneter Pfad sagt mehr
      als drei Absätze Theorie — z. B. wie `$brand-1000` aus der Odysys-Palette
      über die Farb-Map und `_css-variables.scss` als `--rz-primary` im Button
      landet.
- [ ] Zeilennummern-Verweise sparsam einsetzen, die veralten. Dateinamen und
      Variablennamen sind stabiler.
- [ ] Kurz halten. Wer das liest, will loslegen, nicht ein Handbuch durcharbeiten.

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

- [ ] **Patch-Import verschieben** hinter `@import 'components'` in
      `_components.scss`. Dann entfallen die `!important` in Patch 2, 3 und 12.
      Eigener Schritt, weil er die Kaskade ändert und visuell geprüft werden muss.

---

## Paletten-Vererbung

- [ ] **`palettes/_odysys.scss` auf `@import 'qb'` umstellen.** Aktuell ein
      Copy-Paste-Fork: 144 Variablen, deren Namen sich von `_qb.scss` in genau
      einer unterscheiden (`$grey-light-300`). Verbesserungen an der QB-Basis
      erreichen dadurch InvyFlow automatisch und Odysys gar nicht.
      Erwartete Schrumpfung auf ~40 Variablen.
      Vorbild ist `palettes/_invyflow.scss` — 9 Zeilen, `@import 'qb'` + Deltas.
- [ ] `palettes/_odysys-dark.scss` ebenso — geht erst sinnvoll, wenn die
      Primitiv-Namen entkoppelt sind (Schritt 2).
- [ ] ~25 Komponenten-Tokens aus `_odysys-dark.scss` nach oben ziehen
      (`$panel-menu-item-background-color`, `$tabs-tab-selected-color`,
      `$input-focus-background-color`, `$dialog-title-background-color`, …).
      Die gehören in die Token-Ebene, nicht in eine Palette.

---

## Dark Mode

Entschieden: Dark wird behandelt wie Light — QB-Basis, davon erben Produkt /
Kunde / Projekt per `@import` und überschreiben nur Deltas.

**Heutiger Zustand:** Es gibt gar keine QB-Dark-Basis. Dark existiert nur als
`palettes/_odysys-dark.scss` — eine freistehende Datei mit 354 Zeilen und 192
Variablen, die nichts importiert. InvyFlow und QB haben überhaupt kein
Dark-Theme.

- [ ] `palettes/_qb-dark.scss` anlegen — die fehlende Basis. Inhalt aus
      `_odysys-dark.scss` ableiten, aber auf QB-Markenfarben.
- [ ] `palettes/_odysys-dark.scss` auf `@import 'qb-dark'` + Deltas umstellen.
      Erwartete Schrumpfung ähnlich wie beim Light-Theme.
- [ ] Entry Points `qb-dark.scss` und `qb-dark-base.scss` anlegen
      (9-Zeilen-Muster, `$theme-dark: true`).
- [ ] InvyFlow bekommt Dark damit fast geschenkt: `palettes/_invyflow-dark.scss`
      als `@import 'qb-dark'` + Deltas, plus die zwei Entry Points.

**Voraussetzung für alles hier: Schritt 2.** Solange die Farb-Map Primitive mit
`-light-` im Namen referenziert, muss jede Dark-Palette ein Fake-Set dieser
Variablen mitschleppen — genau das macht `_odysys-dark.scss` heute (192 statt
144 Variablen). Eine QB-Dark-Basis vor Schritt 2 zu bauen würde diesen Fehler
nur vervielfachen.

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

## Auslieferungskette (unabhängig vom Refactoring)

Der wackeligste Teil, aufgefallen beim Prüfen der Host-App:

- [ ] `D3.Web` referenziert `Radzen.Blazor 7.3.3` von **nuget.org** — das
      offizielle Paket, das kein einziges QB-Theme enthält. Das Styling kommt
      stattdessen aus `D3.Web/wwwroot/css/odysys-base.css`, einer
      byte-identischen **Handkopie** des Repo-Kompilats vom 28.07.
- [ ] Folge: Änderungen hier erreichen die App erst, wenn jemand neu baut und
      kopiert. Auch `Radzen.Blazor/wwwroot/css/` ist älter als die letzten
      SCSS-Commits, die Kopie in der App also doppelt veraltet.
- [ ] Klären: eigener NuGet-Feed für das Fork-Paket, oder ProjectReference?

**Vorerst zurückgestellt (Entscheidung 2026-08-10):** Das fertige CSS wird am
Ende von Hand ins Projekt kopiert und dort geprüft. Der Punkt bleibt offen,
blockiert aber nichts — er ist unabhängig vom Refactoring.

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
