---
description: Registra in memoria una decisione, azione, rischio, KPI, nota persona o fatto personale
argument-hint: <decisione|azione|rischio|kpi|persona|personale> <testo libero>
---

Registra in memoria: **$ARGUMENTS**

1. Classifica l'elemento (se il tipo non è esplicito, deducilo e dichiaralo):
   - **decisione** → `knowledge/hq/03_Decision_Log.md` (nuovo ID `D-<YYYY>-<nnn>`)
   - **azione / impegno** → `knowledge/hq/04_Action_Register.xlsx` (nuovo ID `A-<nnn>`)
   - **rischio / opportunità** → `knowledge/hq/05_Risks_Opportunities.md` (nuovo ID `R-<nnn>`)
   - **kpi** → `knowledge/work/KPI.md` (aggiorna valore, data, fonte; mantieni lo storico)
   - **persona** → `knowledge/work/people/<nome-cognome>.md` (crea dalla `knowledge/work/people/_template.md`)
   - **programma** → `knowledge/work/programs/<programma>.md`
   - **personale** → `knowledge/personal/`
2. Compila tutti i campi della tabella. Campi mancanti indispensabili (owner, scadenza)
   → chiedili in una sola domanda; nel frattempo scrivi `[da definire]`.
3. Collega gli elementi tra loro (es. azione che nasce da decisione D-2026-004).
4. Conferma in una riga cosa hai scritto e dove. Data di oggi se non indicata.
