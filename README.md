# HeritageAI

**Intelligenza artificiale multimodale centrata sull’uomo per la conservazione del patrimonio culturale costruito.**

HeritageAI è un progetto di ricerca e sviluppo promosso da **STAP** per collegare il rilievo 3D di un monumento, la conoscenza tecnica e storica e la documentazione degli interventi. L’obiettivo è costruire una memoria continua del bene e aiutare gli specialisti a interpretare le evidenze e preparare le relazioni, mantenendo la diagnosi, le decisioni e la validazione nelle mani del tecnico qualificato.

Questo repository raccoglie la presentazione del progetto e **14 video dimostrativi dell’HeritageAI Viewer**, il prototipo che costituisce la base di partenza della ricerca. Al momento non contiene il codice sorgente o un pacchetto di installazione del Viewer.

## Dal rilievo alla memoria del monumento

L’elemento comune è l’**Unità di Patrimonio**: una colonna, una volta, un retablo, una copertura o un altro elemento riconoscibile. Ogni unità ha un’identità e un dossier che collega geometria, immagini, materiali, anomalie, osservazioni, prove, documenti e interventi nel tempo.

Il progetto propone quattro componenti principali:

1. **Registro 3D integrato:** nuvola di punti laser per la geometria e 3D Gaussian Splatting per l’aspetto delle superfici, organizzati in unità e famiglie, con segmentazione assistita e revisione umana.
2. **Grafo della conoscenza:** collegamenti espliciti tra unità, evidenze, materiali, diagnosi, fonti storiche e interventi.
3. **Modello formale dei requisiti documentali:** regole verificabili dal computer per supportare la completezza e la coerenza delle relazioni nel quadro del Decreto-Lei portoghese n.º 140/2009, distinguendo i controlli documentali dal giudizio esperto.
4. **Agenti di IA multimodale:** assistenza all’ispezione, alla diagnosi, alla consultazione delle fonti, alla redazione e alla verifica, con origine delle affermazioni ricostruibile e validazione umana.

Il ciclo previsto è **evento → Relazione Preliminare → monitoraggio dell’intervento → Relazione Finale → aggiornamento dei dossier**. Le informazioni raccolte durante un intervento diventano la base di quello successivo.

## HeritageAI Viewer: il prototipo esistente

Il Viewer è stato sviluppato con risorse proprie di STAP ed è già applicato al rilievo della **Ermida de Nossa Senhora de Guadalupe**, a Vila do Bispo, in Algarve. L’allegato tecnico descrive un rilievo eseguito nel novembre 2026 con autorizzazione del Património Cultural, I.P., un modello Gaussian Splatting di circa tre milioni di primitive e un’organizzazione in 34 unità e 15 famiglie.

Il prototipo permette già di:

- navigare nel modello e consultare l’albero delle Unità di Patrimonio;
- aprire il dossier di un’unità e consultarne stato, anomalie, fotografie, documenti, storia e collegamenti HBIM e Getty AAT;
- applicare colorazioni per unità, famiglia, anomalia, età del dato o errore di ancoraggio;
- segmentare il modello con revisione umana registrata;
- esplorare il confronto tra campagne e registrare anomalie, prove e misure con l’incertezza associata.

**Le dimostrazioni illustrano un prototipo, non una piattaforma di ricerca già completata.** Nell’allegato, le prove e la seconda campagna dimostrativa sono simulate. La segmentazione automatica affidabile è ancora limitata soprattutto a pavimenti e pareti; le altre unità richiedono lavoro manuale. La diagnosi assistita produce bozze e non dispone ancora della tracciabilità verificata e della valutazione indipendente previste dal progetto. Il modello della legge, la verifica di conformità, la redazione delle relazioni legali, il monitoraggio del cantiere e la validazione metrica su campagne reali restano sviluppi da realizzare o validare.

## Video dimostrativi

I file originali sono raccolti nella cartella [`videos/`](videos/). Aprire un collegamento per visualizzare il video su GitHub, quando l’anteprima è disponibile, oppure scaricarlo.

### Funzioni del Viewer

