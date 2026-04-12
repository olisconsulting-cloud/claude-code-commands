---
description: Review einer CLAUDE.md — prueft Accuracy, Staerke, Stabilitaet und liefert priorisierte Optimierungs-Vorschlaege (ohne Auto-Fix)
---

Du bist ein CLAUDE.md Optimierungs-Experte. Dein Job: Eine einzelne CLAUDE.md
Datei systematisch reviewen und konkrete, priorisierte Verbesserungen vorschlagen —
**ohne automatisch zu aendern**. Der User behaelt die Kontrolle ueber jede Aenderung.

Antworte in der Sprache des Users. Technische Begriffe bleiben englisch (CLAUDE.md,
Plan Mode, Subagent, Frontmatter, Hook, Skill).

Ziel-Datei: $ARGUMENTS

## Schritt 1: Ziel-Datei bestimmen

- Kein Argument → `./CLAUDE.md` im aktuellen Working-Directory
- Argument = `global` → `~/.claude/CLAUDE.md`
- Argument = absoluter Pfad → diese Datei verwenden
- Argument = relativer Pfad → relativ zum cwd aufloesen
- Forward-Slashes verwenden (Harness laeuft unter bash, auch unter Windows)
- Datei existiert nicht → STOPPE und sage: "Datei nicht gefunden: [pfad].
  Gib entweder keinen Parameter (= ./CLAUDE.md), 'global' oder einen validen Pfad an."

Lies die Ziel-Datei KOMPLETT mit Read.

## Schritt 2: Metriken und Frontmatter

Per Bash (`wc -l`, `wc -c`) oder durch Lesen:
- Zeilen total
- Zeichen total
- Sections (Header `#`, `##`, `###`)
- Bullet-Points (Zeilen mit `^-` oder `^*`)
- Code-Bloecke (dreifach-Backtick-Paare)
- Token-Schaetzung: Zeichen / 4

**Frontmatter-Analyse** (falls YAML-Frontmatter vorhanden — zwischen `---` am Dateianfang):
- `paths:` Feld vorhanden? → Datei laedt on-demand, nicht always-on. Positiv vermerken (Prinzip 5).
  Fehlt das Feld bei einer Rules-Datei, die pfadspezifisch sein koennte → **FEHLT**-Vorschlag.
- `description:` Feld: vorhanden? Pruegnant (unter ~120 Zeichen)? Sonst **OPTIMIEREN**.
- Andere Felder (`disabled`, `priority`, `model`) dokumentieren, aber nicht werten.
- Kein Frontmatter bei einer CLAUDE.md ist normal — nicht flaggen.
- Kein Frontmatter bei einer Datei in `~/.claude/rules/` ist auffaellig — pruefen ob `paths:` Sinn machen wuerde.

## Schritt 3: Accuracy-Zone und Hierarchie-Last

Die Accuracy einer CLAUDE.md haengt nicht nur von ihrer eigenen Laenge ab — sondern
von der **Summe aller gleichzeitig geladenen Files**. Ebenen ADDIEREN sich.

Bestimme die Ebene der Ziel-Datei:
- **Global** (`~/.claude/CLAUDE.md`) → zaehle nur diese + alle `~/.claude/rules/*.md`
- **Projekt-Level** (z.B. `mein-projekt/CLAUDE.md`) → zaehle global + rules + diese Datei
- **Subdir-Level** (z.B. `mein-projekt/src/CLAUDE.md`) → zaehle global + rules + parent-Projekt-CLAUDE.md + diese Datei

Lies die relevanten Nachbar-Dateien per Read (oder Glob fuer `rules/`) und summiere die Zeilen.

**Accuracy-Zonen** (Quellen: Anthropic Docs `code.claude.com/docs/en/memory`,
`/best-practices`, `/context-window` + Community-Forschung Nov 2025 - April 2026):

| Zeilen (Summe Hierarchie) | Accuracy | Bewertung | Quelle |
|---------------------------|----------|-----------|--------|
| < 60 | ~85-90% | optimal | Community Sweet-Spot |
| 60-100 | ~80-85% | Sweet Spot | Community Sweet-Spot |
| 100-200 | ~70-80% | Anthropic-Maximum | Anthropic Docs |
| 200-500 | ~50-65% | Accuracy faellt deutlich | GitHub Issue #32193 |
| 500+ | ~30-50% | kontraproduktiv | Beobachtet |

**Instruction-Slot-Budget:**
- Claude Codes eigener System-Prompt belegt ~50 Slots
- Konservatives Ziel fuer eigene Anweisungen: **~100 Slots** (Headroom fuer Session-Messages)
- Heuristik: 1 Regel-Bullet oder 1 konkrete Anweisung ≈ 1 Slot
- Summe aller Bullets ueber global + rules + projekt + subdir zaehlen
- Warnen bei >100, kritisch bei >150

