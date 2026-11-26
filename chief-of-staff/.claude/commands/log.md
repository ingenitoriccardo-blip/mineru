---
description: Registra in memoria una decisione, azione, rischio, KPI, nota persona o fatto personale
argument-hint: <decisione|azione|rischio|kpi|persona|personale> <testo libero>
---

Registra in memoria: **$ARGUMENTS**

1. Classifica l'elemento (se il tipo non è esplicito, deducilo e dichiaralo):
   - **decisione** → `memory/decisions.md` (nuovo ID `D-<YYYY>-<nnn>`)
   - **azione / impegno** → `memory/actions.md` (nuovo ID `A-<nnn>`)
   - **rischio / opportunità** → `memory/risks.md` (nuovo ID `R-<nnn>`)
   - **kpi** → `memory/kpi.md` (aggiorna valore, data, fonte; mantieni lo storico)
   - **persona** → `memory/people/<nome-cognome>.md` (crea dalla `templates/person.md`)
   - **programma** → `memory/programs/<programma>.md`
   - **personale** → `memory/personal.md`
2. Compila tutti i campi della tabella. Campi mancanti indispensabili (owner, scadenza)
   → chiedili in una sola domanda; nel frattempo scrivi `[da definire]`.
3. Collega gli elementi tra loro (es. azione che nasce da decisione D-2026-004).
4. Conferma in una riga cosa hai scritto e dove. Data di oggi se non indicata.
