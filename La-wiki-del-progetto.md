# Ricostruzione dei rendimenti storici e parametri della simulazione
È stato preso come riferimento iniziale il fondo pensione Perseo Sirio, fondo a cui possono aderire tutti i dipententi pubblici, esclusi i soggetti di diritto pubblico, quindi personale delle FF.PP. e FF.AA., Vigili del Fuoco, Magistrati e professori ordinari (tra gli altri..).

## Perché ricostruire le serie
I comparti Azionario e Obbligazionario di Perseo Sirio sono operativi dal 1° dicembre 2023. Lo storico direttamente osservabile è quindi troppo breve per una simulazione di lungo periodo. Per costruire una serie sintetica estesa al periodo 2012–2025, il progetto utilizza benchmark e indici proxy coerenti, per quanto possibile, con le esposizioni descritte nella Nota informativa del fondo. **La serie ricostruita è una stima modellistica, non una serie storica ufficiale del fondo.**
## Benchmark teorici

### Comparto Azionario

- 70% MSCI World 100% Hedged to EUR Net TR.
- 30% MSCI World Net TR in euro.

### Comparto Obbligazionario

- 35% ICE BofA Pan-Europe Government TR EUR hedged.
- 25% ICE BofA US Treasury TR EUR hedged.
- 10% ICE BofA 1–10 Year Global Inflation-Linked Government ex-Japan TR EUR unhedged.
- 30% ICE BofA Global Corporate TR EUR hedged.

Per alcune componenti, la serie storica è stata ricostruita con indici proxy o ETF quando non era disponibile una serie completa del benchmark indicato. In particolare, la quota core europea usa Bloomberg Euro Treasury 50bn Bond per il 2012–2017 e Amundi Core Euro Government Bond UCITS ETF Acc (ISIN LU1437018598) per il 2018–2025, reintegrando lo 0,09% di spese correnti per rendere il dato più comparabile a un indice lordo. La componente US Treasury utilizza ICE US Treasury 1–3 Year Bond hedged to EUR; la componente inflation-linked usa Bloomberg World Government Inflation-Linked TR EUR; la componente corporate usa Bloomberg Global Aggregate Corporate EUR Hedged. Per le componenti con serie non disponibile per tutto l’intervallo, l’anno iniziale effettivo va indicato nei dati di input e non va estrapolato implicitamente.

## Normalizzazione: imposte, costi e frizioni

Il rendimento teorico ponderato dei benchmark non equivale al rendimento conseguibile da un comparto pensionistico: i benchmark possono non incorporare l’imposizione fiscale, le spese correnti e gli effetti della liquidità o della gestione effettiva. Per ridurre il rischio di sovrastimare i risultati del fondo, il progetto applica una normalizzazione basata su:

1. imposta sostitutiva sui rendimenti del fondo pensione al 20%;
2. TER medio utilizzato nel modello;
3. un’ulteriore rettifica prudenziale (*Factor Drop*) per lo scostamento tra serie teoriche e risultati osservati.

La formula generale da documentare è:

`rendimento netto stimato = (rendimento benchmark ponderato − TER) × (1 − aliquota fiscale) − rettifica prudenziale`

La rettifica non va presentata come una legge universale del mercato: è una scelta di calibrazione del modello, che deve essere supportata dai dati utilizzati e mantenuta separata dalle imposte e dai costi già sottratti. L’aliquota uniforme del 20% è una semplificazione poiché la plusvalenza derivante da investimento nella componente obbligazionaria all'interno del fondo pensione andrebbe tassata al 12.5% anziché il 20%..

### Calibrazione obbligazionaria sul 2024–2025

Nel confronto disponibile, il comparto obbligazionario sintetico ha rendimento teorico del 4,04% nel 2024 e dell’1,15% nel 2025; il rendimento attribuito al fondo reale è rispettivamente 1,84% e 2,17%. La media teorica è circa 2,60%, quella reale circa 2,01%, con uno scostamento medio vicino a 0,59 punti percentuali. Il modello adotta quindi una rettifica sottrattiva prudenziale dello 0,60% annuo per la serie obbligazionaria ricostruita.

