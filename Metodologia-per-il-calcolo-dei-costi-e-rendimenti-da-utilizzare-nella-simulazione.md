# Quale dati utilizzare (costi e rendimenti)?
Uno dei primi ostacoli, e dubbi, che ho dovuto affrontare per calcolare e supportare i dati sul rendimento del fondo pensione è stato la scelta di un benchmark adeguato per costi e rendimenti netti. Per ottenere simulazioni affidabili, era fondamentale basarsi su dati reali e concreti.

Nel valutare le opzioni, ho preso in considerazione due strade principali:
1. Fondi pensione aperti: la prima alternativa considerata.
* Vantaggi: offrono comparti azionari puri con rendimenti potenzialmente eccellenti.
* Svantaggi: presentano costi di gestione decisamente più elevati rispetto alle forme pensionistiche contrattuali.

2. Fondo pensione negoziale - **La scelta adottata**
Ho deciso di optare per i fondi di categoria (negoziali), e nello specifico per il Fondo Perseo Sirio (destinato ai dipendenti pubblici), utilizzandolo come mio benchmark di riferimento.
Le ragioni di questa scelta si basano su caratteristiche ben precise:
* Efficienza dei costi: grazie alla loro natura non lucrativa, questi fondi garantiscono costi di gestione estremamente contenuti.
* Composizione prudente: hanno un comparto azionario meno aggressivo rispetto ai fondi aperti.

Nota di contesto sui comparti esclusi: spesso in passato si è ipotizzato l'ingresso in questo fondo di categorie attualmente escluse dalla previdenza complementare (come militari, magistrati e professori universitari), ma tale transizione non si è mai concretizzata. Di conseguenza, utilizzo Perseo Sirio puramente come termine di paragone oggettivo, consapevole che non vi sia alcuna anomalia in questo approccio.

**Sono consapevole che questo benchmark porterà a stimare rendimenti inferiori rispetto a un fondo aperto. Tuttavia, ritengo che sia una scelta più oggettiva e prudente, sia sul fronte dei costi sia su quello dei rendimenti, garantendo simulazioni più in linea con la realtà del pubblico impiego.**

Naturalmente, qualora in futuro venisse istituito un fondo chiuso specifico per il personale ad oggi escluso (militari, magistrati, professori), caratterizzato da una componente azionaria più aggressiva, ben venga: a fronte di una maggiore volatilità si otterranno rendimenti più alti a beneficio degli aderenti. Per il momento, preferisco mantenere un profilo di calcolo cautelativo.

## Calcolo e definizione dei costi di gestione dei fondi
È stata effettuata un'analisi quantitativa dei costi storici e delle performance del Fondo Pensione Negoziale Perseo Sirio. I dati sono stati estratti dalla Nota Informativa ufficiale (Parte II - Informazioni Integrative) [depositata presso la COVIP](https://www.fondoperseosirio.it/wp-content/uploads/2026/03/Nota-informativa_Parte-2_Informazioni-Integrative.pdf).
L'obiettivo iniziale, quindi, è stato individuare i costi di gestione dei vari comparti del fondo negoziale.

Ai fini del progetto, **il Comparto Garantito è stato escluso dall'analisi**. La scelta è motivata dal fatto che tale linea è riservata a soggetti con bassissima propensione al rischio o già in pensione. Lo scenario simulato si concentra invece sui due comparti finanziari puri:Comparto Azionario e Comparto Obbligazionario.
Il fondo Perseo Sirio permette inoltre all'aderente di optare per tre profili d'investimento multi-comparto, costituiti da una combinazione guidata (un "mix") delle due linee principali:
* Profilo Bilanciato Prudente: allocazione al 70% nel Comparto Obbligazionario e al 30% nel Comparto Azionario.
* Profilo Bilanciato Crescita: allocazione al 50% nel Comparto Obbligazionario e al 50% nel Comparto Azionario.
* Profilo Bilanciato Dinamico: allocazione al 30% nel Comparto Obbligazionario e al 70% nel Comparto Azionario.

