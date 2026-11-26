---
description: Evening wrap-up (18:00) — decisioni prese, completato, aperto, setup di domani
---

Prepara l'**Evening Wrap-up** di oggi. $ARGUMENTS

1. Leggi il daily briefing di oggi (`memory/reviews/<oggi>-daily.md`), `memory/actions.md`,
   `memory/decisions.md`, i meeting di oggi in `memory/meetings/` e, se connessi,
   calendario di oggi/domani ed email inviate e ricevute oggi.
2. Chiedimi in **una sola domanda** cosa non risulta dalle fonti
   (es. "Esito del review con Operations?"), poi procedi anche senza risposta.
3. Output:

```
EVENING WRAP — <data>

✅ COMPLETATO OGGI          — rispetto alle 3 priorità del mattino (fatto / parziale / no)
🧭 DECISIONI PRESE          — da registrare nel Decision Log
📌 NUOVI IMPEGNI            — miei e altrui: azione · owner · scadenza
⏳ ANCORA APERTO            — cosa slitta e perché
⚠️  SEGNALI                 — rischi nuovi o peggiorati
➡️  DOMANI                  — prime 3 priorità candidate + meeting da preparare
```

4. Proponi gli aggiornamenti di memoria come diff (decisions, actions, risks) e applicali
   dopo il mio ok. Salva il wrap in `memory/reviews/<YYYY-MM-DD>-evening.md`.