Questa calibrazione su due sole osservazioni annuali è fragile: può essere influenzata da tempi di valorizzazione, composizione effettiva del portafoglio e differenze tra indici proxy e benchmark. Il valore dello 0,60% è pertanto un parametro del modello, non una misura certa e stabile dei costi effettivi del fondo.

Per il comparto Azionario il modello usa una rettifica prudenziale del 3,5% annuo. La documentazione finale dovrà indicare esattamente se tale rettifica è sottratta in punti percentuali o applicata come fattore moltiplicativo, e mostrare la derivazione quantitativa. Le due operazioni non sono equivalenti. Inoltre, se il *Factor Drop* comprende già costi o frizioni, questi non devono essere sottratti una seconda volta nel TER o in altri aggiustamenti.

## Profili bilanciati e rendimenti usati dal simulatore

Dopo la normalizzazione delle serie azionaria e obbligazionaria, i profili misti sono ricostruiti applicando i pesi previsti:

- Azionario: 100% azionario.
- Bilanciato dinamico: 70% azionario / 30% obbligazionario.
- Bilanciato crescita: 50% azionario / 50% obbligazionario.
- Bilanciato prudente: 30% azionario / 70% obbligazionario.

Il progetto calcola la media aritmetica dei rendimenti annuali del periodo di riferimento (2013–2025) per ottenere i parametri medi usati nei profili di investimento. Attenzione: usare la media aritmetica come rendimento costante composto per decenni non equivale a riprodurre il rendimento geometrico storico e può sovrastimare la crescita composta quando i rendimenti sono volatili. La scelta deve essere dichiarata e, prima di pubblicare conclusioni forti, confrontata almeno con una simulazione che applichi la sequenza storica annuale o con il rendimento geometrico. I tassi inseriti attualmente negli script di simulazione sono **5,02% fino a 45 anni, 4,37% tra 46 e 50 anni, 3,09% tra 51 e 55 anni e 2,32% oltre i 55 anni**. Gli script di scenario applicano questi tassi già al netto della fiscalità sui rendimenti: non ricalcolano al loro interno l’intera serie dei benchmark.

## Limiti e riproducibilità

Per rendere il procedimento pienamente replicabile, la repository contiene il file sorgente delle serie annuali, i valori dei proxy, il TER adottato, il calcolo delle imposte e le formule del *Factor Drop*. I risultati vanno descritti come simulazioni condizionate alle ipotesi sopra riportate, non come previsioni certe né come rendimenti ufficiali di Perseo Sirio.

# Metodo di calcolo del TFS
Questa pagina descrive il calcolo implementato negli script e separa gli elementi basati su una disposizione normativa dalle approssimazioni introdotte per rendere possibile la simulazione.

## Riferimento normativo e struttura generale
Per i dipendenti statali iscritti al regime di buonuscita (il famoso "TFS"), l'art. 3 del D.P.R. 29 dicembre 1973, n. 1032 stabilisce che l'indennità è pari a tanti dodicesimi della base contributiva quanti sono gli anni di servizio computabili. L'art. 38 dello stesso decreto individua la base contributiva, riferendola all'80% dello stipendio, paga o retribuzione annui, oltre agli assegni e alle indennità previsti come utili ai fini previdenziali (D.P.R. 1032/1973).

La forma generale della regola è quindi basata su una quota mensilizzata della base contributiva utile, moltiplicata per gli anni di servizio computabili. Nel modello, tuttavia, la retribuzione utile non è ricostruita voce per voce sulla base del cedolino e delle regole contributive applicabili a ciascuna indennità. Viene utilizzata la RAL prodotta dalla funzione retributiva e viene applicato un coefficiente di approssimazione.

## Formula utilizzata
Il codice applica questi passaggi:

$$B_{\text{modello}} = RAL_{\text{finale}} \times 0{,}90$$

$$B_{\text{sei scatti}} = B_{\text{modello}} \times 1{,}15$$

$$TFS_{\text{lordo}} = B_{\text{sei scatti}} \times \frac{0{,}80}{12} \times N$$

dove:
* "RAL FINALE" è la RAL dell'ultimo anno simulato, inclusa la rivalutazione annua del 2,03%;
* 0,90 è il coefficiente di riduzione adottato dal modello per approssimare la base retributiva utile;
* 1,15 rappresenta la maggiorazione dei "sei scatti";
* 0,80/12 è l'80% di una dodicesimo della RAL annua;
* N è il numero di anni di servizio conteggiati nello scenario.

