# Setup su ChatGPT Projects — 45 minuti

> Funziona con un piano personale (Go): usa solo Projects, Memory e i connettori disponibili.
> Prima di iniziare verifica sul tuo account quali app/connettori e quali attività
> pianificate sono effettivamente attivi: cambiano per piano e per paese.

## Fase 1 — Foundation (settimana 1)

| # | Passo | File |
|---|-------|------|
| 1 | ChatGPT → **Projects** → nuovo Project **00 – CHIEF OF STAFF HQ** | |
| 2 | Project settings → **Instructions**: incolla il blocco nel code fence | `projects/00-HQ/INSTRUCTIONS.md` |
| 3 | Carica i file HQ | `knowledge/hq/00_Profile.md`, `01_Goals.md`, `03_Decision_Log.md`, `04_Action_Register.xlsx`, `05_Risks_Opportunities.md`, `06_Routines.md` |
| 4 | Crea **01 – WORK OFFICE**, incolla le istruzioni, carica i file work (verifica le policy IT prima) | `projects/01-WORK-OFFICE/INSTRUCTIONS.md`, `knowledge/work/*` |
| 5 | Crea **02 – PERSONAL OFFICE**, incolla le istruzioni, carica i file personal | `projects/02-PERSONAL-OFFICE/INSTRUCTIONS.md`, `knowledge/personal/*` |
| 6 | Se il Project lo consente, imposta la memoria del Project come **limitata al Project** (separazione dei dati) | |
| 7 | In HQ esegui il prompt di inizializzazione, poi quello degli Office | `prompts/00_initialize.md` |

Nel file `04_Action_Register.xlsx` le tre righe di esempio (A-001…A-003) vengono dal progetto:
verificale o eliminale.

## Fase 2 — Knowledge Integration (settimana 2)
- Collega **Gmail** e **Google Calendar** (Settings → Apps / Connectors) e autorizza l'accesso.
- Carica i documenti professionali **solo** se ammessi dalle policy aziendali: niente dati
  personali dei dipendenti, niente informazioni industriali proprietarie senza autorizzazione.
- Completa `00_Profile` e `01_Goals` con le domande dell'inizializzazione.

## Fase 3 — Proactive Operations (settimana 3)
- Usa i prompt di cadenza (`prompts/10…14`). Se il tuo account ha le attività pianificate,
  programma: morning 07:30, evening 20:30, weekly domenica 18:00, monthly giorno 1,
  alert scan 12:30 e 16:30. Altrimenti lanciali a mano (o vedi "Alternativa" sotto).
- Applica il protocollo di sincronizzazione `prompts/20_office_sync.md`.

## Fase 4 — Optimization (settimana 4)
- Misura i KPI di progetto (README) nella Monthly Review e rivedi le istruzioni.

## Il punto debole da gestire
I file caricati in un Project **non si aggiornano da soli**. Ogni risposta termina con un
blocco `MEMORY UPDATE`: applica le righe ai file (o chiedi all'agente di rigenerare il file
aggiornato) e ricaricalo nel Project dopo ogni weekly review. È il prezzo della soluzione
no-code: 10 minuti a settimana.

## Alternativa già pronta: Claude
La stessa architettura gira anche in Claude Code (cartella `chief-of-staff/`, `CLAUDE.md`):
legge e **scrive** direttamente i file della knowledge base, usa Gmail / Calendar / Drive
già collegati e può eseguire le cadenze come attività pianificate. Utile se il limite
"file statici" o le automazioni del piano Go diventano un collo di bottiglia.
