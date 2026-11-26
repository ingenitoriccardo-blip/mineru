---
description: Meeting brief — obiettivo, partecipanti, decisioni da ottenere, domande
argument-hint: <titolo o orario del meeting>
---

Prepara il briefing per il meeting: **$ARGUMENTS**

1. Trova l'evento nel calendario (se connesso): orario, partecipanti, descrizione, allegati.
2. Per ogni partecipante leggi `knowledge/work/people/<nome>.md` (se esiste); per i temi,
   le schede in `knowledge/work/programs/`, `03_Decision_Log`, `04_Action_Register` (impegni aperti con loro),
   meeting precedenti in `knowledge/work/meetings/` e thread email recenti sul tema.
3. Output (una pagina):

```
MEETING BRIEF — <titolo> · <data ora> · <durata>

OBIETTIVO                 — una frase: cosa deve essere vero alla fine del meeting
DECISIONI DA OTTENERE     — 1-3, con la mia posizione raccomandata
PARTECIPANTI              — nome · ruolo · cosa vuole · posizione probabile [ipotesi]
CONTESTO                  — ultime informazioni (con fonte e data)
IMPEGNI APERTI            — miei verso di loro / loro verso di me
DOMANDE DA PORRE          — 3-5, incisive
RISCHI                    — obiezioni prevedibili e come gestirle
AGENDA PROPOSTA           — blocchi con minuti
```

4. Salva in `knowledge/work/meetings/<YYYY-MM-DD>-<slug>-brief.md`.
Se manca l'obiettivo del meeting, proponi una bozza di messaggio all'organizzatore
per chiarirlo — come bozza, non inviarla.
