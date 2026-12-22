# Schreibregeln & Anti-AI-Slop

Zwei Skills für deutschsprachige Text-Agenten: allgemeine journalistische Schreibregeln
nach Wolf Schneider und Regeln gegen KI-typischen Ton („Anti-AI-Slop“).

## Struktur

```
├── schreibregeln/SKILL.md          # Satzbau, Wortwahl, Textaufbau, Grundhaltung, Zitier-Regeln
├── anti-ai-slop/SKILL.md           # 9 Anti-AI-Regeln (Struktur, Zeichensetzung, Intensivierer)
│   └── references/                 # Bannwortlisten Deutsch und Englisch
└── research/                       # Hintergrund: Schneider-Faustregeln, Social-Media-Skill-Landschaft
```

## Verwendung

- Beide Skills sind organisationsunabhängig und folgen dem `SKILL.md`-Format
  (Verzeichnis + YAML-Frontmatter mit `name` und `description`).
- `schreibregeln` ist die Basis für journalistische und redaktionelle Gebrauchstexte.
- `anti-ai-slop` wird zusätzlich angewendet: Die Regeln ergänzen die Schreibregeln und
  ersetzen sie nicht. Bei Konflikt zwischen journalistischer Qualität und
  Anti-AI-Authentizität gilt die Qualität.
- Referenzdateien unter `references/` werden nur bei Bedarf geladen.

## Research

- `research/wolf-schneider-faustregeln.md` — Zusammenfassung der Regeln und ihrer Quellen
  (eigene Worte; die fremden Original-PDFs sind nicht Teil des Repos).
- `research/social-media-skills-landscape.md` — Marktüberblick über Social-Media-Skills
  für AI-Agenten.

## Hinweis

Die Inhalte sind für den allgemeinen Einsatz gedacht. Organisationsspezifische Anpassungen
(Ton, Marke, Zielgruppe, Formate) gehören nicht in dieses Repo, sondern in ein eigenes
Skill-Repo.
