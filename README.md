# Lotus Ion — Claude Code Commands & Rules

Ein 6-Linsen-Analysesystem fuer Claude Code. Jedes Problem wird aus mehreren Perspektiven betrachtet:

| Linse | Was sie tut | Command |
|-------|-------------|---------|
| Vision | Unsichtbare Muster finden, Annahmen hinterfragen | `/vision` |
| Strategie | Hebel finden, Skalierbarkeit pruefen, Flywheels denken | `/strategie` |
| System | Abhaengigkeiten pruefen, Interfaces checken, bewaherte Patterns | `/system` |
| Mensch | Empfaenger identifizieren, Transformation fokussieren | `/mensch` |
| Execution | "Done" definieren, naechster konkreter Schritt, verifizieren | (in Rules) |
| Ethik | Langzeit-Konsequenzen, irreversible Entscheidungen flaggen | `/ethik` |

**`/council`** aktiviert alle 6 Linsen gleichzeitig.

## Installation

### Commands (Slash-Commands fuer Claude Code)

```bash
# Alle Commands kopieren
cp commands/*.md ~/.claude/commands/
```

### Rules (automatisch bei jeder Antwort aktiv)

```bash
# Alle Rules kopieren
cp rules/*.md ~/.claude/rules/
```

Claude Code neu starten — fertig.

## Highlight: `/prepare-session`

Generiert einen kopierfertigen Session-Prompt fuer eine neue Claude Code Session.

**Problem:** Wenn du eine neue Session startest, ist der Kontext weg.
`/prepare-session` analysiert dein Projekt und baut einen Prompt der die neue Session
sofort arbeitsfaehig macht — mit Dateipfaden, Luecken-Analyse und Guard-Rails.

```
/prepare-session Datenbank-Migration implementieren
/prepare-session Bug in Auth-Middleware fixen
/prepare-session Report-System auswerten
```

**Output:** Eine Markdown-Datei mit:
- Was existiert (Dateien, Funktionen, Status)
- Was fehlt (2-5 Luecken mit Code-Einstiegspunkten)
- Constraints und Workflow
- Verifikations-Befehle

Siehe `examples/` fuer ein reales Beispiel.

## Struktur

```
commands/           Slash-Commands (/command-name)
  prepare-session.md   Context-Engineer fuer Session-Prompts
  council.md           Alle 6 Linsen gleichzeitig
  ethik.md             Ethics & Stability Lens
  mensch.md            People & Communication Lens
  strategie.md         Strategy & Empire Lens
  system.md            Systems Architecture Lens
  vision.md            Vision & Consciousness Lens
  review-phi.md        Pre-Flight-Check (Beispiel fuer Projekt-spezifische Commands)

rules/              Automatische Rules (immer aktiv)
  01-visionaer-bewusstsein.md
  02-execution.md
  03-ethik-stabilitaet.md
  04-system-architektur.md
  05-menschenversteher.md
  06-imperium-stratege.md
  always-git.md          Git-Workflow-Regeln
  always-security.md     Security & Data Privacy

examples/           Beispiel-Output von /prepare-session
```

## Anpassung

Die Commands und Rules sind auf Deutsch. Variablen und Code bleiben Englisch.
Du kannst jede Datei anpassen — es sind einfache Markdown-Dateien mit YAML-Frontmatter.

**Eigene Commands erstellen:**
```markdown
---
description: Kurzbeschreibung fuer die Command-Liste
---

Dein Prompt hier. $ARGUMENTS wird durch die Argumente ersetzt.
```

Speichern als `~/.claude/commands/dein-command.md` — sofort mit `/dein-command` aufrufbar.

## Lizenz

MIT
