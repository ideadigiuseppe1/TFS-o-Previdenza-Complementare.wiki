Questo progetto nasce da una domanda molto semplice:
_A parità di carriera lavorativa, sarebbe economicamente più conveniente per il lavoratore rimanere nel sistema TFS oppure disporre di un sistema TFR associato alla previdenza complementare?_

La domanda, apparentemente semplice, richiede in realtà di mettere insieme aspetti previdenziali, retributivi, fiscali e finanziari. Il progetto cerca quindi di costruire un modello quantitativo che permetta di confrontare i due sistemi mantenendo il più possibile identiche le condizioni di partenza.

L'obiettivo non è dimostrare a priori che una delle due alternative sia migliore. L'obiettivo è costruire un modello trasparente, modificabile e riproducibile, nel quale il risultato dipenda dalle ipotesi inserite.

## Il problema
Il trattamento di fine servizio (TFS) rappresenta una componente importante della remunerazione differita per il personale che rimane assoggettato al relativo regime.

**La previdenza complementare segue invece una logica differente.**

In un ipotetico sistema basato su TFR + previdenza complementare, le somme destinate al TFR possono essere utilizzate per costruire progressivamente un capitale previdenziale, al quale possono aggiungersi i contributi del lavoratore e del datore di lavoro.

La differenza fondamentale tra i due sistemi è quindi anche una differenza di meccanismo di accumulazione:
* il TFS è determinato principalmente sulla base della retribuzione utile e dell'anzianità maturata (sistema in vigore al 2026);
* il TFR viene accantonato progressivamente;
* la previdenza complementare investe nel tempo il capitale accumulato;
* il risultato finale dipende quindi anche dalla durata dell'investimento, dai rendimenti, dai costi e dalla fiscalità.

Il progetto nasce dall'esigenza di quantificare questa differenza.

## Una simulazione, non una previsione
Il modello non cerca di prevedere quale sarà il rendimento effettivo dei mercati finanziari nei prossimi decenni.
Allo stesso modo, non pretende di stabilire che la previdenza complementare sia universalmente più conveniente del TFS.

Come detto, il modello risponde invece ad una domanda più circoscritta:
_**Che cosa sarebbe accaduto, secondo determinate ipotesi** retributive, finanziarie e fiscali, **se la stessa carriera fosse stata svolta alternativamente nel regime TFS oppure nel regime TFR + previdenza complementare?**_

Per questo motivo tutte le principali ipotesi vengono esplicitate e il codice Python utilizzato per le simulazioni viene reso disponibile nel repository.

In questo modo è possibile modificare i parametri e verificare come cambiano i risultati.

## La struttura del progetto
Il progetto ricostruisce una carriera lavorativa nella Guardia di Finanza e utilizza tale ricostruzione per confrontare due modalità di trattamento previdenziale di fine servizio: il Trattamento di Fine Servizio (TFS) e il Trattamento di Fine Rapporto (TFR) destinato alla previdenza complementare.

Il modello è articolato in quattro scenari lavorativi, individuati combinando due possibili età di ingresso in carriera e due possibili età di pensionamento. La carriera di riferimento e le regole di calcolo sono mantenute, per quanto possibile, omogenee: cambiano le durate del servizio e, di conseguenza, i flussi retributivi e previdenziali maturati.
Questi sono gli scenari:
1. Età di ingresso: 18 - Età di pensionamento: 61 anni;
2. Età di ingresso: 18 - Età di pensionamento: 66 anni;
3. Età di ingresso: 25 - Età di pensionamento: 61 anni;
4. Età di ingresso: 25 - Età di pensionamento: 66 anni.

Nei casi di pensionamento a 66 anni, il modello considera anche il periodo di cinque anni di ausiliaria previsto dallo scenario. Le modalità con cui tale periodo incide sulla retribuzione e sul trattamento previdenziale sono specificate nelle sezioni metodologiche dedicate.

I quattro scenari non rappresentano quattro carriere differenti per struttura, ma quattro applicazioni dello stesso impianto di calcolo a diverse combinazioni di età di ingresso e pensionamento. All'interno di ogni scenario vengono confrontati il risultato del percorso TFS e quello del percorso TFR più previdenza complementare.