| Video | Tema |
| --- | --- |
| [01 — Panoramica e navigazione](videos/01_panoramica_navegacao.mp4) | Esplorazione del modello e dell’interfaccia |
| [02 — Unità di Patrimonio](videos/02_unidades_patrimonio.mp4) | Organizzazione del monumento in unità e famiglie |
| [03 — Colorazioni e livelli](videos/03_coloracoes_camadas.mp4) | Lettura tematica del modello |
| [04 — Dossier](videos/04_dossier.mp4) | Informazioni associate alle unità |
| [05 — Segmentazione](videos/05_segmentar.mp4) | Suddivisione del modello e revisione |
| [06 — Campagne e confronto](videos/06_campanhas_comparacao.mp4) | Interfaccia per confrontare campagne |
| [07 — Diagnosi](videos/07_diagnostico.mp4) | Funzioni dimostrative di supporto alla diagnosi |
| [08 — Occorrenze HDL](videos/08_ocorrencias_hdl.mp4) | Gestione delle occorrenze nel Viewer |
| [09 — Documenti](videos/09_documentos.mp4) | Consultazione della documentazione |
| [10 — Intervento / obra](videos/10_obra.mp4) | Area dimostrativa dedicata all’intervento |
| [11 — Profili e provenienza](videos/11_perfis_proveniencia.mp4) | Profili e informazioni sulla provenienza |

### Percorsi completi

| Video | Percorso |
| --- | --- |
| [P1 — Da zero alla segmentazione](videos/P1_do_zero_segmentacao.mp4) | Introduzione e organizzazione del modello |
| [P2 — Dati e campagne](videos/P2_dados_campanhas.mp4) | Esplorazione dei dati e delle campagne |
| [P3 — Diagnosi, documenti e intervento](videos/P3_diagnostico_documentos_obra.mp4) | Percorso nelle relative aree del prototipo |

## Obiettivi della ricerca

L’allegato tecnico propone un programma di **24 mesi**, con periodo previsto **gennaio 2027 – dicembre 2028**, e il passaggio a un prototipo integrato dimostrato in ambiente reale (**TRL 6**). La validazione è prevista su due monumenti, a partire dalla Ermida de Guadalupe; il secondo caso è da confermare.

| Indicatore | Obiettivo da validare |
| --- | --- |
| Tempo di preparazione della Relazione Preliminare | Riduzione ≥ 30% rispetto al riferimento misurato |
| Requisiti documentali verificati automaticamente | ≥ 80% dei requisiti verificabili individuati |
| Affermazioni tecniche con origine verificabile | ≥ 95% |
| Tipi di dati associati al registro | ≥ 6 |
| Scostamento geometrico dal riferimento indipendente | ≤ 3 cm |
| Concordanza della diagnosi assistita con esperti indipendenti | κ di Cohen ≥ 0,65 |

Questi valori sono **traguardi del progetto**, non risultati già ottenuti dal Viewer. Le attività comprendono requisiti e casi d’uso, conoscenza tecnica, grafo e modello dei requisiti, rilievo e segmentazione, agenti e tracciabilità, integrazione e dimostratori. Una componente esplorativa studierà anche decisioni circoscritte del flusso di lavoro, valutate in modalità ombra nei dimostratori, senza effetti autonomi sul lavoro reale.

## Principi di sviluppo

- **Lo specialista decide:** il sistema propone; il tecnico verifica, corregge, approva e firma.
- **Conclusioni fondate sulle evidenze:** collegamento tra affermazione, unità, osservazione, fonte e metodo.
- **Risultati misurati:** confronto con processi di riferimento e valutazione indipendente.
- **Interoperabilità:** uso previsto di standard quali CIDOC CRM, Getty AAT e IFC e di formati aperti per i rilievi, tra cui PLY, LAS ed E57.
- **Continuità nel tempo:** identità delle unità e dossier aggiornati attraverso campagne e interventi successivi.

## Fonte e stato della presentazione

Presentazione ricavata dall’allegato tecnico **HeritageAI, versione 13, revisione italiana DC**, disponibile alla data del 2 dicembre 2026. Il documento descrive una proposta di ricerca e contiene elementi ancora da confermare: il calendario e gli obiettivi qui riportati sono quindi indicati come previsti. Questa pagina non attesta l’approvazione del finanziamento o la formalizzazione di partnership.