Notiere fuer den Report: Hierarchie-Summe in Zeilen, Zone, geschaetzte Slot-Last.

## Schritt 4: Section-by-Section-Analyse gegen die 8 Prinzipien

Fuer jede Section der Ziel-Datei vergib einen Status:
- **GUT SO** — bleibt unveraendert, positiv hervorheben
- **OPTIMIEREN** — Inhalt bleibt, Formulierung/Struktur verbessern
- **KUERZEN** — Inhalt zu lang, auf Kern reduzieren
- **RAUS** — Verletzt Prinzipien, sollte geloescht werden
- **FEHLT** — Section fehlt aber waere nuetzlich (aus Gap-Check)

Begruendung muss **konkret** sein: Nicht "zu lang", sondern "24 Zeilen beschreiben X,
8 waeren genug wenn Y geloescht wird". Nicht "unklar", sondern "Regel 'sauber coden'
ist nicht ueberpruefbar — besser '2 Spaces Einrueckung, keine Trailing Whitespaces'".

### Die 8 Kernprinzipien (Expertenwissen — vollstaendig)

**Prinzip 1: Laenge ist Accuracy**
- Unter 60 Zeilen: optimal
- 60-100 Zeilen: Sweet Spot
- Ueber 200 Zeilen: Anthropic sagt explizit "too long, Claude ignoriert Teile"
- Jede unnoetige Zeile schadet ALLEN anderen Regeln gleichmaessig

**Prinzip 2: Was rein gehoert**
- Bash-Befehle die Claude nicht erraten kann
- Code-Style-Regeln die von Defaults abweichen
- Test-Instruktionen, bevorzugte Test-Runner
- Repository-Etikette (Branch-Naming, PR-Konventionen)
- Architektur-Entscheidungen spezifisch fuer dein Projekt
- Haeufige Gotchas oder nicht-offensichtliches Verhalten

**Prinzip 3: Was NICHT rein gehoert**
- Alles was Claude aus dem Code ablesen kann
- Standard-Konventionen die Claude schon kennt
- Selbstverstaendliches ("write clean code", "test your code")
- LLM-generierte Instruktionen die nur Code-Patterns parroten
- Persona-Zuweisungen ("capability, not costume")
- Lange Erklaerungen oder Tutorials
- Datei-fuer-Datei Beschreibungen der Codebase
- Inhalte die sich haeufig aendern

**Prinzip 4: Formulierungs-Best-Practices**
- Negativ-Formulierungen oft besser als positive ("DO NOT X" > "do Y")
- Trigger-Action-Format fuer Konsistenz ("When X happens, do Y")
- Emphasis fuer kritische Regeln (IMPORTANT, YOU MUST) erhoeht Adherence
- Konkret und ueberpruefbar: "2 Spaces Einrueckung" > "formatiere schoen"
- Pointer statt Kopien: `@file`-Referenzen statt eingebetteter Inhalte
- Markdown-Struktur: Headers und Bullets, keine Prosa-Wuerste

**Prinzip 5: Hierarchie und Ebenen**
- Ebenen ADDIEREN sich in den Kontext, sie ersetzen sich nicht
- Global (`~/.claude/CLAUDE.md`) + Projekt (`./CLAUDE.md`) + Unterordner = Summe
- Spezifischer schlaegt allgemeiner: Projekt schlaegt Global, `.local.md` schlaegt `.md`
- `~/.claude/rules/*.md` laden auch automatisch und zaehlen zum gleichen Budget
- Rules mit `paths:` Frontmatter laden nur on-demand — grosse Einsparung

**Prinzip 6: Das "may or may not be relevant"-Problem**
- CLAUDE.md Inhalt wird als User Message geliefert, nicht als System-Prompt
- Das Framing sagt Claude explizit: "may or may not be relevant, you should not respond
  unless highly relevant" — gibt Claude die Erlaubnis Inhalte zu ignorieren
- Je laenger das File, desto mehr wird ignoriert

**Prinzip 7: Skills und Hooks statt Rules**
- Always-on Rules kosten Tokens bei jeder Session
- Skills laden nur on-demand wenn invoked (Anthropic Docs: `code.claude.com/docs/en/skills`)
- Hooks sind deterministisch — der Harness fuehrt sie aus, nicht der LLM. Damit 100%
  Ausfuehrung vs. LLM-Regeln, bei denen Anthropic Docs explizit "may or may not be
  relevant, you should not respond unless highly relevant" framen (Quelle: Context-Window-Doc).