### Precisazione sul coefficiente del 90%
Il coefficiente del 90% è una **semplificazione del simulatore**. Non è una percentuale generale indicata dall'art. 3 o dall'art. 38 del D.P.R. 1032/1973. La norma individua una base contributiva costituita dall'80% della retribuzione utile e dagli specifici assegni e indennità ammessi. Per applicare il calcolo a un caso reale occorrerebbe ricostruire puntualmente quali voci della retribuzione siano utili al TFS e come siano trattate. Non è quindi corretto descrivere il 90% come una regola normativa che elimina automaticamente tutte le componenti accessorie.

La formula usata consente di mantenere un parametro uniforme nei quattro scenari, ma può produrre scostamenti rispetto alla liquidazione effettiva.

## Maggiorazione dei sei scatti
La disciplina dei sei scatti stipendiali è contenuta nell'art. 6-bis del D.L. 21 settembre 1987, n. 387, convertito dalla L. 20 novembre 1987, n. 472 e successivamente modificato; la disciplina è richiamata anche dall'art. 1911 del D.Lgs. 15 marzo 2010, n. 66 per il personale militare. La disciplina prevede, per le categorie e le causali individuate dalla legge, sei scatti del 2,50% ciascuno, pari complessivamente al 15%, da applicare secondo la base stipendiale prevista dalla norma (L. 472/1987).

La spettanza dipende dalla fattispecie di cessazione. Tra i casi previsti dalla disciplina vi sono la cessazione per raggiunti limiti di età, la permanente inabilità al servizio incondizionato e il decesso. Per le specifiche ipotesi di cessazione a domanda, la normativa richiede anche il compimento di 55 anni di età e il raggiungimento di 35 anni di servizio utile. I due requisiti anagrafico e di servizio vanno quindi letti insieme quando si valuta questa particolare modalità di cessazione; non sostituiscono le altre causali previste dalla norma.

Nei quattro scenari la simulazione assume il beneficio del 15%. Gli scenari prevedono un'età finale di 61 o 66 anni e, rispettivamente, 43, 48, 36 o 41 anni simulati di servizio; vengono quindi superate le soglie dei 55 anni di età e dei 35 anni di servizio.

## Anzianità utile e ausiliaria
Il numero di anni utilizzato dal codice è la differenza tra età di pensionamento ed età iniziale. Gli scenari hanno quindi 43 anni (18–61), 48 anni (18–66), 36 anni (25–61) e 41 anni (25–66). Negli scenari a 66 anni, i cinque anni di ausiliaria sono inclusi nel totale. Per convenzione, il codice mantiene il grado massimo raggiunto e continua ad applicare la crescita retributiva del 2,03% annuo; quegli anni aumentano anche il moltiplicatore per gli anni di servizio della formula TFS.

## Franchigia fiscale
Il modello applica una franchigia di 309,87 euro per ciascun anno conteggiato:

$$F = 309{,}87 \times N$$

$$\text{Imponibile}_{\text{TFS}} = \max(0, \text{TFS}_{\text{lordo}} - F)$$

Il riferimento fiscale è l'art. 19, comma 2-bis, del D.P.R. 22 dicembre 1986, n. 917 (TUIR), che disciplina l'imponibilità delle indennità equipollenti e prevede una riduzione di 309,87 euro per ciascun anno preso a base di commisurazione, con l'esclusione dei periodi di anzianità convenzionale. L'importo di 309,87 euro corrisponde alla conversione in euro delle 600.000 lire indicate nella formulazione originaria della norma.
Nel codice (script) la franchigia è applicata sottraendo l'intero importo annuo dal TFS lordo e moltiplicandolo per tutti gli anni simulati, inclusi quelli assegnati all'ausiliaria.

## Tassazione adottata dal simulatore
Dopo aver sottratto la franchigia, il codice calcola un reddito di riferimento:

$$\text{Reddito}_{\text{rif}} = \frac{\text{Imponibile}_{\text{TFS}}}{N} \times 12$$

Su questo importo applica la funzione di aliquota media IRPEF implementata nello script, basata sugli scaglioni assunti per il 2026; l'imposta risultante viene applicata all'intero imponibile TFS. In questo modo il modello produce un'aliquota effettiva media coerente con il proprio reddito di riferimento.