Per simulare un comportamento d'investimento realistico ed efficiente lungo l'intera vita lavorativa dell'aderente, il progetto implementa lo strumento di switch automatico "Life Cycle" previsto dal fondo. 
**L'allocazione tattica del portafoglio varia in base all'età anagrafica** secondo la seguente progressione: * dall'avvio dello scenario (età 18 o 25 anni) fino ai 45 anni: allocazione al 100% nel profilo Azionario.
* Dai 46 ai 50 anni: transizione automatica al profilo Bilanciato Dinamico.
* Dai 51 ai 55 anni: transizione automatica al profilo Bilanciato Crescita.
* Dai 56 anni fino al pensionamento: allocazione nel profilo Bilanciato Prudente.

L'Indicatore Sintetico dei Costi (ISC) standard non sempre cattura la totalità degli oneri storici effettivamente gravanti sul patrimonio dei singoli comparti. Per questa ragione, **il modello adotta il TER** (Total Expenses Ratio) come indicatore definitivo del costo medio annuo del fondo. La procedura di calcolo inserita nel file "Rendimenti_e_Costi.csv" si articola nelle seguenti fasi:
1. Raccolta dei dati storici: estrazione dei TER consuntivati per i singoli comparti puri (Azionario e Obbligazionario) relativi al triennio 2023-2025.
2. Calcolo della media triennale: computo della media aritmetica semplice dei TER 2023-2025 per ciascuno dei due comparti base, ottenendo il costo medio annuo atteso.
3. Ponderazione per i profili Bilanciati: il TER dei profili Bilanciati (Prudente, Crescita, Dinamico) non è un dato fisso in nota integrativa, ma deriva dalla combinazione dei comparti sottostanti. È stato pertanto calcolato applicando una media ponderata in base ai rispettivi pesi di allocazione. Formula applicata per i profili misti: _TER Profilo misto = (TER AnnoX Obbligazionario*PesoObbligazionario) + (Ter AnnoX Azionario*PesoAzionario)_.

Grazie a questa architettura di calcolo, la simulazione è in grado di applicare a ogni anno della vita lavorativa dell'aderente l'esatto livello di costo medio del fondo, riflettendo fedelmente i progressivi automatismi del ciclo di vita previdenziale.

## Metodologia di acquisizione dei rendimenti storici
La ricostruzione del rendimento storico per i comparti Azionario e Obbligazionario del Fondo Perseo Sirio presenta una complessità intrinseca: entrambi i comparti sono stati avviati il 01/12/2023, offrendo uno storico reale estremamente ridotto (2024-2025).  Al fine di effettuare una simulazione di lungo periodo (estesa dal 2012 al 2025) necessaria per il confronto con il TFS, si è proceduto alla ricostruzione sintetica dei rendimenti. La metodologia applicata prevede l'acquisizione dei benchmark dichiarati dal fondo e la loro successiva normalizzazione per riflettere l'efficienza reale del comparto.
Composizione dei Benchmark Teorici

