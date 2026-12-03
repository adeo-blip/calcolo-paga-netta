# 🧮 Calcolo della Paga Netta e della Rata INAIL · 2026

**Versione 2.3.1 · parametri fiscali 2026 · file HTML unico · 8 lingue · creato da Adeo Patapo (AI powered by Z.ai GLM-5.4)**

Applicazione web che calcola la **paga mensile netta** di un lavoratore dipendente italiano,
l'**IRPEF netta** e le **detrazioni da lavoro dipendente**, mostrando **a ogni passaggio la formula
utilizzata e una breve spiegazione**. Tutto il calcolo avviene nel browser: **nessun dato lascia mai
il dispositivo**, nessuna chiamata di rete, nessuna dipendenza da installare.

> 🌐 **Uso online:** <https://adeo-blip.github.io/calcolo-paga-netta/> (dopo l'attivazione di GitHub
> Pages, vedi sotto) · 💻 **Uso offline:** scarica `index.html` e aprilo con un doppio clic.

---

## ✨ Funzionalità

- **Menu a tendina iniziale** — alla apertura l'app chiede «Che cosa vuoi calcolare?»:
  IRPEF netta · detrazioni da lavoro dipendente · paga netta · rata INAIL netta anticipata anno corrente
- **🆕 v2.3.1 — IRPEF lorda mensile e addizionali come nel file aggiornato**: la trattenuta lorda del mese è
  il **23% dell'imponibile fiscale del mese** (cella B40 del file «retribuzione netta»), mentre l'IRPEF annua
  per scaglioni resta per la proiezione annua; **addizionali regionale e comunale come importi fissi mensili
  in euro** (es. 14 € + 3 €, celle B53/B54); esempio predefinito aggiornato al file di maggio (7,50 €/h,
  «Tassa fisc percentuale» 5,84%, somma integrativa 4,8%) con coincidenza al centesimo (**1.322,34 €**)
