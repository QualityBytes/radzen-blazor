# QB-Themes für Radzen.Blazor

Dieser Ordner enthält die Theme-Familie von Quality Bytes: eine gemeinsame
Basis und davon abgeleitete Themes für Produkte, Kunden und Projekte.

Wer nur schnell etwas ändern will, springt zu
[Wo fasse ich hin?](#wo-fasse-ich-hin).

---

## Das Schichtenmodell

```
Radzen-Upstream     components/blazor/     Struktur ohne Farbe — nicht anfassen
        ↓
QB-Basis            palettes/_qb.scss      unsere Farben
                    qb/                    unsere Struktur-Entscheidungen
        ↓
Produkt / Kunde     _invyflow.scss         eigenes Produkt
                    _odysys.scss           Kunde
        ↓
Projekt             (optional)             z. B. _odysys-skai4.scss
```

Jede Ableitung besteht **nur aus Deltas**, nie aus Kopien. `_odysys.scss`
sind 78 Zeilen mit 22 Variablen — alles, was Odysys von QB unterscheidet.
Die übrigen 141 der 163 Farbwerte kommen aus `_qb.scss`.

Die **Projektebene ist optional**. Soll beim Kunden alles gleich aussehen,
existiert schlicht keine Projektdatei — kein Flag, kein Sonderfall. Braucht
ein Projekt eigene Farben, importiert es die Kundenpalette statt der
QB-Basis. Die Kette ist so lang wie nötig.

---

## Das Kernprinzip: `!default`

Alles hängt an einer SCSS-Eigenheit: `$x: wert !default;` setzt `$x` nur,
wenn es noch keinen Wert hat. **Wer zuerst kommt, gewinnt.**

Deshalb ist die Importreihenfolge die eigentliche Architektur:

```scss
// odysys.scss — ein Entry Point, neun Zeilen
@import 'variables';
@import 'mixins';
$theme-name: odysys;

@import 'palettes/odysys';      // ① Farben festnageln
@import 'qb-shared-tokens';     // ② Struktur, füllt nur Lücken
@import 'fonts';
@import 'components';           // ③ Radzen + CSS-Variablen
```

Die Palette setzt Farben **ohne** `!default` und gewinnt damit gegen alles,
was später kommt. Die QB-Tokens und die Radzen-Komponenten nutzen `!default`
und füllen nur, was noch offen ist.

### Die Ausnahme, die man kennen muss

Innerhalb der Paletten gilt das umgekehrt: `_qb.scss` nutzt `!default`, damit
Kunden es überschreiben können. Und dort entscheidet die **Position** eines
Deltas, ob es überhaupt wirkt:

| | |
|---|---|
| **VOR dem Import** | Primitive (`$brand-fill-1000`, `$grey-light-500`), aus denen die Basis ihre semantischen Token berechnet |
| **NACH dem Import** | Semantische Token (`$text-brand`) und `$rz-*`-Mapping — die Basis liest sie nicht selbst |

Steht ein Primitiv nach dem Import, kommt es **nicht** an — lautlos, ohne
Compilerfehler. SCSS wertet sofort aus: `$fill-brand-strong` hat seinen Wert
schon berechnet, bevor das Delta gelesen wird.

Die Regel steht im Kopf jeder Palette. `palettes/_odysys.scss` zeigt beide
Blöcke.

---

## Welche Datei macht was

### Entry Points (ohne führenden Unterstrich)

Nur diese werden kompiliert — je eine `.css` in `wwwroot/css/`:

```xml
<!-- Radzen.Blazor.csproj, Zeile 66 -->
<SassFile Include="$(MSBuildProjectDirectory)/themes/**/*.scss" />
```

Achtung, hier stand lange ein `Exclude` auf `_*.scss` — das gibt es nicht.
Der Glob nimmt **alles** mit, auch die Partials in `qb/` und `palettes/`.
Dass daraus keine `_scales.css` entsteht, liegt allein an der
Unterstrich-Konvention von Sass. Wer eine neue Datei anlegt, die *kein*
Entry Point sein soll, muss sie also mit `_` benennen — der Ordner schützt
nicht.

Sie enthalten fast keinen Code, nur Konfiguration und Imports. Derzeit 34
Stück, nach dem Muster `<marke>[-dark][-base].scss`: **14 aus der
QB-Familie** (`qb`, `odysys`, `invyflow`) und 20 Radzen-eigene, die
`_qb-shared-tokens.scss` nicht importieren.

### Partials (mit führendem Unterstrich)

| Datei | Rolle |
|---|---|
| `palettes/_*.scss` | **nur Farbe.** §1 Primitive, §2 semantische Token, §3 Chart-Serien, §4 Radzen-Mapping |
| `_qb-shared-tokens.scss` | Orchestrator, 24 Zeilen, fünf Imports |
| `qb/_constants.scss` | Radius, Fontsize, Schatten, Rahmen |
| `qb/_colors-map.scss` | die Brücke zu Radzens Farbvokabular |
| `qb/_typography.scss` | die `$text`-Map |
| `qb/_tokens.scss` + `qb/tokens/` | Komponenten-Tokens, ein File je Komponente |
| `qb/_patches.scss` | CSS-Regeln, die sich nicht als Token ausdrücken lassen |
| `_css-variables.scss` | schreibt am Ende alle SCSS-Werte als `--rz-*` nach `:root` |
| `components/blazor/` | **Radzen-Upstream, tabu** — siehe unten |

---

## Ein Wert von der Palette bis zum Button

Am Beispiel der Odysys-Markenfarbe:

```
palettes/_odysys.scss    $brand-fill-1000: #2B3556FF;        ← Delta vor dem Import
palettes/_qb.scss        $fill-brand-strong: $brand-fill-1000 !default;
qb/_colors-map.scss      "primary": $fill-brand-strong
_css-variables.scss      --rz-primary: #2b3556
components/_button.scss  $button-base-background-color: var(--rz-primary) !default;
_css-variables.scss      --rz-button-base-background-color: var(--rz-primary)
                         .rz-button { background-color: var(--rz-button-base-background-color) }
```

Zwei Dinge fallen daran auf:

- Ab `_css-variables.scss` läuft alles über CSS-Custom-Properties. Eine
  Host-App kann `--rz-primary` zur Laufzeit überschreiben, ohne neu zu bauen.
- Die Komponente kennt weder Odysys noch QB. Sie liest `var(--rz-primary)`.

---

## Die Theme-Varianten

| Suffix | Bedeutung |
|---|---|
| *(keins)* | Vollversion — stylet auch nackte `h1`, `body`, Scrollbars |
| `-base` | **nur `.rz-*`-Klassen.** Für Host-Apps mit eigenem CSS-Reset |
| `-dark` | Dark Mode |
| `-wcag` | Kontrast-Overlay, wird **nach** dem Theme geladen |

`-base` wirkt über `$base: true` und `@if $base == false`-Blöcke in
`_typography.scss` und `_scrollbar.scss`.

### Light und Dark: zwei Rampen je Farbfamilie

Die Primitive heißen nach ihrer **Rolle**, nicht nach dem Modus:

| Rampe | wofür |
|---|---|
| `$brand-fill-*` | deckende Fläche, die Text trägt (Buttons, Header) |
| `$brand-accent-*` | Text, Rahmen, Icons **gegen** den Hintergrund |

Im Light-Theme sind beide identisch. Im Dark laufen sie auseinander — und
zwar je Marke unterschiedlich:

| | als Fläche (weisser Text) | als Akzent auf Dunkel |
|---|---|---|
| Odysys `#2B3556` | 12.03:1 ✓ | 1.50:1 ✗ → braucht hellen Akzent |
| QB `#93D5D9` | 1.65:1 ✗ | 9.58:1 ✓ → braucht dunkle Fläche |

Wer hier „doppelte" Primitive aufräumen will: Sie sind nicht doppelt. Eine
Dark-Palette braucht beide Rollen gleichzeitig.

---

## Wo fasse ich hin?

| Ich will … | Datei |
|---|---|
| eine Farbe für **alle** QB-Themes ändern | `palettes/_qb.scss` |
| eine Farbe nur für einen Kunden ändern | `palettes/_odysys.scss` |
| Radius / Abstand / Schatten global | `qb/_constants.scss` |
| eine Komponente umstylen | `qb/tokens/_<komponente>.scss` |
| etwas, das kein Token abdeckt | `qb/_patches.scss` — **mit Begründung** |
| Radzens Farbvokabular anpassen | `qb/_colors-map.scss` |

Die Token-Dateien heißen **wie in `components/blazor/`**. „Tabs sieht falsch
aus" → `qb/tokens/_tabs.scss`, ohne Nachdenken.

---

## Wie ändere ich etwas? Die Reihenfolge

Die Tabelle oben sagt, in *welche* Datei. Das hier sagt, *wie* — und zwar
immer in dieser Reihenfolge, nie in einer Variante davon:

1. **Bietet Radzen einen Token?** Dann den Token **belegen** — nie den
   Selektor übersteuern. Kopfleistenhöhe: `$rz-header-min-height` setzen,
   nicht `.rz-header` mit höherer Spezifität schlagen.
2. **Gibt es einen Parameter am Bauteil?** Dann den. `Wrap="FlexWrap.Wrap"`
   statt `flex-wrap` im CSS, `RadzenAlert` statt handgebautem Warnkasten.
3. **Tragen mehrere Stellen dieselbe Rolle?** Dann ein eigenes Bauteil.
4. **Sonst** ein Anker auf einem einfachen Element plus `::deep` — und der
   Eintrag gehört nach `qb/_patches.scss` bzw. `qb/_patches-late.scss`, mit
   Begründung und Upstream-Kandidat.

Dazu, ohne Ausnahme: kein `!important` (einzige Ausnahme ist das Abschalten
von Bewegung), keine Rückfallwerte in `var()` — fehlt ein Token, wird er
angelegt —, z-Werte aus der Ebenenordnung statt frei gewählt, und Farben,
Radien und Abstände nur aus `--qb-*`.

### Warum „belegen" und nicht „übersteuern"

Das ist keine Stilfrage, sondern die Vorbereitung darauf, Radzen später zu
ersetzen.

**Ein Token ist eine Fassung, keine Quelle.** `$rz-header-min-height:
var(--qb-...)` heißt: die Entscheidung liegt in `--qb-*`, Radzen ist nur die
Leitung. Beim Austausch löschst du eine Zeile, der Wert bleibt.

**Ein Selektor-Override koppelt an Radzens DOM und Klassennamen** — das
Brüchigste, was es gibt, und genau das, was beim Austausch verschwindet.
`.rz-header { min-height: 46px }` zeigt danach auf eine Klasse, die es nicht
mehr gibt; die Absicht muss neu hergeleitet werden.

**Und es ist greifbar.** `grep -r -- "--rz-" qb/` liefert die vollständige
Liste der Berührungspunkte mit Radzen — benannt und zählbar. Mit verstreuten
Selektor-Overrides gibt es diese Liste nicht.

**Ein Token kann die Kaskade nicht verlieren, ein Selektor schon.** Bei
gleicher Spezifität gewinnt Radzens spätere Regel. Genau daran ist der
Duplizieren-Button gescheitert: im Kompilat stand alles richtig, gerendert
kam 1.75:1 und unlesbarer Text heraus. Deshalb gibt es
`qb/_patches-late.scss`, das in den Entry Points **nach** `components`
importiert wird.

**Die Grenze der Regel:** man erbt Radzens Granularität. Für Feldhöhen gibt
es keinen Token — die Höhe entsteht aus Padding und Line-Height. Dafür ist
Schritt 4 da, und Patch 18 ist genau dieser Fall.

**Dieselbe Sache immer auf demselben Weg.** Wenn `min-height` an drei
Bauteilen auf drei Wegen gelöst ist, ist das ein Mangel für sich — auch wenn
jede Einzellösung funktioniert. Und: eine halb umgestellte Datei ist
schlimmer als eine nicht umgestellte, weil der nächste Leser nicht weiß,
welche Konvention gilt.

---

## Neues Produkt / neuer Kunde / neues Projekt

**1. Palette anlegen** — `palettes/_kunde.scss`:

```scss
// Primitive VOR dem Import
$brand-fill-1000: #2B3556FF;
$brand-fill-800:  #2B3556CC;
$brand-fill-200:  #2B355633;
$brand-fill-50:   #2B35560D;

@import 'qb';        // bzw. 'odysys' für ein Projekt unter einem Kunden

// Semantische Token und $rz-*-Mapping NACH dem Import
$background-raised: $grey-solid-50;
```

**2. Entry Points anlegen** — `kunde.scss`, nach dem 9-Zeilen-Muster oben.
Je nach Bedarf zusätzlich `kunde-base.scss`, `kunde-dark.scss`,
`kunde-dark-base.scss`.

**3. Dark analog** — `palettes/_kunde-dark.scss` mit `@import 'qb-dark'`.
Dort braucht es meist beide Rampen: `$brand-fill-*` behält den deckenden Ton,
`$brand-accent-*` wird der auf dunklem Grund lesbare.

Vorbilder: `_odysys.scss` (echte Deltas), `_invyflow.scss` (noch ohne).

---

## Was tabu ist — und es ist mehr als `components/blazor/`

Hier stand lange nur `components/blazor/`. Tatsächlich haben **fünf
Wurzel-Partials** ebenfalls ausschliesslich Upstream-Commits:

| Datei | |
|---|---|
| `components/blazor/` | 85 Dateien, die Komponenten selbst |
| `_mixins.scss` | verzweigt zur Compile-Zeit auf `$theme-dark` |
| `_css-variables.scss` | schreibt alle `--rz-*` nach `:root` |
| `_components.scss` | Sammel-Import der Komponenten |
| `_variables.scss` | Theme-Flags (`$base`, `$theme-dark`, …) |
| `_fonts.scss` | die `@font-face`-Blöcke |

Dazu `Radzen.Blazor.csproj`. Deshalb hängt der Build über eine eigene
`Directory.Build.targets` an, nicht über die Projektdatei.

Prüfen lässt sich das jederzeit:

```bash
git log --format='%an' -- <datei> | sort -u
```

Stehen dort nur Radzen-Autoren, ist die Datei tabu. Das kostet zweimal
Umweg, den man kennen muss: `_fonts.scss` darf keinen zweiten
`@font-face`-Block bekommen (deshalb liegt der Alias `'Source Sans 3'` in
`qb/_patches-late.scss`), und `_mixins.scss` lässt sich nicht entzweigen
(deshalb erzeugt ein Build-Schritt das Dark-Overlay).

**Null eigene Commits ist Absicht:** So bleiben
Radzen-Updates mergebar. Der Preis ist die Override-Ebene in `qb/tokens/` —
413 der dortigen 424 Variablen existieren auch im Upstream. Das ist kein
Duplikat, sondern der Zweck.

Wenn eine Komponente sich nicht über Variablen steuern lässt, gehört die
Regel nach `qb/_patches.scss` — nicht in die Upstream-Datei.

---

## Änderungen prüfen

Jede Änderung am SCSS lässt sich gegen ein Baseline-Kompilat prüfen. Bei
einem Refactoring muss das Ergebnis **byte-identisch** sein; bei einer
inhaltlichen Änderung zeigt der Diff genau, was sich verschoben hat.

```bash
cd Radzen.Blazor/themes
SASS="$HOME/.nuget/packages/dartsassbuilder/1.1.0/tool/DartSassBuilder.exe"
FILES=$(ls *.scss | grep -v '^_' | sed "s|^|$(pwd -W)/|")

"$SASS" files $FILES --outputstyle compressed
mkdir -p /tmp/baseline && cp *.css /tmp/baseline/ && rm -f *.css

# … ändern …

"$SASS" files $FILES --outputstyle compressed
for f in *.css; do
  cmp -s "$f" "/tmp/baseline/$f" && echo "OK  $f" || {
    echo "ABWEICHUNG $f:"
    diff <(sed 's/}/}\n/g;s/;/;\n/g' "/tmp/baseline/$f") \
         <(sed 's/}/}\n/g;s/;/;\n/g' "$f") | grep '^[<>]'
  }
done
rm -f *.css
```

Der Diff muss **regelgranular** sein (Aufsplitten an `}` und `;`). Sonst
landet der ganze `:root`-Block auf einer Zeile und jede Kleinigkeit sieht
aus wie eine Totaländerung.

Erzeugte `.css` immer wieder löschen — der reguläre Build legt sie sonst
doppelt an.

---

## Auslieferung

Der Build kompiliert nach `Radzen.Blazor/wwwroot/css/`. Von dort wird das
CSS **von Hand** in die Host-App kopiert, nach `wwwroot/css/`. `ThemeService`
lädt es dort, weil es den Pfad `css/<theme>-base.css` bildet.

Zu kopieren sind nur die `-base`-Varianten — `ThemeService` hängt immer
`-base.css` an.

Zwei Dinge, die man dabei wissen muss:

- **Änderungen hier erreichen keine App automatisch.** Wer etwas ändert, muss
  neu bauen und kopieren.
- **Der Pfad kommt aus `ThemeService.Embedded`.** Die Eigenschaft sagt, ob ein
  Theme *im NuGet-Paket* liegt. Die QB-Themes stehen dort bewusst nicht drin —
  sie werden hier gebaut, aber per Kopie ausgeliefert. Wer sie einträgt, lässt
  die App auf eine Datei zeigen, die es im Paket nicht gibt.

---

## Offene Punkte

`TODO.md` im selben Ordner führt den Stand. Zwei Dinge, die beim Lesen des
Codes irritieren könnten und dort begründet sind:

- **`qb/_patches.scss`** enthält 8 CSS-Regeln. Jede ist ein offener Posten
  mit Upstream-Kandidat, kein Dauerzustand.
- **`on-primary` bei QB**: Weisser Text auf der QB-Markenfläche erreicht nur
  1.65:1. Das betrifft Light und Dark gleichermaßen und ist eine
  Markenentscheidung, keine technische.
