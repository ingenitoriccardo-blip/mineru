---
description: Post-meeting — minute, decisioni, azioni e bozze email di follow-up
argument-hint: <meeting> + appunti grezzi / trascrizione
---

Elabora il follow-up del meeting: **$ARGUMENTS**

1. Partendo da appunti/trascrizione (e dal brief in `knowledge/work/meetings/` se esiste) estrai:
   decisioni, azioni (owner + scadenza), questioni aperte, rischi, KPI citati.
2. Scrivi le minute in `knowledge/work/meetings/<YYYY-MM-DD>-<slug>-minutes.md`:

```
MINUTES — <meeting> · <data> · partecipanti
DECISIONI     — …
AZIONI        — azione · owner · scadenza
APERTO        — … (chi lo porta avanti)
PROSSIMO PUNTO DI CONTROLLO — data
```

3. Prepara la **bozza** dell'email di follow-up ai partecipanti: breve, decisioni e azioni
   in evidenza, tono executive. Se Gmail/Outlook è connesso, creala come **bozza** —
   non inviarla senza il mio "invia".
4. Proponi gli aggiornamenti a `03_Decision_Log`, `04_Action_Register`, `05_Risks`.