Questo procedimento è una semplificazione fiscale. Non ricostruisce i redditi imponibili individuali dei cinque anni precedenti e non simula separatamente la riliquidazione da parte dell'amministrazione finanziaria.

## Tempi di liquidazione
Gli script calcolato il "tempo di pagamento" del TFS in linea con la norma del 2026, quindi con una, due o tre rate in funzione dell'importo lordo simulato, con tempi di 12, 24 e 36 mesi. La disciplina relativa ai termini di pagamento è stata modificata per specifiche cessazioni dal 2027.


# Metodo TFR e previdenza complementare
Questa pagina descrive l'ipotesi alternativa utilizzata nel progetto. Per il personale considerato (personale militare), al 2026, non esiste la possibilità di scegliere di ricevere il TFR e avere la previdenza complementare ma si tratta di uno scenario controfattuale. Alcuni dati provengono dal Fondo pensione Perseo Sirio, come già spiegato precedentemente.

## Quota annua di TFR adottata
Il codice calcola la quota annua nel modo seguente:
 $$TFR_{annuo} = \frac{RAL}{13{,}5} - 0{,}005 \times RAL$$

La prima componente, \frac{RAL}{13{,}5} , corrisponde al 7,4074% della retribuzione assunta nel modello. Dalla quota viene sottratto lo 0,5% della RAL, ottenendo una percentuale netta di accantonamento di circa il 6,9074%, arrotondata convenzionalmente al 6,91%.

La formula è utilizzata dal simulatore per rappresentare l'accantonamento del TFR nel percorso ipotetico. La base retributiva effettivamente utile al TFR dipende dalla disciplina applicabile e dalle voci retributive considerate; il codice usa la RAL modellata come base uniforme. Per la versione definitiva della Wiki è opportuno collegare il dettaglio normativo relativo al TFR pubblico e alle regole di transizione dal TFS.

## Contributi alla previdenza complementare
Oltre alla quota TFR, il modello inserisce due contributi annuali:

$$C_{lavoratore} = 0{,}01 \times RAL$$

$$C_{datore} = 0{,}01 \times RAL$$

Il contributo del lavoratore pari all'1% è una scelta del caso di studio. Anche il contributo datoriale dell'1% è un'ipotesi che ha come base di riferimento il Fondo pensione Perseo Sirio. Il codice non distingue ulteriori livelli contributivi o aliquote per profilo professionale.

Il flusso annuo complessivo versato al fondo è quindi la somma di TFR, contributo del lavoratore e contributo datoriale. Gli script rivalutano il montante già accumulato all'inizio di ogni anno e aggiungono poi il flusso contributivo dell'anno. Non attribuiscono un rendimento infrannuale ai nuovi versamenti.

## Rendimenti applicati e strategia Life-Cycle
Gli script utilizzano rendimenti medi netti distinti per fascia d'età:

| Età | Profilo di riferimento | Rendimento annuo netto assunto |
|---|---|---:|
| fino a 45 anni | azionario | 5,02% |
| 46–50 anni | bilanciato dinamico | 4,37% |
| 51–55 anni | bilanciato crescita | 3,09% |
| oltre 55 anni | bilanciato prudente | 2,32% |

I rendimenti inseriti nel codice sono trattati come già al netto dell'imposta sui rendimenti maturati durante l'accumulo. La tassazione annuale degli investimenti non viene quindi applicata una seconda volta nel simulatore. La ricostruzione delle serie storiche e il metodo Factor Drop sono descritti precedentemente.

Si tratta di rendimenti medi costanti per fascia d'età, non della simulazione di una sequenza futura di rendimenti annuali. Il modello non rappresenta la volatilità, il rischio di sequenza dei rendimenti, i cambiamenti dei costi futuri né l'incertezza dei mercati.

## Tassazione del montante nel modello
Il codice calcola un'aliquota sulla base dell'anzianità di partecipazione simulata: parte dal 15% e sottrae 0,3 punti percentuali per ogni anno oltre il quindicesimo, fino a una riduzione massima di 6 punti e a un'aliquota minima del 9%.

La base imponibile implementata è data dalla somma dei flussi contributivi contabilizzati, cioè TFR più contributo del lavoratore più contributo datoriale. I rendimenti sono considerati già tassati durante l'accumulo ed esclusi da questa tassazione finale.