- **v2.3.0 — modulo guidato con sei tipologie di lavoro**: l'inserimento segue l'ordine di lavoro —
  anno, mese, giorni del mese (automatici da mese e anno), mensilità (12/13/14) e retribuzione oraria —
  poi il **totale delle ore per sei tipologie**: ordinario · festivi (senza maggiorazione) · fuori sede ·
  notturno · supplenze festive · supplenze ordinarie, ciascuna con la **maggiorazione in percentuale**
  accanto alle ore (l'Excel aggiornato del committente usa il 35%); % di tassazione
  (aliquota contributiva: 9,19% standard, 5,84% apprendistato, +0,30% con CIGS)
- **19 passaggi di calcolo** per busta paga e IRPEF (più **8 passaggi** dedicati alla rata INAIL) con
  formula simbolica, formula con i tuoi numeri e spiegazione
- **🆕 v2.2.1 — modulo INAIL a due blocchi**: la raccolta dati segue l'ordine di lavoro — prima i
  dati dell'anno scorso (anno, quattro retribuzioni, tassi INAIL, rata anticipata) e poi i dati
  dell'anno corrente (anno, tassi); le quattro retribuzioni non sono trimestri e le etichette lo
  indicano esplicitamente
- **🆕 v2.2.0 — rata INAIL netta anticipata anno corrente**: nuova modalità di calcolo con il modello
  del file «Calcolo rata INAIL netta anticipata anno corrente.xlsx» — premio dell'anno scorso per
  retribuzione (retribuzione × tasso in pmm / 1000 + addizionale 1%), saldo con la rata anticipata,
  anticipo dell'anno corrente sulle retribuzioni dell'anno scorso con i tassi correnti (+1%) e rata
  netta di febbraio; **🆕 tasto «Indietro» in testa a ogni pagina** oltre che in fondo
- **🆕 v2.1.0 — IRPEF netta esplicita**: nuova grandezza «IRPEF netta» = IRPEF lorda − detrazioni da
  lavoro dipendente (mensile e annua), mostrata in evidenza in ogni modalità: per molte persone è la
  «vera imposta IRPEF»; la netta dopo ulteriore detrazione, familiari e trattamento integrativo è ora
  etichettata «IRPEF dovuta»
- **🆕 v2.1.1 — detrazioni mensili in evidenza**: nella modalità «detrazioni da lavoro dipendente» la
  scheda finale mostra come numero principale la **detrazione del mese** (detrazione ripartita +
  maggiorazione 65 € mensile), come nelle altre due modalità; le righe mensili precedono quelle annue
  e le righe della maggiorazione a zero non vengono più mostrate
- **🆕 v2.1.0 — ripartizione sui giorni**: IRPEF lorda e trattamento integrativo mensili si ripartiscono
  sui giorni del mese su 365 (modello del file «retribuzione netta.xlsx»), in coerenza con detrazioni e
  ulteriore detrazione; la maggiorazione di 65 € è ripartita anche sul mese
- **8 lingue complete** — italiano, inglese, francese, tedesco, olandese, spagnolo, portoghese, ceco
  (numeri e valute formattati per ogni locale con `Intl.NumberFormat`)
- **Proiezione annua** — scaglione di reddito, contributi, IRPEF lorda/netta, reddito netto annuo,
  paga mensile media e incidenza di contributi e imposte
- **Registro dei calcoli** a **65 colonne** (busta paga + rata INAIL) con esportazione CSV in due formati
  (italiano: punto e virgola e virgola decimale · standard: virgola e punto decimale)
- **Banner memoria locale** al primo accesso (accetta / rifiuta / preferenze, validità 180 giorni,
  revoca dal piè di pagina)
- **Esempio predefinito** con i dati dei file «retribuzione netta.xlsx» aggiornato (busta paga,
  sei tipologie) e «Calcolo rata INAIL netta anticipata anno corrente.xlsx» (rata INAIL)
- **Responsive** — computer, tablet e telefono (verificata a 375 px senza scorrimento orizzontale)
- **Stampa** dei risultati e **modulo di contatto** (adeohere@gmail.com)

## 🎯 Le quattro modalità di calcolo

| Obiettivo | Cosa ottieni |
|---|---|
| **Calcolare l'IRPEF netta** | IRPEF lorda, **IRPEF netta (lorda − detrazioni da lavoro dipendente)** e IRPEF dovuta, del mese e dell'anno, con scaglioni, detrazioni e trattamento integrativo |
| **Calcolare le detrazioni da lavoro dipendente** | Detrazione annua per fascia di reddito, maggiorazione 65 € per gli over 65, ulteriore detrazione, **detrazione del mese in evidenza**, ripartizione mensile |
| **Calcolare la paga netta** | Il percorso completo fino al **total busta paga** del mese, con le sei tipologie di lavoro e le maggiorazioni in percentuale, come nel file Excel aggiornato di riferimento |
| **Calcolare la rata INAIL netta anticipata anno corrente** | Premio INAIL dell'anno scorso per retribuzione, saldo con la rata anticipata versata, anticipo dell'anno corrente e **rata netta di febbraio** da versare, come nel file Excel di riferimento |

## 📊 Come funziona (in breve)

L'applicazione è organizzata in **4 schermate**: domanda iniziale → inserimento dati → risultati
passo per passo → registro e informazioni. Il motore lavora su due livelli: quello **mensile** (come
la busta paga e il file Excel del progetto) e quello **annuale** (scaglioni IRPEF e detrazioni). Le
detrazioni annuali si ripartiscono sul mese **in proporzione ai giorni del mese su 365**, come nel
modello di riferimento. Tutte le formule, nell'ordine, sono nel capitolo 6 della documentazione PDF.
La modalità **rata INAIL** segue il percorso dedicato in 8 passaggi del file «Calcolo rata INAIL
netta anticipata anno corrente.xlsx»: retribuzioni e tassi dell'anno scorso per retribuzione, addizionale
dell'1%, saldo con la rata anticipata, anticipo con i tassi dell'anno corrente e rata netta di febbraio.

## 🔢 Parametri fiscali 2026

| Parametro | Valore |
|---|---|
| Scaglioni IRPEF | 23% fino a 28.000 € · 33% da 28.000 a 50.000 € (Legge di Bilancio 2026) · 43% oltre |
| Detrazione da lavoro dipendente | 1.955 € (1.380 € tempo determinato) fino a 15.000 €; decrescente tra 15.000 e 28.000 €; da 28.000 a 50.000 € fino a zero |
| Maggiorazione over 65 | +65 € con reddito tra 25.000 e 35.000 € |
| Ulteriore detrazione | **1.000 € fissa** quando attiva (come nel file Excel aggiornato del committente); la legge la degrada tra 32.000 e 40.000 € |
| Trattamento integrativo | fino a 1.200 € annui (regole a due casi fino a 28.000 €) |
| Minimale INPS giornaliero (opzionale) | 58,13 € |
| Massimale contributivo annuo | 122.295 € |
| Aliquota contributiva del lavoratore | 9,19% standard · 5,84% apprendistato · +0,30% con CIGS (input «Tassa fisc percentuale» nel file) |
| IRPEF lorda mensile | **23% dell'imponibile fiscale del mese** (cella B40 del file aggiornato); annua per scaglioni per la proiezione annua |
| Addizionali regionali/comunali | **importi fissi del mese in euro** (celle B53/B54 del file aggiornato, es. 14 € + 3 €) |

Fonti: Agenzia delle Entrate; Legge di Bilancio 2026; L. 207/2024; INPS, circolari n. 6 e n. 8 del 2026.
Elenco completo con collegamenti nella documentazione (capitolo 7).

## ✅ Verifiche

Il motore di calcolo è verificato con uno script automatico: **95 asserzioni su 95 superate**.

- **File Excel «retribuzione netta.xlsx» aggiornato** (maggio 2026, v2.3.1, sei tipologie): tutte le voci del
  lordo, contributi, detrazioni, **IRPEF lorda mensile 307,80 € (= 23% dell'imponibile fiscale, cella B40)**,
  somma integrativa 64,24 € (4,8%), addizionali 17,00 € e **retr. netta + integr. 1.322,34 €** identici al
  centesimo all'Excel (cella B56)
- **Caso con una sola tipologia maggiorata** (fuori sede 25 ore al 30%, aprile): il total busta paga è
  **1.253,24 €** con l'IRPEF lorda mensile al 23% (v2.3.1)
- **Esempio guidato della specifica** (30.000 € in 13 mensilità, over 65):
  IRPEF netta annua (lorda − detrazioni) **4.221,60 €** · IRPEF dovuta **3.221,60 €** ·
  reddito netto annuo **24.021,40 €** · paga mensile media **1.847,80 €**
- **File Excel «Calcolo rata INAIL netta anticipata anno corrente.xlsx»** (v2.2.0): premio dell'anno
  scorso **339,69 €**, saldo **70,26 €**, rata anticipo lorda **322,94 €** e **rata INAIL netta di
  febbraio 393,20 €** — identici al centesimo all'Excel; caso di prova aggiuntivo con quattro retribuzioni
  piene e tassi diversi
- Bordi degli scaglioni (28.000 €, 50.000 €), soglie delle detrazioni (15.000/32.000/40.000 €),
  regole del trattamento integrativo e opzione minimale INPS

## 🧪 Test

```bash
node test/test_engine.js
```

Lo script estrae il motore di calcolo da `index.html` ed esegue le 95 asserzioni (caso del file
«retribuzione netta» aggiornato, tipologia maggiorata singola, esempio della specifica, bordi degli
scaglioni, trattamento integrativo, minimale INPS, rata INAIL, assenza di valori anomali).

## 🚀 GitHub Pages (già attivo — come aggiornare il sito)

1. Il sito pubblico è già online: **<https://adeo-blip.github.io/calcolo-paga-netta/>**
2. Per **pubblicare un aggiornamento**: entra nel repository, premi **Add file → Upload files**
3. Trascina i file aggiornati (`index.html`, `README.md`, i PDF in `docs/`, il test in `test/`)
   sovrascrivendo gli esistenti (il trascinamento conserva la struttura delle cartelle)
4. Messaggio di commit (es. «v2.1.0») → **Commit changes**
5. Dopo uno o due minuti il sito si aggiorna da solo

## 📁 Struttura del repository

```
calcolo-paga-netta/
├── index.html                                    # l'applicazione (file unico, nessuna dipendenza)
├── README.md                                     # questo documento
├── docs/
│   ├── Documentazione_Calcolo_Paga_Netta_v2.3.1.pdf   # documentazione completa del progetto (19 pagine)
│   └── specifica_v1.0.0.pdf                      # specifica originale del progetto
└── test/
    └── test_engine.js                            # verifica automatica del motore (93 asserzioni)
```

## ⚠️ Limiti e ipotesi

Risultato **indicativo a scopo didattico**: non sostituisce la busta paga né un consulente del lavoro.
In sintesi: la somma integrativa (7,1% / 5,3% / 4,8%) è un'ipotesi del modello Excel di riferimento,
non una norma di legge (disattivabile); le addizionali usano le aliquote inserite senza deduzioni
proprie di regioni e comuni; regimi speciali, fondi pensione, TFR e mensilità aggiuntive separate non
sono calcolati; la maggiorazione di 65 € richiede la casella «Ho compiuto 65 anni». Elenco completo
nel capitolo 9 della documentazione.

## 🔒 Privacy

Nessun dato viene inviato in rete. Preferenze e cronologia dei calcoli restano nella memoria locale
(`localStorage`) del browser: banner al primo accesso, scelta granulare, validità 180 giorni,
revoca sempre disponibile. Senza consenso nulla viene memorizzato.

## 📬 Contatti

Osservazioni, errori e proposte: **adeohere@gmail.com** (modulo dedicato dentro l'applicazione).

---

*created by Adeo Patapo AI powered by Z.ai GLM-5.4 · specifica v1.0.0 realizzata in v2.0.0 · aggiornata in v2.3.1*
