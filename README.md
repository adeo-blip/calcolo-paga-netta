# 🧮 Calcolo Paga Netta · 2026

**Versione 2.0.0 · parametri fiscali 2026 · file HTML unico · 8 lingue · creato da Adeo Patapo (AI powered by Z.ai GLM-5.4)**

Applicazione web che calcola la **paga mensile netta** di un lavoratore dipendente italiano,
l'**IRPEF netta** e le **detrazioni da lavoro dipendente**, mostrando **a ogni passaggio la formula
utilizzata e una breve spiegazione**. Tutto il calcolo avviene nel browser: **nessun dato lascia mai
il dispositivo**, nessuna chiamata di rete, nessuna dipendenza da installare.

> 🌐 **Uso online:** <https://adeo-blip.github.io/calcolo-paga-netta/> (dopo l'attivazione di GitHub
> Pages, vedi sotto) · 💻 **Uso offline:** scarica `index.html` e aprilo con un doppio clic.

---

## ✨ Funzionalità

- **Menu a tendina iniziale** — alla apertura l'app chiede «Che cosa vuoi calcolare?»:
  IRPEF netta · detrazioni da lavoro dipendente · paga netta
- **Dati indispensabili comuni** — paga oraria/h, ore ordinarie, % maggiorazione straordinario,
  ore di straordinario, mese, giorni del mese, mensilità (12/13/14), % di tassazione
  (aliquota contributiva: 9,19% standard, 5,84% apprendistato, +0,30% con CIGS)
- **18 passaggi di calcolo** con formula simbolica, formula con i tuoi numeri e spiegazione
- **8 lingue complete** — italiano, inglese, francese, tedesco, olandese, spagnolo, portoghese, ceco
  (numeri e valute formattati per ogni locale con `Intl.NumberFormat`)
- **Proiezione annua** — scaglione di reddito, contributi, IRPEF lorda/netta, reddito netto annuo,
  paga mensile media e incidenza di contributi e imposte
- **Registro dei calcoli** a **38 colonne** con esportazione CSV in due formati
  (italiano: punto e virgola e virgola decimale · standard: virgola e punto decimale)
- **Banner memoria locale** al primo accesso (accetta / rifiuta / preferenze, validità 180 giorni,
  revoca dal piè di pagina)
- **Esempio predefinito** con i dati del file «total busta paga.xlsx», riprodotto al centesimo
- **Responsive** — computer, tablet e telefono (verificata a 375 px senza scorrimento orizzontale)
- **Stampa** dei risultati e **modulo di contatto** (adeohere@gmail.com)

## 🎯 Le tre modalità di calcolo

| Obiettivo | Cosa ottieni |
|---|---|
| **Calcolare l'IRPEF netta** | IRPEF lorda e netta del mese e dell'anno, con scaglioni, detrazioni e trattamento integrativo |
| **Calcolare le detrazioni da lavoro dipendente** | Detrazione annua per fascia di reddito, maggiorazione 65 € per gli over 65, ulteriore detrazione, ripartizione mensile |
| **Calcolare la paga netta** | Il percorso completo fino al **total busta paga** del mese, come nel file Excel di riferimento |

## 📊 Come funziona (in breve)

L'applicazione è organizzata in **4 schermate**: domanda iniziale → inserimento dati → risultati
passo per passo → registro e informazioni. Il motore lavora su due livelli: quello **mensile** (come
la busta paga e il file Excel del progetto) e quello **annuale** (scaglioni IRPEF e detrazioni). Le
detrazioni annuali si ripartiscono sul mese **in proporzione ai giorni del mese su 365**, come nel
modello di riferimento. Tutte le formule, nell'ordine, sono nel capitolo 6 della documentazione PDF.

## 🔢 Parametri fiscali 2026

| Parametro | Valore |
|---|---|
| Scaglioni IRPEF | 23% fino a 28.000 € · 33% da 28.000 a 50.000 € (Legge di Bilancio 2026) · 43% oltre |
| Detrazione da lavoro dipendente | 1.955 € (1.380 € tempo determinato) fino a 15.000 €; decrescente tra 15.000 e 28.000 €; da 28.000 a 50.000 € fino a zero |
| Maggiorazione over 65 | +65 € con reddito tra 25.000 e 35.000 € |
| Ulteriore detrazione | 1.000 € fino a 32.000 €, decrescente fino a 40.000 € |
| Trattamento integrativo | fino a 1.200 € annui (regole a due casi fino a 28.000 €) |
| Minimale INPS giornaliero (opzionale) | 58,13 € |
| Massimale contributivo annuo | 122.295 € |
| Aliquota contributiva del lavoratore | 9,19% standard · 5,84% apprendistato · +0,30% con CIGS |

Fonti: Agenzia delle Entrate; Legge di Bilancio 2026; L. 207/2024; INPS, circolari n. 6 e n. 8 del 2026.
Elenco completo con collegamenti nella documentazione (capitolo 7).

## ✅ Verifiche

Il motore di calcolo è verificato con uno script automatico: **46 asserzioni su 46 superate**.

- **File Excel «total busta paga.xlsx»** riprodotto **al centesimo**:
  total busta paga **1.253,24 €** · IRPEF netta 72,03 € · detrazione annua 2.852,48 €
- **Esempio guidato della specifica** (30.000 € in 13 mensilità, over 65):
  IRPEF netta annua **3.221,63 €** · reddito netto annuo **24.021,37 €** · paga mensile media **1.847,80 €**
- Bordi degli scaglioni (28.000 €, 50.000 €), soglie delle detrazioni (15.000/32.000/40.000 €),
  regole del trattamento integrativo e opzione minimale INPS

## 🧪 Test

```bash
node test/test_engine.js
```

Lo script estrae il motore di calcolo da `index.html` ed esegue le 46 asserzioni (casi di riferimento,
bordi degli scaglioni, trattamento integrativo, minimale INPS, assenza di valori anomali).

## 🚀 Abilitare GitHub Pages (link pubblico per gli amici)

1. Entra nel repository e premi **Add file → Upload files**
2. Trascina **il contenuto di questa cartella**: `index.html`, `README.md` e le cartelle `docs/` e `test/`
   (il trascinamento delle cartelle conserva la struttura)
3. Scrivi un messaggio di commit (es. «v2.0.0») e premi **Commit changes**
4. Apri **Settings → Pages**; alla voce *Build and deployment → Source* scegli **Deploy from a branch**,
   poi *Branch: `main` · Folder: `/ (root)`* e premi **Save**
5. Dopo circa un minuto il sito risponde all'indirizzo:
   **<https://adeo-blip.github.io/calcolo-paga-netta/>**

Per **aggiornare** l'app: ricarica i file aggiornati nel repository (Add file → Upload files → sovrascrivi)
e il sito si aggiorna da solo.

## 📁 Struttura del repository

```
calcolo-paga-netta/
├── index.html                                    # l'applicazione (file unico, nessuna dipendenza)
├── README.md                                     # questo documento
├── docs/
│   ├── Documentazione_Calcolo_Paga_Netta_v2.0.0.pdf   # documentazione completa del progetto (14 pagine)
│   └── specifica_v1.0.0.pdf                      # specifica originale del progetto
└── test/
    └── test_engine.js                            # verifica automatica del motore (46 asserzioni)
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

*created by Adeo Patapo AI powered by Z.ai GLM-5.4 · specifica v1.0.0 riscritta e realizzata in v2.0.0*