I rendimenti teorici lordi dei comparti sono stati calcolati applicando i pesi percentuali delle attività definiti nella Nota Informativa:
COMPARTO AZIONARIO:
* 70% [MSCI World 100% Hedged to EUR Net TR €](https://www.msci.com/documents/10199/255599/msci-world-100-hedged-to-eur-index-net.pdf)
* 30% [MSCI World Net TR €](https://www.msci.com/documents/10199/255599/msci-world-screened-index-eur-net.pdf)

COMPARTO OBBLIGAZIONARIO:
* 35% Ice BofA Pan-Europe Govt TR € hdg
* 25% Ice BofA US treasury TR € hdg
* 10% Ice BofA 1-10y Global infl lkd Govt ex.JAP TR € unhdg
* 30% Ice BofA Global Corporate TR € hdg

I dati storici di questi indici sono stati acquisiti per l'orizzonte temporale 2012-2025

### 1. Impatto fiscale e costi di gestione
Il calcolo puramente matematico basato sulla media ponderata dei benchmark genera rendimenti storici sensibilmente più elevati rispetto alla reale capacità di rendimento del portafoglio di Perseo Sirio. Questa discrepanza è dovuta a 3 fattori:
* Impatto Fiscale: i fondi pensione italiani subiscono un'imposta sostitutiva fino al 20% sui risultati netti di gestione maturati ogni anno, mentre i benchmark d'area sono calcolati al lordo di questa imposta.
* Costi di Gestione (TER): il benchmark teorico viaggia a "costo zero", mentre il patrimonio del comparto viene decurtato annualmente delle commissioni di gestione ed incentivo e degli oneri amministrativi (pari alla media del TER calcolata nel modello).
* Frizione da Liquidità (Cash Drag): il fondo mantiene stabilmente quote di liquidità di riserva per far fronte a riscatti e anticipazioni, che riducono la reattività del portafoglio nelle fasi di mercato rialzista.

### 2. Criterio di normalizzazione: applicazione del Factor Drop

Per garantire la robustezza metodologica del modello e non sovrastimare la previdenza complementare nel confronto con il TFS, non è stato utilizzato un rendimento flat ipotetico (es. 5%). Si è scelto invece di applicare un Coefficiente di normalizzazione fiscale e di gestione (Factor Drop) su base annua, calcolato direttamente sulla base dello scostamento reale osservato nel biennio di sovrapposizione 2024-2025 tra il rendimento del portafoglio reale e il rendimento del benchmark sintetico.
Rendimento effettivo annuo = (Rendimento benchmark podnerato - TER medio) * (1-Imposta sostituitiva del 20%) 

In aggiunta, per correggere il tracking error puro derivante dalla frizione della gestione attiva e della liquidità, è stato applicato un ulteriore abbattimento prudenziale del 3,5% annuo per il comparto Azionario e dello 0,6% annuo per il comparto Obbligazionario, allineando la serie storica ricostruita (2012-2023) alle metriche di performance reali pubblicate dal fondo negli anni 2023-2025.

## Il comparto obbligazionario

Il Comparto Obbligazionario presenta una composizione strategica multifattoriale. A causa della mancanza di una serie storica ufficiale antecedente al 01/12/2023, i rendimenti storici (periodo 2012-2023) sono stati interamente ricostruiti tramite una combinazione di indici di mercato equivalenti e strumenti ETF proxy regolati per i costi di gestione.

Per ovviare alla limitata disponibilità dei dati dei benchmark ufficiali Ice BofA, la serie storica è stata sintetizzata utilizzando le seguenti metriche di corrispondenza e regole di calcolo:
1. Quota Core Europe (35% del portafoglio):
* Periodo 2012-2017: Utilizzato il rendimento dell'indice Bloomberg Euro Treasury 50bn Bond.
* Periodo 2018-2025: Utilizzato il rendimento dell'Amundi Core Euro Government Bond UCITS ETF Acc (ISIN: LU1437018598). Al fine di lordizzare il rendimento del fondo d'investimento e renderlo omogeneo a un indice puro, è stato reintegrato lo 0.09% relativo alle spese correnti (Ongoing Charges).

2. Quota US Treasury (25% del portafoglio):
* Periodo 2013-2025: Utilizzato l'indice ICE US Treasury 1-3 Year Bond hedged to EUR per riflettere la componente governativa americana a breve termine con copertura del rischio di cambio.

3. Quota Global Inflation-Linked (10% del portafoglio):
* Periodo 2013-2025: Utilizzato l'indice Bloomberg Wld Govt Infl Lkd TR EUR quale proxy della componente globale legata all'inflazione espressa in Euro.

4. Quota Global Corporate (30% del portafoglio):
* Periodo 2013-2025: Utilizzato l'indice Bloomberg Global Aggregate Corporate (EUR Hedged) per mappare il debito societario investment grade con copertura del rischio di cambio.

Il rendimento teorico lordo annuo del comparto è calcolato mediante la media ponderata dei vettori sopra elencati.

### Analisi degli scostamenti (2024-2025) e Factor Drop
Il confronto nel biennio di operatività reale del comparto evidenzia un disallineamento temporale generato dalle dinamiche di gestione attiva, dalle tempistiche di pricing dei titoli e dai costi interni:
* Anno 2024: Rendimento Teorico 4.04% vs Rendimento Reale Perseo Sirio 1.84% (Scostamento: +2.20%)
* Anno 2025: Rendimento Teorico 1.15% vs Rendimento Reale Perseo Sirio 2.17% (Scostamento: -1.02%)

Nonostante la sfasatura annuale legata alla reattività del portafoglio reale rispetto agli indici spot, la performance media del periodo si attesta al 2.59% per il modello teorico e al 2.00% per il fondo reale.
Al fine di sterilizzare questo ottimismo da benchmark (pari a uno scostamento strutturale medio dello 0.59% annuo) causato da frizioni (vds. capitolo precedente), la serie storica ricostruita per il comparto Obbligazionario (2012-2023) viene rettificata applicando un Factor Drop prudenziale sottrattivo fisso dello 0.60% annuo.

_Rendimento obbligazionario "normalizzato" = Rendimento teorico ponderato*(1-Imposta sostituitiva del 20%)-0.60%_

Questo valore non è un parametro arbitrario, ma rappresenta la somma algebrica di tre componenti di attrito reale del mercato previdenziale italiano  (costi di gestione e Frizione da liquidità)
Questa correzione assicura la perfetta coerenza statistica della simulazione di lungo periodo, ancorando la performance sintetica passata ai risultati reali dimostrati dal fondo nel suo biennio di operatività.

## Generazione dei Profili Bilanciati ("Mix") e Rendimenti Medi di Scenario
Una volta ottenute le serie storiche normalizzate e depurate dall'ottimismo da benchmark per i due comparti puri (Azionario e Obbligazionario), si è proceduto alla ricomposizione geometrica dei tre profili d'investimento misti previsti dal fondo.

Calcolo dei rendimenti sintetici dei profili "mix"
Per ogni anno della serie storica (dal 2013 al 2025), il rendimento di ciascun profilo bilanciato è stato calcolato applicando i pesi di allocazione definiti precedentemente. Questo approccio garantisce che i profili misti ereditino automaticamente la corretta capitalizzazione degli impatti fiscali, dei costi di gestione (TER) e delle frizioni di mercato precedentemente integrati nei comparti base.
**Quindi è stata calcolata la media aritmetica dei rendimenti nel periodo 2013-2025 per tutte e 5 le opzioni di investimento. Questi tassi di rendimento medio rappresentano i parametri fondamentali di input del simulatore.** Essi verranno utilizzati all'interno dei vari scenari del progetto (es. scenari a 18 o 25 anni di anzianità di avvio) per calcolare la proiezione del montante finale della previdenza complementare e confrontarlo in modo equo e scientifico con la liquidazione del TFS.

## La fase della rendita
Quando un iscritto alla previdenza complementare richiede la trasformazione del montante in rendita, la compagnia assicuratrice calcola la rata annua applicando questa formula reale:
rendita annua = montante_netto * (coefficiente_di_conversione / 1000)

Per rendere il codice realistico vengono utilizzati 3 parametri standard di mercato estratti dal Fondo Perseo Sirio:
1. **tasso annuo di capitalizzazione** (tasso tecnico): 0%. Il capitale residuo in fase di erogazione non genera rendimenti in base al comparto scelto dal lavoratore.
2. La gestione separata: una volta che il lavoratore va in pensione, il capitale viene investito nella Gestione Separata UnipolSai "FONDICOLL". Dal 2015 al 2024 la gestione ha registrato un rendimento lordo medio del 3,38%, soggetto a una commissione annua di gestione dello 0,90%. Il rendimento netto sarebbe del 2,48%, ma per mantenere un approccio estremamente prudenziale di lungo periodo , nel codice utilizzeremo un tasso di rivalutazione netto della rendita pari al **2,00%**
3.**Coefficienti di conversione e costi di caricamento**: i costi di caricamento amministrativi del fondo Perseo Sirio sono pari all'1,30% ma, nel prospetto informativo questi sono già inclusi implicitamente all'interno dei coefficienti di trasformazione:
   - 61 anni: tasso di conversione annuo: **3,515255%**
   - 66 anni: tasso di conversione annuo: **4,180925%**