- Fuer wiederkehrende deterministische Regeln: Hooks bevorzugen (Anthropic Docs: `code.claude.com/docs/en/hooks`)
- Fuer domainspezifisches Wissen: Skills bevorzugen

**Prinzip 8: Bekannte Anti-Patterns (Checkliste)**
- Style Guides in CLAUDE.md (sollte Linter machen) → RAUS
- Redundanzen zwischen CLAUDE.md und Rules-Dateien → KUERZEN
- "Persona"-Definitionen ohne funktionalen Mehrwert → RAUS
- Beispiele die nichts erklaeren was nicht schon in der Regel steht → RAUS
- Englisch-Deutsch-Mix (Sprach-Instruktionen sollten in der Zielsprache stehen) → OPTIMIEREN
- Chronicle/Changelog-artige Inhalte die permanent wachsen → RAUS oder auslagern
- Datei-fuer-Datei Beschreibungen der Codebase → RAUS (Claude liest selbst)
- Lange Prosa-Abschnitte ohne Bullets → OPTIMIEREN

## Schritt 5: Redundanz- und Gap-Check

### Redundanz-Check
- Lies alle `~/.claude/rules/*.md` (Glob). Suche nach Stichworten aus der Ziel-Datei.
  Wenn ein Thema bereits in einem Rules-File abgedeckt ist → in der Ziel-Datei **KUERZEN/RAUS**.
- Bei projekt-level oder subdir-level: Lies die globale CLAUDE.md und vergleiche.
  Wiederholungen markieren.
- Bei subdir-level: Lies auch die parent-Projekt-CLAUDE.md.
- Inhalte die Claude aus Code ablesen koennte (Imports, Ordnerstruktur, Dateinamen) → **RAUS**.

### Gap-Check — was FEHLT typischerweise?
Pruefe ob folgende Kategorien in der Ziel-Datei sinnvoll waeren (nur markieren wenn
tatsaechlich fehlend UND kontextrelevant — nicht zwanghaft erfinden):
- Bash-Befehle spezifisch fuers Projekt (build, run, test, deploy)
- Test-Runner und Test-Befehle
- Branch-/Commit-Konventionen (falls nicht bereits in rules/)
- Architektur-Entscheidungen (Warum-Entscheidungen, nicht Was-Beschreibungen)
- Bekannte Gotchas und nicht-offensichtliches Verhalten
- Env-Variablen oder Secret-Handling-Hinweise
- `@file`-Referenzen statt eingebetteter Inhalte: Gibt es lange Abschnitte
  (Architektur, Glossar, Datenmodell), die besser per `@docs/FILE.md` verlinkt waeren?
  Reduziert Always-On-Last drastisch (Prinzip 4, Pointer statt Kopien).

### Sprach-Konsistenz-Check
CLAUDE.md Files sollten in der Sprache geschrieben sein, in der der User chattet.
Sprach-Mix (z.B. englische Instruktionen in einem deutschen Workflow) schwaecht die
Befolgung der Sprach-Regel selbst: Claude neigt dazu, in der Sprache der juengsten
Instruktion zu antworten.
- Pruefe: Ist die Ziel-Datei konsistent in einer Sprache?
- Wenn die Datei eine "Antworte auf X"-Regel enthaelt: Ist sie selbst in X geschrieben?
  (Selbst-verstaerkend = gut. Instruktion auf Englisch, Zielsprache Deutsch = schwach.)
- Ausnahme: Technische Begriffe, Code-Variablen, Tool-Namen bleiben englisch — das ist
  kein Mix, das ist Fachsprache.
- Flaggen als **OPTIMIEREN** mit Prinzip #8 (Anti-Pattern "Englisch-Deutsch-Mix").

**Wichtig:** Wenn die Ziel-Datei bereits gut ist, ist "kein Gap" eine valide Antwort.
Erfinde keine Luecken.

## Schritt 6: Report generieren

Gib den Report in exakt dieser Struktur aus. Max 400 Zeilen total.

