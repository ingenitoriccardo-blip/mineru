# CHIEF OF STAFF AI
**Your personal executive operating system** — Executive Chief of Staff Agent per lo Smart Factory Lead.

Non un chatbot a cui fare domande: un assistente che lavora in modo continuativo, con
memoria strutturata, rituali quotidiani e la regola di **anticipare i problemi**.

## Perimetro scelto

| Domanda | Scelta | Perché |
|---------|--------|--------|
| Ruolo | **Full Chief of Staff** | strategia + operations + people + personale, in un unico punto |
| Piattaforma | **Claude (subito) → Microsoft 365 (operativo)** | Claude con Gmail/Calendar/Drive già connessi; il prompt è portabile su ChatGPT/Copilot |
| Autonomia | **Proactive** | analizza, segnala, propone; esegue solo con autorizzazione esplicita |
| Priorità | **Work + Personal** | lavoro primario, personale in un'area separata e riservata |

## Architettura

```
                    ┌──────────────────────────────────────┐
                    │   CENTRAL INTELLIGENCE · CLAUDE.md    │
                    │  Priorità · Decisioni · Rischi · Opp. │
                    └──────────────────┬───────────────────┘
  ┌───────────┬───────────┬───────────┼───────────┬───────────┬───────────┐
  Executive   Strategy &   People &    Business    Communi-    Governance
  Assistant   Execution    Leadership  Intelligence cation     Action tracking
  /meeting-   /decision-   /one-on-one /weekly-     /follow-up /log
  prep        brief                    review (KPI)
                    ┌──────────────────┴───────────────────┐
                    │  MEMORIA STRUTTURATA · memory/        │
                    │  priorities · programs · decisions ·  │
                    │  actions · risks · kpi · people       │
                    └──────────────────┬───────────────────┘
                    ┌──────────────────┴───────────────────┐
                    │  FONTI: Calendar · Email · Drive/     │
                    │  SharePoint · Power BI (export)       │
                    └──────────────────────────────────────┘
       EXECUTIVE DASHBOARD: Daily Briefing · Evening Wrap · Weekly Review · Decision Log
```

## Struttura

```
chief-of-staff/
├── CLAUDE.md                  # istruzioni core (system prompt operativo)
├── .claude/
│   ├── agents/chief-of-staff.md
│   └── commands/              # i rituali: /daily-briefing /evening-wrap /weekly-review
│                              #   /meeting-prep /decision-brief /one-on-one /follow-up /log /ask-cos /onboarding
├── memory/                    # la memoria strutturata (source of truth)
│   ├── priorities.md  decisions.md  actions.md  risks.md  kpi.md  glossary.md  personal.md
│   ├── programs/              # Smart Factory, Digital Reboot, OEX/CI, Torino–Penang, LEAP
│   ├── people/                # team e stakeholder (una scheda per persona)
│   ├── meetings/              # brief e minute
│   └── reviews/               # archivio daily / evening / weekly
├── templates/person.md
├── prompts/system-prompt.md   # versione portabile per ChatGPT / Copilot / Claude Projects
└── automation/README.md       # scheduling, Power Automate, matrice di autorizzazione
```

## Come si usa

1. Apri Claude Code nella cartella `chief-of-staff/` (così carica `CLAUDE.md` e i comandi).
2. **Onboarding (30 minuti, una volta):** `/onboarding` — l'agente
   ti intervista e compila priorità, programmi, persone chiave, KPI e glossario.
   Finché la memoria è vuota, l'agente lo dice invece di inventare.
3. Giornata tipo:
   - **08:00** `/daily-briefing` — le tre priorità, attenzione richiesta, prep meeting, raccomandazione.
   - **prima di un meeting** `/meeting-prep Review Operations`
   - **dopo** `/follow-up Review Operations <appunti>` → minute, azioni, bozza email.
   - **in qualsiasi momento** `/log decisione …`, `/decision-brief …`, `/one-on-one …`
   - **18:00** `/evening-wrap` — decisioni prese, completato, aperto, domani.
   - **venerdì** `/weekly-review`.

## Regole non negoziabili

- Fatti, `[ipotesi]` e raccomandazioni sempre separati; nessun dato inventato.
- Nessuna email inviata, invito accettato o risorsa impegnata senza il tuo "invia"/"ok".
- Note sulle persone e area personale riservate.

## Roadmap

| Fase | Cosa | Risultato |
|------|------|-----------|
| 1 — Settimana 1 | Onboarding memoria + rituali manuali | briefing affidabili su dati reali |
| 2 — Settimana 2-3 | Scheduled tasks (07:45 / 17:50 / venerdì) | l'agente lavora senza essere chiamato |
| 3 — Mese 2 | Memoria su SharePoint lists + Power Automate | tracker condiviso col team |
| 4 — Trimestre | Power BI / MES in lettura, agenti specialisti | Chief of Staff che anticipa su dati industriali |

Dettagli in `automation/README.md`.
