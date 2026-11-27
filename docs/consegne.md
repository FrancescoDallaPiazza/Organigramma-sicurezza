# Consegne

## 27/11/2026 07:38 — OVERALL-PC07

**Fatto** (tutto pubblicato, nessun commit da mandare)
- Fascicolo del corso, ASR 17/04/2025 Parte I punto 7 (S-002): l'estratto aveva tre voci inventate
  e non aveva il progetto formativo. Ricopiato dal PDF in formazione-81-utils-src `afdd151` e qui
  `f0f9bb9` (`checkupformazione81/references/ASR_59_2025_punto6_ATTESTAZIONI.txt`).
- Entrata in vigore ASR 2025 al **19/05/2025** invece del 24/05; termini a 12 e 24 mesi al
  19/05/2026 e 19/05/2027. Skill checkupformazione81 `c19e4d2`; organigramma-app (`index.html`, documento di
  progetto, `data/ASR26-TabellaCorsi.xlsx`) `81b10c0`. Fonte: decisione del 06/09/2026 in
  `formazione-81-utils-src/reference/asr-2025-parte-vii.md`.
- L'app, aperta in locale senza catalogo salvato, mostra solo date al 19/05 (calcolo e pagina «Catalogo corsi & regole»).
- Le copie dei due estratti in `formazione-81-utils-src/reference/assorbite-organigramma/` portate al
  19/05 e il conflitto n. 2 del README segnato come corretto: `d1456b9`. La migrazione 0043 che cita è
  di AppFormazione ed esiste.

**A metà** — niente.

**Decisioni di Francesco** — «correggi anche quella in Organigramma-sicurezza», «correggi anche la
data al 19/05», «correggi anche l'app organigramma».

**Lasciato com'era, apposta**
- `organigramma-app/data/ASR26-TabellaCorsi-originale.xlsx`: è il file di partenza, ha ancora il 24/05.
- Chi ha già importato il catalogo nell'app lo tiene nel browser con le date del 24: le nuove compaiono
  dopo aver reimportato `ASR26-TabellaCorsi.xlsx`.

**Prossimo passo** — nessuno su questo tema: le date al 24/05 non restano in nessun file, tranne
quelle citate apposta nelle note e il file originale.

**Per riprendere**
```
cd C:/Users/Francesco/Documents/GitHub/Organigramma-sicurezza && git pull
cd C:/Users/Francesco/Documents/GitHub/formazione-81-utils-src && git pull
```
