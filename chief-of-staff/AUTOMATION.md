# Automazione — evoluzione dell'autonomia

## Livelli

| Livello | Nome | Cosa fa | Requisiti |
|---------|------|---------|-----------|
| 1 | Personal AI Assistant | risponde, organizza, analizza, ricorda | Projects + knowledge base |
| 2 | Proactive Chief of Staff | monitora, anticipa, segnala, prepara decisioni | + Gmail/Calendar + cadenze pianificate |
| 3 | AI Executive Operating Partner | coordina workflow e app, esegue attività autorizzate | + Power Automate / API + whitelist di azioni |

## Operating cadence → implementazione

| Ciclo | Orario | ChatGPT (Go) | Claude | Microsoft 365 (evolutivo) |
|-------|--------|--------------|--------|---------------------------|
| Morning briefing | 07:30 | attività pianificata, se disponibile; altrimenti manuale | scheduled task → `/daily-briefing` | Power Automate Recurrence → Teams/mail |
| Evening review | 20:30 | idem | scheduled task → `/evening-wrap` | idem |
| Weekly review | dom 18:00 | manuale (brief Office → HQ) | scheduled task → `/weekly-review` | idem |
| Monthly review | giorno 1 | manuale | scheduled task → `/monthly-review` | idem |
| Alert | evento | scansione 12:30 / 16:30 | scheduled task → `/alert-scan` | trigger su email/flag/scadenza |

## Matrice di autorizzazione

| Azione | L1 | L2 (attuale) | L3 |
|--------|:--:|:------------:|:--:|
| Leggere knowledge base, calendario, email | ✅ | ✅ | ✅ |
| Analizzare, segnalare, raccomandare | su richiesta | ✅ | ✅ |
| Aggiornare la knowledge base | proposta | proposta → ok | ✅ con History |
| Bozze di email / eventi | su richiesta | ✅ | ✅ |
| Inviare email, accettare inviti | ❌ | solo con "invia" | whitelist |
| Acquisti, pagamenti, transazioni | ❌ | ❌ | ❌ |
| Impegnare risorse o tempo di altri | ❌ | ❌ | solo con approvazione |

## Integrazioni per priorità

| Strumento | Funzione | Priorità |
|-----------|----------|----------|
| Gmail | email, decisioni, follow-up | Alta |
| Google Calendar | agenda, preparazione meeting | Alta |
| File / Drive | documentazione e knowledge base | Alta |
| Excel | budget, KPI, Action Register | Media |
| Power BI | business performance | Evolutiva |
| Power Automate | workflow aziendali | Evolutiva |
