# PERSONAL CHIEF OF STAFF AI

Un solo Chief of Staff, due aree operative distinte, una memoria organizzata.
Non un GPT che risponde alle domande: un sistema che conosce obiettivi e impegni,
segnala ciò che richiede attenzione, separa l'importante dall'urgente, prepara
decisioni e riunioni ed esegue attività operative **solo quando autorizzato**.

## Architettura — Hub & Spoke

```
                         YOU — PRINCIPAL
                 obiettivi · decisioni · approvazioni
                                │
                  ┌─────────────┴─────────────┐
                  │   00 · CHIEF OF STAFF HQ   │  context · prioritization ·
                  │       central agent        │  decision intelligence · coordination
                  └──────┬──────────────┬──────┘
          OFFICE BRIEF ▲ │ DIRECTIVE    │ DIRECTIVE ▲ OFFICE BRIEF (sanitizzato)
                  ┌──────┴─────┐  ┌─────┴────────┐
                  │ 01 · WORK  │  │ 02 · PERSONAL│
                  │   OFFICE   │  │    OFFICE    │
                  │ Strategy   │  │ Family       │
                  │ Smart Fact.│  │ Finance      │
                  │ OEX / CI   │  │ Home         │
                  │ Leadership │  │ Health & Fit.│
                  │ Business KPI│ │ Travel       │
                  └──────┬─────┘  └─────┬────────┘
     ┌───────────────────┴──────────────┴───────────────────┐
     │ SHARED KNOWLEDGE & EXECUTION LAYER                     │
     │ Memory · Knowledge Base · Calendar · Email ·           │
     │ Analytics · Automations                                │
     └────────────────────────────────────────────────────────┘
```

Le due aree condividono il coordinamento ma mantengono **dati e permessi separati**.
Il collegamento è esplicito: gli Office mandano a HQ un **OFFICE BRIEF** a formato fisso
(quello Personal è sanitizzato), HQ risponde con **DIRECTIVE**. L'**Action Register** in
HQ è l'unica lista di impegni.

## Contenuto

```
chief-of-staff/
├── SETUP.md                      ← parti da qui (ChatGPT Projects, 4 fasi)
├── projects/
│   ├── 00-HQ/INSTRUCTIONS.md             Master instructions
│   ├── 01-WORK-OFFICE/INSTRUCTIONS.md    Specialist instructions
│   └── 02-PERSONAL-OFFICE/INSTRUCTIONS.md
├── knowledge/                    ← la memoria strutturata (file da caricare)
│   ├── hq/       00_Profile · 01_Goals · 03_Decision_Log · 04_Action_Register.xlsx ·
│   │             05_Risks_Opportunities · 06_Routines · reviews/
│   ├── work/     02_Projects_Work · programs/ · KPI · people/ · meetings/ · Glossary
│   └── personal/ 02_Projects_Personal · Finance · Family_Home · Health_Travel
├── prompts/      00_initialize · 10 morning · 11 evening · 12 weekly · 13 monthly ·
│                 14 alert scan · 20 office sync
├── AUTOMATION.md                 livelli di autonomia, cadenze, matrice autorizzazioni
├── CLAUDE.md + .claude/          stessa architettura eseguibile in Claude Code
│                                 (subagent chief-of-staff / work-office / personal-office)
```

### 04_Action_Register.xlsx
- **Actions**: ID · Area · Sub-area · Action · Owner · Due date · Priority · Importance ·
  Urgency · Status · Origin · Linked decision · Created · Last update · Notes — menu a
  tendina, rosso = scaduta, giallo = entro 2 giorni, grigio = chiusa.
- **History**: ogni modifica (vecchio → nuovo valore), per conservare lo storico.
- **Matrix**: matrice importante/urgente calcolata, scadute, senza owner.
- **Guide**: regole d'uso.

## Operating cadence

| Ciclo | Quando | Prompt |
|-------|--------|--------|
| Daily Morning Briefing | 07:30 | `prompts/10_morning_briefing.md` |
| Daily Evening Review | 20:30 | `prompts/11_evening_review.md` |
| Weekly Executive Review | domenica 18:00 | `prompts/12_weekly_review.md` |
| Monthly Strategic Review | 1° del mese | `prompts/13_monthly_review.md` |
| Event-driven Alerts | all'evento | `prompts/14_alert_scan.md` |

## KPI di progetto (target, non prestazioni garantite)

| KPI | Target iniziale | Come si misura |
|-----|-----------------|----------------|
| Priorità critiche identificate | 100% | weekly review: priorità emerse "a sorpresa" = 0 |
| Impegni con owner e deadline | 100% | `Matrix` → "Senza owner" = 0 |
| Briefing giornalieri completati | ≥ 90% | file in `knowledge/hq/reviews/` o conteggio manuale |
| Decisioni documentate | ≥ 95% | decisioni citate nelle review presenti nel Decision Log |
| Scadenze mancate per mancato monitoraggio | 0 | righe Done dopo la Due date senza alert |
| Tempo risparmiato | ≥ 3 ore/settimana | stima tua nella monthly review |

## Regole non negoziabili
- Fatti, `[ipotesi]` e raccomandazioni sempre separati; nessun dato inventato.
- Nessun invio, acquisto, pagamento, condivisione o impegno di risorse senza autorizzazione esplicita.
- Le informazioni personali non compaiono mai in output professionali.
- Niente dati aziendali riservati, dati dei dipendenti o informazioni proprietarie senza
  autorizzazione IT / data protection.
