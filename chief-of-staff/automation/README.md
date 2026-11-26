# Automazione — da Proactive a Autonomous (con autorizzazioni)

L'agente diventa "continuativo" quando i rituali partono da soli. Tre livelli, da attivare in ordine.

## Livello A — Subito (Claude, nessun codice)

| Rituale | Orario | Come |
|---------|--------|------|
| Daily briefing | lun–ven 07:45 | Scheduled task Claude Code → `/daily-briefing`, notifica push |
| Evening wrap | lun–ven 17:50 | Scheduled task → `/evening-wrap` |
| Weekly review | ven 15:00 | Scheduled task → `/weekly-review` |
| Meeting prep | 30' prima dei meeting chiave | On demand `/meeting-prep` (o scheduled il giorno prima) |

Connettori già disponibili nell'account: **Gmail, Google Calendar, Google Drive/Docs/Sheets**.
Permessi: lettura libera; scrittura solo come **bozza** (email) o **proposta** (calendario).

## Livello B — Microsoft 365 (ecosistema operativo aziendale)

| Bisogno | Componente M365 | Flusso |
|---------|-----------------|--------|
| Memoria condivisa | SharePoint list: Decisions, Actions, Risks, KPI | L'agente legge/scrive righe; il team vede lo stesso tracker |
| Briefing mattutino | Power Automate (Recurrence 07:45) → Outlook calendar + liste SharePoint → agente → mail/Teams a me | Solo verso di me |
| Follow-up | Power Automate su "azione scaduta" → bozza di sollecito in Outlook | Invio solo dopo approvazione (Approvals) |
| KPI | Power BI dataset → export schedulato / query DAX → `kpi.md` o lista KPI | Fonte e data obbligatorie |
| Minute meeting | Teams transcript → agente `/follow-up` → minute in SharePoint | |

Interfaccia: Copilot Studio agent con `prompts/system-prompt.md`, oppure Custom GPT con
le liste SharePoint esposte via connettore/Action.

## Livello C — Enterprise / multi-agent

- Orchestratore "Chief of Staff" + agenti specialisti (Program, KPI, People, Comms)
  sulla stessa memoria strutturata (database invece di file markdown).
- Integrazione sistemi industriali (MES, SAP/ERP, piattaforma OEE) via API in sola lettura.
- **Autonomous** solo su un elenco chiuso di azioni pre-autorizzate (es. inviare a me il
  briefing, creare bozze, aggiornare il tracker), con audit log di ogni azione.

## Matrice di autorizzazione

| Azione | Reactive | Proactive (attuale) | Autonomous |
|--------|:--------:|:-------------------:|:----------:|
| Leggere memoria, calendario, email, documenti | ✅ | ✅ | ✅ |
| Analizzare, segnalare, raccomandare | su richiesta | ✅ | ✅ |
| Aggiornare la memoria | su richiesta | proposta → ok | ✅ con log |
| Creare bozze email / inviti | su richiesta | ✅ | ✅ |
| Inviare email / accettare inviti | ❌ | ❌ (solo con "invia") | whitelist |
| Impegnare risorse, budget, persone | ❌ | ❌ | ❌ |
