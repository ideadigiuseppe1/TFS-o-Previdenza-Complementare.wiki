# Ricostruzione dei rendimenti storici e parametri della simulazione

## Perché ricostruire le serie

I comparti Azionario e Obbligazionario di Perseo Sirio sono operativi dal 1° dicembre 2023. Lo storico direttamente osservabile è quindi troppo breve per una simulazione di lungo periodo. Per costruire una serie sintetica estesa al periodo 2012–2025, il progetto utilizza benchmark e indici proxy coerenti, per quanto possibile, con le esposizioni descritte nella Nota informativa del fondo. 
**La serie ricostruita è una stima modellistica, non una serie storica ufficiale del fondo.**

## Benchmark teorici

### Comparto azionario

- 70% MSCI World 100% Hedged to EUR Net TR.
- 30% MSCI World Net TR in euro.

### Comparto obbligazionario

- 35% ICE BofA Pan-Europe Government TR EUR hedged.
- 25% ICE BofA US Treasury TR EUR hedged.
- 10% ICE BofA 1–10 Year Global Inflation-Linked Government ex-Japan TR EUR unhedged.
- 30% ICE BofA Global Corporate TR EUR hedged.

Per alcune componenti, la serie storica è stata ricostruita con indici proxy o ETF quando non era disponibile una serie completa del benchmark indicato. In particolare, la quota core europea usa Bloomberg Euro Treasury 50bn Bond per il 2012–2017 e Amundi Core Euro Government Bond UCITS ETF Acc (ISIN LU1437018598) per il 2018–2025, reintegrando lo 0,09% di spese correnti per rendere il dato più comparabile a un indice lordo. La componente US Treasury utilizza ICE US Treasury 1–3 Year Bond hedged to EUR; la componente inflation-linked usa Bloomberg World Government Inflation-Linked TR EUR; la componente corporate usa Bloomberg Global Aggregate Corporate EUR Hedged. Per le componenti con serie non disponibile per tutto l’intervallo, l’anno iniziale effettivo va indicato nei dati di input e non va estrapolato implicitamente.

## Normalizzazione: imposte, costi e frizioni

Il rendimento teorico ponderato dei benchmark non equivale al rendimento conseguibile da un comparto pensionistico: i benchmark possono non incorporare l’imposizione fiscale, le spese correnti e gli effetti della liquidità o della gestione effettiva. Per ridurre il rischio di sovrastimare i risultati del fondo, il progetto applica una normalizzazione basata su:

1. imposta sostitutiva sui rendimenti del fondo pensione, modellata al 20%;
2. TER medio utilizzato nel modello;
3. un’ulteriore rettifica prudenziale (*Factor Drop*) per lo scostamento tra serie teoriche e risultati osservati.

La formula generale da documentare è:

`rendimento netto stimato = (rendimento benchmark ponderato − TER) × (1 − aliquota fiscale) − rettifica prudenziale`

La rettifica non va presentata come una legge universale del mercato: è una scelta di calibrazione del modello, che deve essere supportata dai dati utilizzati e mantenuta separata dalle imposte e dai costi già sottratti. L’aliquota uniforme del 20% è una semplificazione: il trattamento fiscale dei rendimenti dei fondi pensione considera anche la componente riferibile a titoli pubblici soggetta a un trattamento diverso, perciò il carico effettivo può non coincidere con il 20% applicato indistintamente a ogni componente.

### Calibrazione obbligazionaria sul 2024–2025

Nel confronto disponibile, il comparto obbligazionario sintetico ha rendimento teorico del 4,04% nel 2024 e dell’1,15% nel 2025; il rendimento attribuito al fondo reale è rispettivamente 1,84% e 2,17%. La media teorica è circa 2,60%, quella reale circa 2,01%, con uno scostamento medio vicino a 0,59 punti percentuali. Il modello adotta quindi una rettifica sottrattiva prudenziale dello 0,60% annuo per la serie obbligazionaria ricostruita.

Questa calibrazione su due sole osservazioni annuali è un "dato fragile": può essere influenzata da tempi di valorizzazione, composizione effettiva del portafoglio e differenze tra indici proxy e benchmark. Il valore dello 0,60% è pertanto un parametro del modello, non una misura certa e stabile dei costi effettivi del fondo.

Per il comparto Azionario il modello usa una rettifica prudenziale del 3,5% annuo. La documentazione finale dovrà indicare esattamente se tale rettifica è sottratta in punti percentuali o applicata come fattore moltiplicativo, e mostrare la derivazione quantitativa. Le due operazioni non sono equivalenti. Inoltre, se il *Factor Drop* comprende già costi o frizioni, questi non devono essere sottratti una seconda volta nel TER o in altri aggiustamenti.

## Profili bilanciati e rendimenti usati dal simulatore

Dopo la normalizzazione delle serie azionaria e obbligazionaria, i profili misti sono ricostruiti applicando i pesi previsti:

- Azionario: 100% azionario.
- Bilanciato dinamico: 70% azionario / 30% obbligazionario.
- Bilanciato crescita: 50% azionario / 50% obbligazionario.
- Bilanciato prudente: 30% azionario / 70% obbligazionario.

Il progetto calcola la media aritmetica dei rendimenti annuali del periodo di riferimento (2013–2025) per ottenere i parametri medi usati nei profili di investimento. Attenzione: usare la media aritmetica come rendimento costante composto per decenni non equivale a riprodurre il rendimento geometrico storico e può sovrastimare la crescita composta quando i rendimenti sono volatili. La scelta deve essere dichiarata e, prima di pubblicare conclusioni forti, confrontata almeno con una simulazione che applichi la sequenza storica annuale o con il rendimento geometrico. I tassi inseriti attualmente negli script di simulazione sono **5,02% fino a 45 anni, 4,37% tra 46 e 50 anni, 3,09% tra 51 e 55 anni e 2,32% oltre i 55 anni**. Gli script di scenario applicano questi tassi già al netto della fiscalità sui rendimenti: non ricalcolano al loro interno l’intera serie dei benchmark.

## Riproducibilità

La repository contiene i file delle serie annuali, i valori dei proxy, il TER adottato, il calcolo delle imposte e le formule del *Factor Drop* così da ricostruire indipendentemente i tassi medi utilizzati negli script di scenario. 