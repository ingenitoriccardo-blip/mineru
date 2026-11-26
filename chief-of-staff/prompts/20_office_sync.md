# 20 · Office ↔ HQ sync protocol

I Projects non condividono le conversazioni. Il collegamento è **intenzionale e strutturato**:

| Flusso | Comando | Contenuto |
|--------|---------|-----------|
| Office → HQ | nell'Office: `brief per HQ` | OFFICE BRIEF (formato fisso, sanitizzato) |
| HQ → Office | in HQ compare `DIRECTIVE TO …` | cosa fare, entro quando, perché |
| Qualsiasi → file | blocco `MEMORY UPDATE` | righe pronte da incollare nei file |

Regole:
1. Il PERSONAL OFFICE invia a HQ solo vincoli e priorità in forma neutra.
2. Il 04_Action_Register in HQ è l'unica lista di impegni: le azioni degli Office
   arrivano lì tramite le righe del brief.
3. Dopo ogni weekly review, ricarica nel Project i file modificati (sostituendo la versione vecchia).
4. Un brief più vecchio di 7 giorni = HQ segnala "visibilità ridotta" su quell'area.