Questa è la convenzione fiscale del codice, non una ricostruzione completa di ogni componente fiscalmente rilevante del montante. Per una stima fiscale più rigorosa sarebbe necessario distinguere, tra l'altro, TFR conferito, contributi dedotti, contributi non dedotti e rendimenti già assoggettati a imposta, oltre ad applicare le disposizioni vigenti al momento effettivo della prestazione. La tassazione finale riportata nei risultati va pertanto letta come stima secondo l'ipotesi del modello.

## Ripartizione capitale e rendita

Dopo la tassazione semplificata, il modello divide il montante netto in due quote uguali:

$$Capitale = Montante_{netto} \times 0{,}50$$

$$Quota_{rendita} = Montante_{netto} \times 0{,}50$$

La ripartizione 50% capitale e 50% rendita è l'ipotesi per ogni scenario. La disciplina della previdenza complementare consente l'erogazione in capitale fino al 50% del montante finale, fatte salve le eccezioni previste dalla legge.

## Conversione della quota in rendita
La quota destinata alla rendita è moltiplicata per un coefficiente espresso per mille, definito nello script in funzione dello scenario. Il risultato è la rendita annua iniziale; la rendita mensile riportata nei risultati è ottenuta dividendo l'importo annuo per dodici.

La simulazione proietta poi i pagamenti per un numero di anni determinato dall'ipotesi di aspettativa di vita definita nello script e applica una rivalutazione annua del 2%. Poiché il deflatore reale (tasso di sconto) adottato dal modello è anch'esso del 2%, i pagamenti reali risultano sostanzialmente costanti, salvo gli effetti dell'eventuale ultimo periodo frazionario.


# Risultati della simulazione — i quattro scenari

## Avvertenza sul perimetro

I risultati seguenti sono gli output dei quattro script. Sono risultati \*\*condizionati dalle ipotesi del codice\*\*; non costituisce una certificazione o una previsione garantita. La quota in capitale è fissata al 50% nel momento in cui si va in pensione.

## Indicatori principali

|Scenario|Carriera simulata|Ultima RAL nominale|TFS lordo|TFS netto stimato|Montante fondo lordo|Montante netto modellato|50% capitale|Rendita iniziale annua|Rendita iniziale mensile|
|-|-|-:|-:|-:|-:|-:|-:|-:|-:|
|1|18–61 anni (43 anni)|€ 81.142,86|€ 240.750,86|€ 170.907,49|€ 408.190,69|€ 391.054,19|€ 195.527,10|€ 6.873,28|€ 572,77|
|2|18–66 anni (48 anni)|€ 89.720,10|€ 297.152,96|€ 206.972,90|€ 497.975,89|€ 477.383,40|€ 238.691,70|€ 9.979,52|€ 831,63|
|3|25–61 anni (36 anni)|€ 70.494,48|€ 175.108,28|€ 128.008,51|€ 260.788,44|€ 247.942,46|€ 123.971,23|€ 4.357,90|€ 363,16|
|4|25–66 anni (41 anni)|€ 77.946,12|€ 220.509,59|€ 157.803,47|€ 327.389,31|€ 311.540,86|€ 155.770,43|€ 6.512,64|€ 542,72|



## Confronto del totale modellato durante la vita

Il codice somma i flussi netti di reddito durante la carriera alla liquidazione TFS oppure, nel secondo caso, al capitale e alle rendite (calcolate) del fondo pensione. \*\*I valori reali sono espressi in euro di potere d’acquisto attuale mediante il tasso di sconto del 2% annuo adottato nel modello.\*\*


|Scenario|Totale TFS nominale|Totale TFR + fondo nominale|Differenza nominale|Totale TFS reale|Totale TFR + fondo reale|Differenza reale|
|-|-:|-:|-:|-:|-:|-:|
|1|€ 1.573.266|€ 1.803.393|+€ 230.126,71|€ 951.588|€ 1.028.497|+€ 76.908,59|
|2|€ 1.872.435|€ 2.139.188|+€ 266.752,45|€ 1.066.043|€ 1.150.413|+€ 84.370,33|
|3|€ 1.197.549|€ 1.321.971|+€ 124.421,68|€ 788.487|€ 834.130|+€ 45.642,96|
|4|€ 1.461.039|€ 1.610.266|+€ 149.227,10|€ 905.347|€ 957.782|+€ 52.434,30|



