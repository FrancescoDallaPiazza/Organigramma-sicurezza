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

**A metà** — niente.

**Decisioni di Francesco** — «correggi anche quella in Organigramma-sicurezza», «correggi anche la
data al 19/05», «correggi anche l'app organigramma».

**Lasciato com'era, apposta**
- `organigramma-app/data/ASR26-TabellaCorsi-originale.xlsx`: è il file di partenza, ha ancora il 24/05.
- Chi ha già importato il catalogo nell'app lo tiene nel browser con le date del 24: le nuove compaiono
  dopo aver reimportato `ASR26-TabellaCorsi.xlsx`.

**Prossimo passo** — in `formazione-81-utils-src/reference/assorbite-organigramma/README.md`, il
conflitto n. 2 dice ancora che `accordi-storici.md` e `percorsi-formativi.md` datano al 24/05: ora sono
corretti (`c19e4d2`), va scritto lì come per il conflitto n. 1. Il file `ASR_221_2011_punto7_ATTESTATI.txt`
che lo stesso conflitto cita è corretto qui; la sua copia in formazione-81-utils-src va controllata.

**Per riprendere**
```
cd C:/Users/Francesco/Documents/GitHub/Organigramma-sicurezza && git pull
cd C:/Users/Francesco/Documents/GitHub/formazione-81-utils-src && git pull && grep -n "24/05" reference/assorbite-organigramma/*.txt reference/assorbite-organigramma/README.md
```
