# Rollen-Landkarte: `--qb-*`

Entscheidungsgrundlage für den Umbau der Theme-Familie auf eine
`--qb-*`-Semantikebene. Diese Datei beantwortet eine Frage: **welche Rolle
heißt künftig wie, und welchen Wert hat sie heute?**

**Stand: Phase 1 fertig, Phase 2 teilweise.** 29 `--rz-*` lesen die
QB-Ebene bereits; Dark ist noch ein zweites Kompilat. Details und der Weg
zur einen Datei stehen in [../TODO.md](../TODO.md) unter „Umbau auf die
`--qb-*`-Ebene"; was die Ebene enthält, unten unter
[Stand der Umsetzung](#stand-der-umsetzung).

Aufbau und Kaskade der Themes erklärt [../README.md](../README.md); der
Arbeitsstand steht in [../TODO.md](../TODO.md).

---

## Die drei Quellen

| Quelle | Vokabular | Rolle in diesem Umbau |
|---|---|---|
| **Fork** — `themes/palettes/`, `themes/qb/` | `$text-strong`, `$fill-brand-strong` → `--rz-*` | Hier liegen die Werte. Bleibt vorerst Quelle der Wahrheit. |
| **DocumentServer** — `QualityBytes.Core.Blazor/wwwroot/themes/default/` | `--qb-primary`, `--qb-surface`, `--qb-space-md` | **Gibt die Namen vor.** Nicht als Abhängigkeit, nur als Vorbild. |
| **SKAI4 UI-UX-Grundlage** — Kapitel 6, 7, 16 | `--qb-color-primary`, `--qb-surface-card` | Gibt die **Rollen** vor, die es geben muss — inklusive der, die heute fehlen. |

Mittelfristig wird eine eigene QB-UI-Bibliothek die Quelle. Bis dahin gilt:
die `--qb-*`-Ebene entsteht **im Fork**, aber so, dass sie später
unverändert herausgehoben werden kann. Deshalb steht in ihr kein `rz`, kein
`odysys` und kein `radzen`.

### Der Befund, der den Umbau klein macht

Der Fork **hat die Semantikebene schon** — `palettes/_qb.scss` §2 definiert
`$text-strong`, `$stroke-weak`, `$fill-brand-strong`, `$background-raised`.
Light und Dark benutzen dieselben Namen und unterscheiden sich nur in den
Primitiven darunter (`palettes/_qb.scss` gegen `palettes/_qb-dark.scss`).

Es fehlen also nur zwei Dinge:

1. Diese Ebene wird nie als CSS-Variable ausgegeben — `_css-variables.scss`
   schreibt ausschließlich `--rz-*`.
2. Die Namen sind andere als im DocumentServer.

Dass Light und Dark strukturgleich sind, ist die Voraussetzung dafür, dass
Dark Mode eine **zweite Belegung derselben Ebene** werden kann statt eines
zweiten Kompilats.

---

## Die Namensregel

Das Vokabular des DocumentServers gilt, samt seinem Muster: jede
Farbfamilie hat bis zu fünf Rollen.

```
--qb-<familie>              die Farbe selbst, als Fläche
--qb-<familie>-light        aufgehellte Fläche (Hover auf gefüllt)
--qb-<familie>-background   dezente Tint-Fläche
--qb-<familie>-border       Rahmen in dieser Familie
--qb-on-<familie>           Text/Icon AUF der gefüllten Fläche
```

Neue Rollen folgen diesem Muster, statt ein eigenes zu erfinden. Wo die
Grundlage einen anderen Namen für dieselbe Rolle nennt, gewinnt der
DocumentServer-Name; die Grundlage-Spalte unten ist die Übersetzungshilfe
und muss in Kapitel 6 nachgetragen werden.

**Keine Rückfallwerte.** `var(--qb-x, #fff)` ist verboten. Fehlt ein Token,
wird es angelegt — sonst greift im Dunkelmodus der helle Rückfallwert.

---

## Flächen und Linien

Odysys-Werte. `→` markiert, wo Odysys von der QB-Basis abweicht.

| Zielname | Grundlage nennt es | Fork heute | Light | Dark |
|---|---|---|---|---|
| `--qb-background` | `--qb-surface-canvas` | `$background-raised` ¹ | `#F5F6FA` → | `#1D2426` |
| `--qb-surface` | `--qb-surface-card` | `$background-base` | `#FFFFFF` | `#12171A` |
| `--qb-surface-raised` | `--qb-surface-raised` | `$background-overlay` | `#F5F6FA` → | `#293133` |
| `--qb-surface-sunken` | — | `$background-sunken` | `#F5F6FA` | `#293133` |
| `--qb-surface-hover` | `--qb-surface-hover` | `$fill-hover` | `#4A54540A` | `#FFFFFF0F` |
| `--qb-surface-border` | `--qb-border-subtle` | `$stroke-weak` | `#4A54541A` | `#FFFFFF1F` |
| `--qb-border-strong` | `--qb-border-default` | `$stroke-strong` | `#4A54549E` → | `#FFFFFF99` |
| `--qb-surface-inverse` | — | `$background-inverse` | `#12171A` | `#F5F6FA` |

¹ Verwirrend, aber so gewachsen: der **Seiten**hintergrund kommt aus
`$background-raised`, weil `qb/_constants.scss` `$rz-body-background-color`
darauf setzt. `$background-base` ist die Karte. Die `--qb-*`-Namen drehen
das auf die Bedeutung zurück — beim Umbau nicht mechanisch übersetzen.

**Offener Punkt:** Karte (`#FFFFFF`) und Seite (`#F5F6FA`) unterscheiden
sich um 1.04:1. Der Prototyp trennt deutlicher (`#ffffff` auf `#eef1f4`,
1.10:1) und ist zusätzlich flach, hat also keinen Schatten, der die Kante
erklärt. Bei „durchgehend flach" trägt allein dieser Kontrast die
Kartenkante.

## Marke, Interaktion, Signal

Die inhaltlich wichtigste Tabelle: hier entscheidet sich, ob Knopf und Link
unterscheidbar sind.

| Zielname | Grundlage | Fork heute | Light | Dark |
|---|---|---|---|---|
| `--qb-primary` | `--qb-color-primary` | `$fill-brand-strong` | `#2B3556` | `#2B3556` |
| `--qb-on-primary` | — | Farb-Map `"on-primary"` | `#FFFFFF` | `#FFFFFF` |
| `--qb-primary-accent` | `--qb-color-brand` | `$text-brand` / `$brand-accent-1000` | `#2B3556` | **`#97ADFC`** |
| `--qb-primary-background` | — | `$fill-brand-weak` | `#2B35560D` | `#97ADFC0D` |
| `--qb-primary-border` | — | `$stroke-brand-strong` | `#2B3556CC` | `#97ADFCCC` |
| `--qb-interactive` | `--qb-color-interactive` | `$qb-interactive` ² | `#1A86B0` | `#45A9D6` |
| `--qb-interactive-strong` | `--qb-color-interactive-strong` | `$qb-interactive-strong` | `#116588` | `#6FC0E8` |
| `--qb-interactive-background` | `--qb-color-interactive-soft` | `$qb-interactive-background` | `#E3F1F8` | `#14303F` |
| `--qb-interactive-border` | — | `$qb-interactive-border` | `#1A86B0` | `#45A9D6` |
| `--qb-signal` | `--qb-color-signal` | `$qb-signal` | `#F7A600` | `#FFC24B` |
| `--qb-signal-background` | `--qb-color-signal-soft` | `$qb-signal-background` | `#FBEFD2` | `#3A2E12` |

² **Entschieden am 2026-08-13: die Werte des Prototyps gelten.** Die Rolle
gab es im Fork zunächst nicht — sie war auf die Info-Severity gelegt
(`#1974A8` / `#7EC0E6`). Die Odysys-Palette trägt seit `d31a44a5` die
`--accent`-Werte aus Kompakt-Konzept v3; diese Tabelle beschrieb bis heute
noch den Zustand davor.

Die Grundlage führt das in Kapitel 6 als **Entscheidung 1** und empfiehlt
dort, `--qb-color-interactive` auf den Wert von `--rz-info` zu legen —
Begründung: „Sonst kollidieren Knopf und Link." Das Ziel dieser Empfehlung
ist erfüllt, der Weg weicht ab: Interaktion ist eine **eigene** Rolle mit
eigenem Wert, nicht die Info-Severity unter zweitem Namen. Bei Widersprüchen
gewinnt das Konzept (so steht es im Kopf von
[UI-INVENTAR.md](../../../../D3.Data/D3.Web/UI-INVENTAR.md)).

**Nebenbefund, nicht behoben:** `--qb-interactive` (`#1A86B0`) und
`--qb-info` (`#1974A8`) liegen jetzt 13 Punkte auseinander — sichtbar
verschieden sind sie damit nicht, formal getrennt schon. Wer die Trennung
*sehen* will, muss einen der beiden Töne bewegen; das ist eine eigene
Entscheidung und keine Folge dieser.

### Warum `primary` und `primary-accent` beide gebraucht werden

Das ist die Zwei-Rampen-Logik aus [../README.md](../README.md), nur
umbenannt. `--qb-primary` ist die **Fläche**, die weißen Text trägt: Navy
funktioniert dafür in beiden Modi (12.03:1). `--qb-primary-accent` ist der
Markenton **gegen** den Seitenhintergrund — Navy auf dunklem Grund erreicht
nur 1.50:1 und muss im Dark zu `#97ADFC` aufhellen.

Wer die beiden zusammenlegt, setzt im Dunkelmodus weißen Text auf helles
Periwinkle. Der DocumentServer braucht die Unterscheidung nicht, weil die
QB-Marke `#93D5D9` hell ist und dort umgekehrt die *Fläche* das Problem
ist — dieselbe Mechanik, andere Richtung.

### Die drei neuen Werte ✅ in der Palette

| | Light | Dark | Herkunft |
|---|---|---|---|
| `--qb-signal` | `#F7A600` | `#FFC24B` | Odysys-Gelb, „hier ist etwas zu tun" |
| `--qb-signal-background` | `#FBEFD2` | `#3A2E12` | Fläche dazu |
| `--qb-interactive-strong` | `#116588` | `#6FC0E8` | Links, gedrückter Zustand |

Zwei Werte weichen zwischen Prototyp und Fork geringfügig ab. Sie sind
**verschieden entschieden**, und das ist kein Versehen:

| | Prototyp | Fork | gilt | warum |
|---|---|---|---|---|
| Interaktion | `#1a86b0` | `#1974A8` | **Prototyp** | Eigene Rolle, siehe ² oben. |
| Marke | `#2b3455` | `#2B3556` | **Fork** | Die Grundlage nennt das „praktisch identisch"; der Fork-Wert ist der Odysys-Markenwert und trägt weissen Text mit 12.03:1. |

**`--qb-signal` gegen `--qb-warning` nicht vermengen.** Signal heißt „zu
erledigen", Warnung heißt „Missstand". Grundlage Kapitel 20, Punkt 12 nennt
den Warnchip, in dem heute beide zusammenstehen.

## Text

| Zielname | Fork heute | Light | Dark |
|---|---|---|---|
| `--qb-text` | `$text-strong` | `#395454E6` | `#FFFFFF` |
| `--qb-text-muted` | `$text-weak` | `#4A5454C9` → | `#FFFFFFC7` |
| `--qb-text-disabled` | `$text-disabled` | `#4A545499` → | `#FFFFFF73` |

Namen und Rollen deckungsgleich mit dem DocumentServer. Nichts zu
entscheiden.

## Severity

Für jede Familie gilt dasselbe Muster; `<f>` steht für `error`, `warning`,
`success`, `info`.

| Zielname | Fork heute | Light | Dark |
|---|---|---|---|
| `--qb-<f>` | `$fill-<f>-strong` | Fläche, weißer Text | identisch |
| `--qb-<f>-accent` | `$text-<f>` | = Fläche | **aufgehellt** |
| `--qb-<f>-background` | `$fill-<f>-weak` | 5 % Tint | 5 % Tint |
| `--qb-<f>-border` | `$stroke-<f>-strong` | 80 % | 80 % |
| `--qb-on-<f>` | Farb-Map | `#FFFFFF` | `#FFFFFF` |

Werte:

| Familie | Fläche (beide Modi) | Akzent Light | Akzent Dark |
|---|---|---|---|
| `error` | `#C73A3A` | `#C73A3A` | `#FF9C9C` |
| `warning` | `#87691D` → | `#87691D` → | `#E0BF70` |
| `success` | `#067A58` | `#067A58` | `#77C7AF` |
| `info` | `#1974A8` | `#1974A8` | `#7EC0E6` |

`--qb-<f>-accent` ist die Rolle, die im Dark-Theme fünf Kontrastfehler
behoben hat (siehe [../TODO.md](../TODO.md), Schritt 2). Sie darf beim
Umbenennen nicht mit `--qb-<f>` zusammenfallen.

Der DocumentServer nennt die Aufhellung `--qb-<f>-light` und meint damit
eine hellere *Fläche*, nicht den Akzent gegen den Hintergrund. Das ist
derselbe Fallstrick, der in der TODO unter „`-light` bleibt fill,
`-lighter` wurde korrigiert" steht. Deshalb hier `-accent`, nicht `-light`.

## Struktur: Radius, Schatten, Bewegung, Abstand

| Zielname | Fork heute | Grundlage fordert |
|---|---|---|
| `--qb-radius-card` | `$rz-border-radius: 8px` | `0.1875rem` (3 px) |
| `--qb-radius-control` | **kein eigener Token** ³ | `0.125rem` (2 px) |
| `--qb-shadow-1` … | `$rz-shadow-1…10`, gefüllt | flach; Schatten nur bei Overlays |
| `--qb-transition-base` | `$rz-transition: 0.1s linear` ⁴ | `0.2s ease` |
| `--qb-space-xxs … xxl` | **fehlt komplett** | 4-px-Basis, `xxs`–`xxl` |
| `--qb-z-*` | **fehlt komplett** | verbindliche Skala, siehe unten |

³ Der Fork kennt nur **einen** Radius für alles. Karte und Bedienelement zu
trennen ist damit keine Wertänderung, sondern ein neuer Token — jede Stelle
in `qb/tokens/`, die heute `$rz-border-radius` liest, muss sich für eine der
beiden Rollen entscheiden.

⁴ Liegt in `components/blazor/_utilities.scss`, also **im Upstream**, und
wird vom Fork nicht überschrieben. `0.1s linear` gegen die geforderten
`0.2s ease` ist eine sichtbare Änderung an jeder Animation im System.

Abstände und Ebenen übernimmt der DocumentServer-Satz unverändert
(`_variables.scss`, `$qb-space-base: 4px`). Die Ebenenordnung der Grundlage
ist feiner als dessen vier Stufen und ersetzt sie:

| Ebene | z | Ebene | z |
|---|---|---|---|
| Seitenleiste | 20 | Sheet | 75 |
| Maskenkopf | 30 | Drawer | 81 |
| Speicherleiste | 35 | Skaila | 90 |
| Kopfleiste | 60 | Spotlight / Modal / Tastaturhilfe | 130 / 135 / 140 |

Heute wählt [StammdatenGrid.razor](../../../../D3.Data/D3.Web/Components/Shared/Grids/StammdatenGrid.razor)
`z-index: 1900` und `2000` frei. Genau dafür ist die Skala da.

## Dichte

Fehlt im Fork vollständig und im DocumentServer ebenso. Fünf Token, drei
Stufen, Standard ist **Kompakt**:

| Zielname | Kompakt | Komfort | Ultra |
|---|---|---|---|
| `--qb-density-field-height` | `1.875rem` | `2.125rem` | `1.625rem` |
| `--qb-density-gap-y` | `0.75rem` | `1rem` | `0.5rem` |
| `--qb-density-group-gap` | `1.5rem` | `2rem` | `0.875rem` |
| `--qb-density-row-height` | `2rem` | `2.375rem` | `1.75rem` |
| `--qb-density-font-size` | `0.875rem` | `0.875rem` | `0.8125rem` |

Sie hängen an einem Attribut am Wurzelelement, parallel zu `data-theme`.
Eine Maske setzt **keine** eigenen Höhen.

## Statusfarben der Positionen

**Entschieden am 2026-08-13, und am selben Tag korrigiert: die fünf
Chipsorten aus Kapitel 9.15 gelten.**

Zuerst war „auf vier Phasen bündeln" entschieden — auf meinen Vorschlag,
und bevor Kapitel 9.15 gelesen war. Das Kapitel gibt fünf Sorten vor, und
zwar **semantisch statt nach Phase**:

| Sorte | Rolle | Farbe |
|---|---|---|
| laufend | `--qb-status-laufend` | Akzent (`--qb-interactive`) |
| zu erledigen | `--qb-status-zu-erledigen` | Bernstein (`--qb-signal`) |
| abgeschlossen | `--qb-status-abgeschlossen` | Navy (`--qb-primary`) |
| ruhend | `--qb-status-ruhend` | neutral |
| Problem | `--qb-status-problem` | Gefahr (`--qb-error`) |

Der Unterschied ist nicht kosmetisch: Phasen sagen *wo im Ablauf*, die fünf
Sorten sagen *was zu tun ist*. Die Bündelung auf wenige Farben ist in beiden
Modellen richtig — die Achse ist verschieden.

Drei MUSS-Regeln aus 9.15 gehören dazu, weil sie die Tokenfrage entschärfen:

- **„Ein Chip trägt immer Text. Farbe allein ist keine Aussage."**
- **„Wo ein Statuscode fachlich benutzt wird, steht er im Chip:
  ‚61 · Rechnungsfreigabe'. Der Code verschwindet nicht, er wird erklärt."**
- „Der Punkt entfällt beim ruhenden Zustand — das unterscheidet ‚passiert
  nichts' von ‚läuft'."

Damit ist die alte Frage „welche zwölf Zustände sollen unterscheidbar sein"
gegenstandslos: unterscheidbar sind sie über den **Text**, die Farbe trägt
nur die Handlungsaussage.

Werte: Chip `0,6875rem / 600`, Radius `0,125rem` (eckig — v3 hat die Pille
abgeschafft, im Fork über `$badge-pill-border-radius` schon umgesetzt),
Polster `1 8`, Punkt 6 px. Bestand: `RadzenBadge` deckt den Chip ab, **der
Punkt fehlt**. Empfohlen ist ein `StatusChip`, der Sorte, Text und Punkt aus
dem Statuswert selbst bestimmt — dann kann ein Status nie zweimal
unterschiedlich eingefärbt werden.

**Offen bleibt die Zuordnung der 13 Zustände zu den fünf Sorten.** Die ist
fachlich, nicht gestalterisch, und wird gesondert festgelegt. Bis dahin
werden keine `--qb-status-*` angelegt.

Grundlage Kapitel 6, Entscheidung 3 empfiehlt, „die sieben D3-Statusfarben"
zu übernehmen. Diese Annahme trifft nicht zu — der Bestand in
[statuscolors.css](../../../../D3.Data/D3.Web/wwwroot/css/statuscolors.css)
hat **13 Statusklassen** plus `.status-default`, harte Hex-Werte und
durchgehend `!important`. Fünf haben eine eigene Farbe, **acht** teilen
`#881de3` und sind damit nicht unterscheidbar:

| sichtbar eigen | teilen `#881de3` |
|---|---|
| 1 unvollständig `#276dce`, 2 vollständig `#d91884`, 3 eingeplant `#2b81be`, 5 Einsatzbeginn `#08a155`, 6 Rechnung frei `#25644f` | 4 Rapportdruck, 7 Einsatzende, 8 Rechnungsdruck, 9 Faktura, 31 Klärung, 41 Einsatz erhalten, 51 Freimeldung, 71 nicht abrechenbar |

Hier stand vorher „zwölf Klassen" und „sieben davon" — nachgezählt sind es
13 und acht.

Der Grund gegen die naheliegende Variante „jedem Status eine eigene Farbe":
13 Flächenfarben, die auch im Dunkelmodus tragen, kann niemand
auseinanderhalten. Vier lassen sich unterscheiden, und die Information geht
nicht verloren, weil der Status als Text daneben steht.

### Was von der verworfenen Phasen-Variante bleibt

Die Zuordnungstabelle, die hier stand, ist entfallen — sie ordnete die 13
Zustände vier *Phasen* zu und war ohnehin als „nicht bestätigt" markiert.
Zwei Beobachtungen daraus gelten weiter und helfen bei der Zuordnung zu den
fünf Sorten:

- **31 Klärung** ist keine Phase und keine Stufe, sondern eine Ausnahme, die
  in jedem Zustand auftreten kann. In den fünf Sorten ist das genau
  **Problem**. Das Modell hat dafür also einen Platz, das Phasenmodell hatte
  keinen — ein Grund, warum die fünf Sorten besser passen.
- **71 nicht abrechenbar** ist kein Fortschritt, sondern ein Endzustand ohne
  Handlung: das ist **ruhend**, der Zustand ohne Punkt.

`statuscolors.css` bleibt bis zur Zuordnung unverändert in Betrieb.

---

## Was keinen Gegenpart hat

| Rolle | Lage |
|---|---|
| `--qb-font-heading` | Der DocumentServer nutzt Roboto Slab für Überschriften. Die Grundlage fordert **eine** Familie. Token anlegen, auf dieselbe Familie zeigen lassen. |
| `--qb-font-body` | Der Fork liefert bereits `SourceSans3VF` (Variable Font), nur unter dem Alias `'Source Sans Pro'` — genau der Migrationszustand, den Kapitel 7 beschreibt. Nur der Aliasname ist zu ergänzen. |
| `--qb-breakpoint-*` | Im DocumentServer vorhanden (600/960/1280/1600), die Grundlage prüft bei 1150/1100/760/480. Zwei unabhängige Rasterentscheidungen — vor der Übernahme abgleichen. |
| Ampelfarben | **Entschieden am 2026-08-13: nur Grün.** `--qb-ampel-green` wird angelegt (Erlös ≥ DB5, Grundlage Kapitel 20 Punkt 1), `-amber` und `-red` erst, wenn die Schwellen fachlich hinterlegt sind. Eine Ampel mit einer Farbe ist ehrlicher als drei Farben mit geratenen Grenzen. |
| Lucide-Symbole | Kein Token-Thema, aber ein **Ziel** — siehe unten. Radzen rendert seine eigenen Symbole als Icon-Font aus `components/blazor/`; für Radzen-Interna nicht ohne Upstream-Eingriff ersetzbar. |

---

## Ziel: Material Icons durch Lucide ersetzen

Festgehalten am 2026-08-13, weil es vorher nur als „geht nicht" in der
Tabelle oben stand und der eigentliche Grund fehlte.

**Warum.** Lucide lässt sich um **eigene Symbole erweitern** — das ist der
Ausschlag, nicht der Stil. Bei Material Icons hängt jedes fehlende Symbol
an Google. Der Prototyp nutzt durchgehend Lucide, und Kapitel 9 der
Grundlage beschreibt Symbole mit `stroke-width: 1.6` und
`1,375 × 0,875rem` — also Strichsymbole, keine gefüllten.

**Was daran schwierig ist.** Zwei Sorten Symbole sind zu unterscheiden:

| | Herkunft | Ersetzbar |
|---|---|---|
| Symbole in **unserem** Markup (`Icon="add"`, `RadzenIcon`) | wir setzen den Namen | ja, ohne Upstream-Eingriff |
| Symbole in **Radzens Interna** — Dropdown-Pfeil, Sortierpfeil, Kalender, Baum-Aufklapper, Pager | Icon-Font aus `components/blazor/`, im SCSS über `content:` gesetzt | nur über die Token-/Patch-Ebene, und nicht für alle |

Die erste Gruppe ist der Nutzen, die zweite der Aufwand. Solange beide
gemischt sind, stehen zwei Symbolsprachen nebeneinander — genau der
Zustand, den die beiden Felddarstellungen bis heute auch hatten.

**Noch nicht entschieden:** ob Lucide als Icon-Font, als SVG-Sprite oder
als Blazor-Komponente je Symbol kommt. Das entscheidet, wie weit die
zweite Gruppe erreichbar ist, und gehört vor den ersten Handgriff.

Kein Token-Thema: es gibt keinen `--qb-icon-*`-Wert zu setzen. Was Tokens
brauchen, sind Größe und Strichstärke, sobald die Quelle feststeht.

---

## Entschieden: die Grau-Rampe ist ein benanntes Primitiv

**Umgesetzt.** `$qb-neutral-50 … -900` plus vier Aliase, Werte 1:1 aus
`$rz-base-*`, ausgegeben als `--qb-neutral-*`. §4 beider Paletten liest die
Rampe, die Farb-Map überbrückt `--rz-base-*` darauf.

Der Weg dorthin ist der Grund, warum das regelkonform ist und nicht bloß
pragmatisch: Kapitel 16 der Grundlage nennt eine **nummerierte Farbskala**
(`--qb-navy-700`) ausdrücklich als Beispiel für ein Primitiv, und die
zugehörige Regel „nur die semantische Ebene liest sie" ist erfüllt —
einziger Leser ist die Farb-Map. Der Name kommt aus dem QB-Designsystem
(`neutral`), nicht von Radzen (`base`).

**Was die Messung dabei widerlegt hat.** Ursprünglich war der Plan, die
Rampe in bestehende semantische Rollen aufzulösen. Das geht nicht: es gibt
keine Lücke, sondern **zwei parallele Systeme in Betrieb**. Die
§2-Semantik (`$stroke-weak`, `$stroke-strong`, `$fill-hover`) speist rund
50 Komponenten-Tokens in `qb/tokens/`; die Rampe speist `--rz-base-*` und
die daraus erzeugten Utility-Familien. Zusammenführen heißt, pro Rolle
einen der beiden Werte aufzugeben — und die Werte liegen weit auseinander:

| Rolle | Grundlage Kap. 6 | Rampe | Abw. | §2-Semantik | Abw. |
|---|---|---|---|---|---|
| Fläche gehoben | `#f6f8fa` | `#F7F9F9` | 1 | `#F5F6FA` | 2 |
| Hover-Fläche | `#eef3f5` | `#EBF0F0` | 5 | `#F6F7F7` | 8 |
| Trennlinie | `#d9e0e6` | `#D7E2E2` | **4** | `#EDEFEF` | **20** |
| Feldrahmen | `#bcc7d0` | `#C4D4D4` | **13** | `#7E8585` | **75** |

Die Werte der Grundlage liegen also bei der **Rampe**, nicht bei der
§2-Semantik. Beim Feldrahmen ist der Unterschied dramatisch: 13 gegen 75.
Das heißt umgekehrt, dass die §2-Rollen `$stroke-weak`/`$stroke-strong`
für „Trennlinie" und „Feldrahmen" die *falschen* Werte tragen — ein
Befund für Phase 3, kein Token-Problem.

Bis dahin steht der Konflikt dokumentiert im Kopf von
`palettes/_qb.scss`, und beide Systeme bleiben unverändert. Der Abschnitt
darunter hält die verworfenen Varianten fest, weil die Messung dazu weiter
gilt.

---

## Verworfen: die zwei Varianten zur Grau-Rampe

Der letzte blockierende Punkt vor „Dark als Modus, eine Datei". Radzens
`--rz-base-50 … 900` ist die am stärksten genutzte Farbfamilie des Themes
und hat im QB-Vokabular **kein Gegenstück**: das QB-Designsystem kennt nur
`--qb-neutral-*` (vier Rollen) und die Flächen, die Grundlage nennt keine
Rampe.

**Reichweite:** 81 `--rz-*`-Token zeigen auf die Rampe, 260 CSS-Regeln
lesen `var(--rz-base-*)` direkt.

### Was die Rampe tatsächlich bedeutet

Nicht „hell nach dunkel", sondern **Abstand von der Fläche zum
Vordergrund**. Der Index läuft in beiden Modi in dieselbe Richtung, die
Farben laufen gegenläufig:

| | 50 | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 |
|---|---|---|---|---|---|---|---|---|---|---|
| **Light** | `#FFFFFF` | `#F7F9F9` | `#EBF0F0` | `#D7E2E2` | `#C4D4D4` | `#A6BFBF` | `#88A9A9` | `#7EA2A2` | `#618D8D` | `#4C7E7E` |
| **Dark** | `#12171A` | `#232A2D` | `#293133` | `#3A474D` | `#545E61` | `#5E696E` | `#88A9A9` | `#A6BFBF` | `#C4D4D4` | `#EBF0F0` |

Zwei Eigenheiten, die jede Variante berücksichtigen muss:

- **`base-600` ist in beiden Modi `#88A9A9`** — der einzige Schritt ohne
  eigenen Dark-Wert. Er ist in `_qb-dark.scss` ausdrücklich so gesetzt,
  steht aber zwischen `#5E696E` (blaugrau) und `#A6BFBF` (teal) und bricht
  dort den Farbton. Ob das Absicht ist, ist zu klären.
- **Die Light-Rampe ist teal-gesättigt** (Hue 180), nicht neutralgrau.

### Variante A — `--qb-base-*` explizit anlegen

20 Token je Modus (11 Stufen, 4 Aliase `light`/`lighter`/`dark`/`darker`,
5 `on-base-*`), Werte 1:1 aus der heutigen Palette. `qb/_colors-map.scss`
bekommt `"base-N": var(--qb-base-N)`.

| | |
|---|---|
| **+** | Ergebnis ist **byte-identisch** zu heute. Kein visuelles Risiko auf 260 Regeln. |
| **+** | Die 18 modusabhängigen Rampen-Variablen und die 81 abgeleiteten folgen sofort `data-theme`. Damit ist die Voraussetzung für die eine Datei erfüllt. |
| **+** | Der Bruch bei `base-600` wird beim Übertragen sichtbar und lässt sich bewusst entscheiden. |
| **−** | Die QB-Ebene bekommt 20 Token, die aus **Radzens** Vokabular stammen, nicht aus einer Rolle. Genau das, was `--qb-*` vermeiden soll. |
| **−** | **Zwei Wahrheiten für Flächen, die nicht übereinstimmen.** `--qb-background` ist `#F5F6FA`, `--qb-base-100` wäre `#F7F9F9`; `--qb-surface-raised` ist `#F5F6FA`, `--qb-base-200` wäre `#EBF0F0`. Wer künftig eine Fläche stylt, hat zwei plausible Token mit verschiedenen Werten. |
| **−** | Beim Herausheben in die QB-UI-Bibliothek muss die Rampe erneut verhandelt werden — eine Bibliothek ohne Radzen braucht keine elf Graustufen. |

### Variante B — die Rampe aus den Flächen ableiten

Kein neues Token. `qb/_colors-map.scss` berechnet jede Stufe:

```scss
"base-300": color-mix(in srgb, var(--qb-text-opaque) 20%, var(--qb-surface)),
```

| | |
|---|---|
| **+** | Die QB-Ebene bleibt rollenbasiert und unverändert heraushebbar. Eine Wahrheit für Flächen. |
| **+** | Modusumschaltung fällt ab: `--qb-surface` und `--qb-text` sind schon modusabhängig. |
| **+** | Der Bruch bei `base-600` verschwindet strukturell — eine Interpolation kann ihn nicht haben. |
| **−** | **Das Aussehen ändert sich**, und zwar ungleichmäßig. Siehe die Messung unten. |
| **−** | Braucht einen **opaken** Ankerton. `--qb-text` ist im Light `rgba(57,84,84,.90)`; `color-mix()` mit einer transparenten Farbe liefert transparente Flächen — für `--rz-base-50` als Kartenfläche fatal. Also zusätzlich `--qb-text-opaque`. |
| **−** | Der Farbtonwechsel der Dark-Rampe (blaugrau unten, teal oben) ist nicht abbildbar. |

### Die Messung: wie gut trifft Variante B?

Bester Mischanteil je Stufe, kleinste Quadratabweichung, Anker ist der
opak auf die Fläche gelegte Textton (`#4C6565` light, `#FFFFFF` dark).
Angegeben ist die größte Kanalabweichung von 255.

| Stufe | Anteil | Abw. Light | Abw. Dark | genutzt für |
|---|---|---|---|---|
| 50 | 0 % | 0 | 0 | Fläche |
| 100 | 4 / 8 % | 1 | 2 | Fläche |
| 200 | 10 / 11 % | 2 | 2 | Fläche, Hover |
| 300 | 20 % | 4 | 7 | Trennlinie |
| 400 | 30 % | 5 | 5 | Feldrahmen |
| 500 | 45 / 35 % | 9 | 6 | |
| 600 | 60 / 58 % | 11 | **20** | |
| 700 | 65 / 69 % | 12 | 15 | |
| 800 | 80 / 79 % | 15 | 10 | |
| 900 | 90 / 93 % | **17** | 3 | `on-base`, Text |

Zwei Dinge fallen auf:

1. **Die Anteile sind fast eine saubere Skala** (0, 4, 10, 20, 30, 45, 60,
   65, 80, 90). Die Rampe wurde offenbar so entworfen — der Gedanke
   „Abstand von der Fläche" steckt schon drin.
2. **Der Fehler wächst mit dem Index.** Bis `base-400` liegt er bei ≤ 7 und
   ist unsichtbar. Ab `base-600` liegt er bei 11–20, und dort sitzen Text-
   und Rahmenfarben — `base-900` ist `--rz-on-base`. Die Abweichung ist
   systematisch: die echte Rampe ist teal-gesättigt, die Interpolation
   entsättigt.

### Was die Messung nahelegt

Die Zahlen trennen die Rampe selbst in zwei Hälften: die Flächenstufen
(50–400) lassen sich verlustfrei ableiten, die Vordergrundstufen (500–900)
nicht. Ein Zwitter wäre also vertretbar — Flächen aus `--qb-surface`
abgeleitet, `base-500` bis `900` als fünf explizite Rollen. Das hält die
QB-Ebene klein *und* das Aussehen stabil, kostet aber die klare Regel
„entweder abgeleitet oder benannt".

---

## Die Folge für das SCSS

`qb/_constants.scss` berechnet Schattierungen zur Compile-Zeit:

```scss
$rz-primary-light:   mix($rz-white, $rz-primary, 12%);
$rz-primary-lighter: rgba($rz-primary, .16);
```

Sobald `$rz-primary` auf `var(--qb-primary)` zeigt, **schlägt das fehl** —
SCSS kann mit CSS-Variablen nicht rechnen. Betroffen sind die 24
Schattierungen der sechs Familien.

Ersatz ist CSS-seitig und steht im DocumentServer schon so im Einsatz:

```scss
--rz-primary-light:   color-mix(in srgb, var(--qb-white) 12%, var(--qb-primary));
--rz-primary-lighter: color-mix(in srgb, var(--qb-primary) 16%, transparent);
```

Umgestellt werden muss nur, was **modusabhängig** ist — also alles, was von
einer Marken- oder Severity-Farbe abhängt. Rein strukturelle Berechnungen
bleiben zur Compile-Zeit.

`color-mix()` ist ab Chrome 111 / Safari 16.2 / Firefox 113 verfügbar. Der
DocumentServer nutzt daneben `oklch(from … l c h / 5%)`, das deutlich neuer
ist — wo `color-mix()` genügt, ist es die sicherere Wahl.

---

## Stand der Umsetzung

### Phase 1 ✅ — die Ebene existiert

| Datei | Rolle |
|---|---|
| `qb/_scales.scss` | neu. Abstände, Radien, Ebenen, Bewegung, Schrift, Dichte. Präfix `$qb-`, kennt Radzen nicht. |
| `qb/_qb-vars.scss` | neu. Schreibt `:root { --qb-* }` plus die zwei Dichte-Blöcke. |
| `palettes/_qb.scss`, `_qb-dark.scss` | §2b ergänzt: `$qb-interactive*`, `$qb-signal*`. |
| `palettes/_odysys.scss`, `_odysys-dark.scss` | Signal-Delta: Odysys-Gelb statt QB-Orange. |
| `_qb-shared-tokens.scss` | zwei Imports, Reihenfolge dokumentiert. |

84 `--qb-*`-Deklarationen je QB-Theme. Die sechs Radzen-eigenen
Theme-Familien (`default`, `material`, `standard`, `humanistic`,
`software`, `dark`) bekommen keine — sie importieren
`_qb-shared-tokens.scss` nicht.

**Geprüft:** alle 34 Entry Points kompiliert und gegen die Baseline
verglichen. Die `--rz-*`-Ausgabe ist in **jeder** Datei unverändert; der
einzige Unterschied sind die neuen `--qb-*`-Deklarationen. Damit ist die
Bedingung „sichtbar ändert sich nichts" belegt, nicht behauptet.

Der Vergleich braucht einen Filter, der die `--qb-*`-Zeilen ausblendet —
das reine `cmp` aus [../README.md](../README.md) meldet sonst jede Datei
als abweichend. Nebenbefund: die BOM wandert im Kompilat an die neue erste
Regel, die Byte-Anzahl bleibt gleich.

### Bewusst noch nicht enthalten

| | Grund |
|---|---|
| `--qb-ampel-amber`, `-red` | Entschieden: kommen erst mit den Schwellen. `-green` wird angelegt, sobald ein Bauteil es liest. |
| `--qb-status-*` | Vier Phasenrollen sind entschieden, die Einsortierung der 13 Zustände ist ein Vorschlag. Werden angelegt, sobald ein Bauteil sie liest. Siehe oben. |
| `--qb-breakpoint-*` | Zwei unabhängige Rastersätze (600/960/1280/1600 gegen 1150/1100/760/480), noch nicht abgeglichen. |
| `--qb-radius-*` in Radzen | Die Token existieren, aber `$rz-border-radius` liest sie nicht. Das ist Phase 3. |

### Was als Nächstes kommt

**Phase 2** dreht die Richtung: `qb/_colors-map.scss` und
`_css-variables.scss` leiten `--rz-*` aus `--qb-*` ab, die `mix()`-Aufrufe
werden zu `color-mix()`. Damit wird Dark Mode zur zweiten Belegung
derselben Ebene: `odysys-dark-base.css` entfällt, `ThemeService` setzt
`data-theme` am Wurzelelement statt das Stylesheet zu tauschen.

**Phase 3** zieht die Signaturwerte an — Radien 3/2 px, flach, Dichte,
Fokusring. Erst hier ändert die App ihr Aussehen.

`components/blazor/` wird in keiner Phase angefasst. Das ist die Bedingung
dafür, dass Radzen-Updates weiter mergebar bleiben.

### Prüfung

Phase 1 muss ein byte-identisches Kompilat der `--rz-*`-Regeln liefern —
das Baseline-Verfahren aus [../README.md](../README.md) greift unverändert.
Ab Phase 2 ist der Diff absichtlich groß; dort tritt an seine Stelle ein
Vergleich Maske für Maske gegen den Prototyp, dazu die Kontrastwerte dieser
Datei in beiden Modi.