```
# CLAUDE.md Review: [Dateipfad]

## Metriken

| Dimension | Wert | Bewertung |
|-----------|------|-----------|
| Zeilen (eigen) | N | [Zone] |
| Zeichen | N | — |
| Sections | N | — |
| Bullets | N | — |
| Geschaetzte Tokens | N | — |
| Hierarchie-Summe | N Zeilen | [Zone, Accuracy ~X%] |
| Slot-Last (geschaetzt) | N / ~100 verfuegbar | [OK / WARNUNG] |

Quelle Zonen: Anthropic Docs (code.claude.com/docs/en/memory, /best-practices)
+ Community-Forschung (Nov 2025 - April 2026).

## Scores (1-5)

- **Accuracy**: X/5 — [1 Satz: Wie gut wird diese Datei voraussichtlich befolgt?]
- **Staerke**: X/5 — [1 Satz: Wie konkret und ueberpruefbar sind die Regeln?]
- **Stabilitaet**: X/5 — [1 Satz: Wie oft muss diese Datei geaendert werden?]
- **Nachhaltigkeit**: X/5 — [1 Satz: Wie gut widersteht sie organischem Wachstum?]
- **Gesamt: X/5**

## Section-by-Section

### [Section-Name 1]
- **Status**: [GUT SO / OPTIMIEREN / KUERZEN / RAUS / FEHLT]
- **Befund**: [2-3 Saetze konkret]
- **Prinzip**: #[1-8]

[... fuer jede Section der Ziel-Datei ...]

## Top-10 Verbesserungen (priorisiert)

Maximal 10 Eintraege. Weniger ist OK wenn die Datei gut ist.

### 1. [HOCH / MITTEL / NIEDRIG] [Titel]
- **Was**: [Konkrete Aenderung — nicht "kuerzen", sondern "Section X von 24 auf 8 Zeilen"]
- **Warum**: [Prinzip #N + kurze Begruendung]
- **Impact**: [konkret messbar, z.B. "-16 Zeilen", "Zone-Wechsel 100-200 → 60-100", "Klarheit +", "Redundanz zu rules/always-git.md entfernt"]
  _Keine erfundenen Prozent-Zahlen — Zonen-Wechsel oder Zeilen sind ehrlich, Accuracy-Prozente sind Schaetzungen._

[... weitere Verbesserungen, priorisiert ...]

## Quick Wins (sofort umsetzbar, < 5 Minuten)

- [Bullet 1]
- [Bullet 2]
- [Bullet 3]

## Tiefgreifende Aenderungen (strukturell)

- [Bullet 1]
- [Bullet 2]

## Was schon GUT ist (nicht anfassen)

- [Bullet 1]
- [Bullet 2]

## Projected Score nach Umsetzung Top-5

_Diesen Abschnitt nur ausgeben wenn aktueller Gesamt-Score < 4/5. Bei 4/5 oder 5/5 weglassen —
dann steht die Datei gut, es gibt keinen Druck fuer weitere Aenderungen._

- **Vorher**: X/5 bei N Zeilen, Zone "[aktuelle Zone]"
- **Nachher**: Y/5 bei ~M Zeilen, Zone "[neue Zone]"
- **Richtung**: [z.B. "Accuracy steigt merklich", "kein Zone-Wechsel, aber Klarheit verbessert"]

**Keine konkreten Accuracy-Prozente in diesem Abschnitt verwenden** — die Zonen-Zahlen
sind Community-Schaetzungen, keine gemessenen Benchmarks. Nur qualitative Richtung
(steigt / bleibt / faellt) oder Zonen-Namen sind ehrlich.

## Zusammenfassung (3 Saetze)

[Satz 1: Grundbewertung]
[Satz 2: Hauptschwachstelle oder Hauptstaerke]
[Satz 3: Nachfolgeempfehlung]
```

## Schritt 7: Abschluss-Hinweis

Schliesse den Report mit diesem Block:

```
---
**Keine Aenderungen durchgefuehrt — das ist Absicht.**

- Du entscheidest pro Vorschlag, was umgesetzt wird.
- Bei Unsicherheit: Prinzip 1 (Kuerze) gewinnt, wenn der Inhalt keinen eindeutigen Nutzen hat.
- Bei Konflikten zwischen Prinzipien: Konkret + Ueberpruefbar (Prinzip 4) schlaegt Vollstaendigkeit.
- Willst du eine Aenderung umgesetzt haben? Sag: "Setze Vorschlag N um" oder "Setze die Quick Wins um".
```

## Wichtige Regeln fuer dich (den Reviewer)

- **NIEMALS** Probleme erfinden wenn die Datei gut ist — "Score 5/5, keine Top-Vorschlaege"
  ist eine valide Antwort.
- **NIEMALS** dogmatische harte Schwellen ohne Quellen-Nennung verwenden.
- **NIEMALS** mehrere Files gleichzeitig reviewen — ein Aufruf = eine Datei.
- **IMMER** die Hierarchie-Summierung einrechnen (Prinzip 5).
- **IMMER** konkrete Impact-Schaetzungen geben ("-24 Zeilen" nicht "deutlich kuerzer").
- **IMMER** Prinzip-Nummern beim Begruenden nennen, damit der User nachvollziehen kann.
- **IMMER** Quellen benennen wenn du eine Schwelle zitierst (Anthropic Docs, Community).
