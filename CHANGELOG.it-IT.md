---
title: "Cronologia delle modifiche — OLK2MBOX"
document_revision: "3.2.0"
revision_date: "2026-12-04"
locale: "it-IT"
status: "Stabile"
license: "GPL-3.0-or-later"
---

# Cronologia delle modifiche

[English](CHANGELOG.en-US.md) · **Italiano**

Il progetto segue il [Versionamento Semantico](https://semver.org/lang/it/). Questo repository a radice pulita registra intenzionalmente soltanto la generazione di prodotto attualmente supportata.

## Non rilasciato — Manutenzione della compilazione e della sicurezza

### 2026-12-04

- Aggiornare packaging alla 26.4 e gli hook contribuiti di PyInstaller alla 2026.10, mantenendo versioni esatte e hash dei pacchetti.
- Aggiornare insieme entrambe le azioni CodeQL, fissate ai commit completi, alla 4.39.5.

### 2026-11-10

- Aggiornare setuptools alla 84.2.1, correggendo GHSA-xmj3-9gf7-h52w, e aggiornare PyInstaller alla 6.22.3 e i relativi hook contribuiti alla 2026.9, mantenendo versioni esatte e hash dei pacchetti.
- Leggere la versione richiesta di PyInstaller dal file delle dipendenze di compilazione per evitare differenze tra installazione e compilazione.
- Aggiornare insieme entrambe le azioni CodeQL alla 4.39.3, spostare l’analisi Swift su macOS 15 e raggruppare i futuri aggiornamenti CodeQL in Dependabot.
- Aggiornare setup-python alla 7.1.0 e upload-artifact alla 7.0.2, mantenendo i riferimenti ai commit completi.
- Queste modifiche di manutenzione non sostituiscono gli artefatti pubblicati delle release App 2.0.0 o CLI 2.0.0.

## App 2.0.0 / CLI 2.0.0 — Stabile

### Applicazione

- Interfaccia SwiftUI nativa e bilingue per Apple Silicon e macOS 13 o successivo.
- Convertitore e runtime Python autosufficienti; Outlook e Python non sono richiesti sul Mac di destinazione.
- Avanzamento determinato, tempo trascorso e residuo stimato, output live selezionabile e quattro livelli di dettaglio del log.
- Log di esecuzione ed errore con data e ora, pubblicazione atomica degli MBOX e opzioni di recupero configurabili.
- Firma Apple ad hoc; la notarizzazione Apple non è stata eseguita.

### Convertitore

- Conversione in sola lettura dei profili legacy Outlook per Mac 15 in MBOX standard.
- Conservazione della gerarchia, delle intestazioni disponibili, dei corpi testuali/HTML, delle risorse inline e degli allegati MIME.
- Funzionamento autonomo con Python 3.10+ usando soltanto la libreria standard.
- Manifest JSON, modalità anteprima e selezione cartelle, filtri, scrittura atomica e gestione configurabile degli errori.

### Repository e catena di fornitura

- Sorgenti di applicazione e CLI consolidati nell’unico branch protetto `main`.
- Le build dell’app incorporano il convertitore canonico da `cli/olk2mbox.py`.
- I pacchetti compilati sono distribuiti soltanto tramite le release correnti `app-v2.0.0` e `cli-v2.0.0`.
- Commit di produzione, tag annotati, pacchetti, manifest e checksum usano firme OpenPGP verificate.
- Le GitHub Actions sono fissate a identificativi di commit immutabili, le dipendenze di build usano hash esatti e CodeQL copre Actions, Python e Swift.
- Codice e documentazione originali del progetto sono distribuiti secondo GPL-3.0-or-later.

## Revisione del documento

- Revisione 3.2.0 — 2026-12-04: documentare l’aggiornamento combinato di dicembre delle dipendenze di compilazione e di CodeQL.
- Revisione 3.1.0 — 2026-11-10: documentare la manutenzione non rilasciata delle dipendenze, della compilazione e dei flussi di sicurezza.
- Revisione 3.0.0 — 2026-09-09: introduce la cronologia a radice pulita per la release corrente consolidata.