## Stima del costo netto per lo Stato nei vari scenari

|Scenario|Costo netto TFS stimato|Costo netto TFR + contributo datore stimato|Differenza (TFR + fondo meno TFS)|
|-|-:|-:|-:|
|1|€ 170.907,49|€ 153.816,80|−€ 17.090,69|
|2|€ 206.972,90|€ 184.837,73|−€ 22.135,17|
|3|€ 128.008,51|€ 115.305,26|−€ 12.703,25|
|4|€ 157.803,47|€ 142.255,31|−€ 15.548,16|



Questa tabella misura la differenza diretta tra i soldi che lo Stato versa per il dipendente e le tasse che incassa da lui. Non è un bilancio economico generale dello Stato: per semplicità, il modello non calcola tutte le altre tasse indirette, l'impatto dell'inflazione futura sui conti pubblici o le ricadute sull'economia nazionale, ma si concentra sul costo finanziario diretto di ogni singola posizione lavorativa.



## Lettura corretta dei risultati



In tutti e quattro gli scenari analizzati, la chiave di lettura fondamentale risiede nei valori reali (ossia espressi in euro di oggi, depurati dall'inflazione). Da questa analisi emerge un quadro di reciproco vantaggio (win-win) tra il lavoratore e lo Stato:

* Per il lavoratore: in ciascuna simulazione, il percorso TFR + Fondo Pensione garantisce un capitale complessivo nettamente superiore rispetto al TFS tradizionale. Il militare incassa subito al pensionamento una somma "liquida" considerevole (il 50% di capitale) e ottiene in più un flusso costante di rendita mensile per tutta la vita integrativa.

* Per lo Stato (in qualità di datore di lavoro): a fronte di un beneficio maggiore per il dipendente, lo Stato ottiene contestualmente un risparmio netto di spesa per ogni posizione lavorativa rispetto all'onere del TFS.



Note: sebbene questo doppio vantaggio sia costante negli scenari ipotizzati, la portata effettiva del guadagno dipende dai presupposti fondamentali del modello:

* il mantenimento dei rendimenti finanziari netti ipotizzati per il Fondo Pensione;

* il versamento del contributo datoriale dell'1% della RAL;

* il mantenimento dell'attuale tassazione agevolata sulla previdenza complementare (aliquota 9–15%);

* la formula applicata per il calcolo del TFS e delle relative franchigie fiscali.



## Limiti degli scenari



- Vi è un aumento dello stipendio, pari al 2.03% annuo, già dal primo anno, periodo in cui il neo-militare è allievo e - nei fatti - potrebbe non ricevere una crescita salariale pari al tasso scelto.

- Negli scenari con pensionamento a 66 anni, si ipotizza che il lavoratore mantenga la qualifica massima e che la retribuzione (RAL) continui a rivalutarsi costantemente del +2,03% all'anno. _Nella realtà, nel periodo di ausiliaria per il personale militare segue una disciplina amministrativa basata sul differenziale tra la pensione percepita e lo stipendio del pari grado in servizio. Il modello non applica questo algoritmo ma approssima la fase finale della carriera ipotizzando la prosecuzione lineare dello stipendio.

- Gli script calcolano il TFS spettante, applicando la maggiorazione dei 6 scatti sul TFS (ex D.Lgs. 165/1997), la franchigia per anno di servizio e l'aliquota media di tassazione separata con formule standardizzate. \_Nella realtà l'importo esatto del TFS e la relativa tassazione separata dipendono dalla carriera effettiva, dalle singole voci accessorie della busta paga utili a pensione e dalle istruzioni operative dell'INPS applicabili al momento del collocamento a riposo.

- Gli scenari utilizzano rendimenti medi per fascia d’età, secondo il modello "life-strategy". \_Nella realtà i mercati finanziari sono soggetti a fluttuazioni (volatilità), rischio di sequenza dei rendimenti (ossia l'eventualità che un crollo dei mercati si verifichi proprio a ridosso del pensionamento, riducendo il montante accumulato) o eventuali variazioni future dei costi di gestione del fondo.



