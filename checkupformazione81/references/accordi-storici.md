# Accordi storici — indice di stratificazione normativa

Da consultare **per prima cosa** quando si analizza un attestato: serve a capire quale norma
si applicava alla data di emissione e quale si applica oggi.

## Quale norma si applica a un attestato emesso in data X

| Periodo di emissione | Norma applicabile (formazione) | File di riferimento |
|---|---|---|
| fino al 18/05/2025 | Accordi 2011/2012/2016 (lavoratori, DL-RSPP, attrezzature, RSPP/ASPP) | `accordi/ASR_221_2011_lavoratori_RAW.txt`, `accordi/ASR_223_2011_DL_RSPP_RAW.txt`, `accordi/ASR_53_2012_attrezzature_RAW.txt`, `accordi/ASR_128_2016_RSPP_ASPP_RAW.pdf` |
| periodo transitorio 19/05/2025 – 19/05/2026 | corsi avviati sia nel vecchio formato sia nel nuovo ASR | entrambi |
| dal 19/05/2025 (a regime) | **ASR 17/04/2025** (Rep. Atti 59/CSR) | `accordi/ASR_59_2025_nuovo_accordo_RAW.txt` |

## Norme per materia

- **Lavoratori (vecchio regime)** → `accordi/ASR_221_2011_lavoratori_RAW.txt`
- **Datore di lavoro-RSPP (vecchio regime, 16/32/48h)** → `accordi/ASR_223_2011_DL_RSPP_RAW.txt`
- **Attrezzature art. 73 c. 5 (vecchio regime)** → `accordi/ASR_53_2012_attrezzature_RAW.txt`
- **Linee applicative 2012** → `accordi/ASR_153_2012_linee_applicative_RAW.pdf` (scansione)
- **RSPP/ASPP (vecchio regime, confermato dal 2025)** → `accordi/ASR_128_2016_RSPP_ASPP_RAW.pdf` (scansione)
- **Nuovo accordo unico 2025** → `accordi/ASR_59_2025_nuovo_accordo_RAW.txt`
- **Antincendio vigente** → `DM_02_09_2021_ANTINCENDIO.txt` (abrogato il DM 10/03/1998 → `DM_10_03_1998_ANTINCENDIO_ABROGATO.txt`)
- **Primo soccorso** → `DM_388_2003_PRIMO_SOCCORSO.txt`
- **Requisiti formatori** → `DI_06_03_2013_REQUISITI_FORMATORI.txt`
- **HACCP/alimentaristi** → `REG_CE_852_2004_HACCP.txt` + normativa regionale

## Date chiave ASR 17/04/2025
Entrata in vigore al 19/05/2025, pubblicazione sul sito del Ministero (art. 32 L. 69/2009,
FAQ interregionali 27/03/2026 n. 11), e non al 24/05/2025 della G.U. n. 119: si usa la data
anteriore (decisione del 06/09/2026, `formazione-81-utils-src/reference/asr-2025-parte-vii.md`).
- **19/05/2025**: entrata in vigore.
- **19/05/2026**: fine periodo transitorio (corsi in vecchio formato avviati entro questa data).
- **19/05/2027**: termine per la prima formazione obbligatoria dei datori di lavoro già in carica.

## Elementi minimi dell'attestato
- Attestati fino al regime precedente → `ASR_221_2011_punto7_ATTESTATI.txt`
- Attestati dal 19/05/2025 → `ASR_59_2025_punto6_ATTESTAZIONI.txt`
