# Regeln für dieses Repo

Slidev-Präsentation (`slides/`) und Demo-App (`demo/`) für den JavaLand-2027-Vortrag
„Datenwissenschaft und KI für JVM-Entwickler“ (40 Minuten, Falk Sippach und Michal Harakal).

## Folien

- **Kein Überlaufen:** Inhalt darf nie unter den Footer (`global-bottom.vue`, 2,2 rem) oder über den Folienrand ragen.
  Lieber weniger Text, kleinere Tabellen oder eine zweite Folie als kleine Schrift unter 0,8 em.
- **Jede Folie prüfen:** Nach Änderungen alle Folien rendern (`cd slides && npm run dev`) und kontrollieren,
  dass nichts überläuft. Mehrere Folien auf Überlauf prüfen, nicht nur die geänderte.
- Pro Folie eine Aussage; maximal ca. 6 Zeilen Fließtext oder eine kleine Tabelle (höchstens 6 Zeilen).
- Folien als einzelne Dateien in `slides/pages/` (Nummern in 10er-Schritten), eingebunden per `src:` in `slides.md`.
- Layout der Kapitelfolien: `two-cols-header`, links die Leiter (`<AiLadder :level="n" :active="[...]" />`), rechts der Inhalt.
- Sprache: Deutsch, Fachbegriffe englisch (Embeddings, Scoreboard usw.).

## Inhalt

- Roter Faden ist die KI-Leiter: 1 Java-Code, 2 Regeln, 3 Embeddings, 4 Klassisches ML, 5 Kleines Modell, 6 LLM, 7 Agent.
  Wir steigen nur so weit, wie die Messung es verlangt.
- Kriterien: Qualität, Latenz, Determinismus, Aufwand (Kosten nur, wo relevant).
- Zeitrahmen **40 Minuten**: 5 Kapitel (Java-Code, Embeddings, Klassifikation, LLM, Agent → Workflow).
- Beispiel-App ist Daily-StandAPP; jeder Stand der App ist ein Git-Branch oder -Tag (`step-01-regex` usw.).
- Quelle der Planung: `../Talk-Planung/` (außerhalb des Repos, nicht veröffentlichen).

## Technik

- Slidev ^53, Vue 3. Slidev-Komponenten liegen in `slides/components/`.
- Nicht committen: `node_modules`, `dist`, `.slidev`, PDFs (siehe `.gitignore`).
- Commit-Messages mit dem Trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`.