## Ricostruzione della carriera e della retribuzione
### La carriera di riferimento
Per rendere la simulazione concreta e basata su parametri retributivi identificabili, il progetto assume come riferimento una carriera nella Guardia di Finanza degli Ispettori (marescialli).
**La scelta è motivata dalla disponibilità di informazioni** relative a gradi, anzianità, stipendio e componenti accessorie della retribuzione. L'obiettivo non è rappresentare indistintamente ogni carriera del comparto Difesa e Sicurezza, ma costruire un caso di studio documentabile, coerente e replicabile.
La simulazione ricostruisce le tappe della carriera, i periodi di permanenza nei diversi gradi e i relativi cambiamenti retributivi sulla base dell'ordinamento assunto come riferimento, aggiornato al 2026.

### Due componenti della crescita retributiva
La retribuzione non viene considerata costante nel tempo. Il modello tiene conto di due componenti distinte:

1. Progressione di carriera: il passaggio da un grado al successivo modifica la retribuzione e le indennità (c.d. "assegno funzionale").
2. Crescita retributiva nel tempo: a parità di posizione di riferimento, la retribuzione viene rivalutata utilizzando un incremento annuo del 2,03%.

Il valore del 2,03% ( "[vds. "Rivalutazione stipendio.csv"](https://github.com/ideadigiuseppe1/TFS-o-Previdenza-Complementare/blob/main/dati/Rivalutazione%20stipendio.csv)") è assunto come parametro di crescita salariale stimato a partire dalla ricostruzione storica adottata nel progetto. Non costituisce una previsione certa dei futuri rinnovi contrattuali: è un'ipotesi necessaria per proiettare nel tempo la retribuzione e valutare come essa influenzi le prestazioni previdenziali.

La retribuzione annua lorda (RAL) così ricostruita costituisce una delle variabili centrali del modello, perché influenza sia i flussi retributivi sia i versamenti e le prestazioni previdenziali.

I criteri utilizzati per individuare la retribuzione, le indennità considerate e l'incremento annuo sono descritti nella pagina dedicata ai parametri retributivi.

## Il TFR e la previdenza complementare
Il modello attualmente implementato ricostruisce l'accumulo previdenziale di un lavoratore che destina il TFR alla previdenza complementare e versa l'1% del suo stipendio al fondo di previdenza complementare durante la carriera.

Il calcolo include:
* la ricostruzione della retribuzione annua lorda lungo la carriera;
* il calcolo del TFR maturato e destinato alla previdenza complementare, secondo le formule adottate;
* il versamento di un contributo del lavoratore pari all'1% della RAL;
* il contributo datoriale pari all'1% della RAL;
* l'investimento delle somme accumulate secondo la _strategia Life-Cycle_ (viene spiegata nel dettaglio in seguito);
* l'applicazione delle ipotesi di rendimento, costi e fiscalità;
* la determinazione del montante al pensionamento;
* la ripartizione ipotizzata del montante tra capitale e rendita periodica.

Il contributo datoriale dell'1% è un'ipotesi adottata per costruire il caso di studio e non implica che il personale considerato disponga già di un fondo di categoria operativo che riconosca tale versamento.

### La fase di pensionamento
Al termine della carriera, il modello stima il montante accumulato e ipotizza che il 60% venga liquidato in capitale e il restante 40% venga convertito in una rendita periodica aggiuntiva alla pensione ordinaria.

Il capitale e la rendita sono componenti differenti del risultato economico: il primo è una somma disponibile al momento del pensionamento, mentre la seconda consiste in pagamenti distribuiti nel tempo. Per questo motivo, il confronto tra le due componenti richiede di esplicitare le ipotesi relative alla durata della rendita e al valore attuale dei pagamenti futuri.

### Il confronto con il TFS
Il TFS rappresenta il termine di confronto previdenziale che il progetto intende utilizzare per valutare i risultati del percorso TFR e previdenza complementare.

Tuttavia, il calcolo del TFS non fa parte dei risultati attualmente prodotti dal modello descritto in questa pagina. Per effettuare un confronto quantitativo completo sarà necessario definire e implementare separatamente il relativo procedimento di calcolo, documentando le regole normative, la base retributiva utile, gli anni di servizio, la tassazione e i tempi di liquidazione.

Fino a quando tale parte non sarà implementata e verificata, i risultati del progetto dovranno essere interpretati come una simulazione del percorso TFR e previdenza complementare, non come una dimostrazione quantitativa della sua convenienza rispetto al TFS.