Qui vado a documentare le fonti, la struttura dei dati e i criteri metodologici utilizzati per modellare la serie storica retributiva del comparto, dalle fasi di arruolamento fino al regime di carriera.

# Fonte dei dati
La base dati del progetto è stata strutturata estraendo e normalizzando le informazioni provenienti dalle tabelle ufficiali ARAN (Agenzia per la Rappresentanza Negoziale delle Pubbliche Amministrazioni) e dai decreti di rinnovo dei CCNL del comparto "Sicurezza e Difesa" reperibili sui canali istituzionali.
Il modello retributivo include e isola tre componenti fondamentali:
* Stipendio Tabellare: La paga base fissata dai contratti collettivi nazionali.
* IIS Conglobata (Indennità Integrativa Speciale): storicamente nata come "indennità di contingenza" per adeguare i salari al costo della vita (meccanismo della scala mobile), è stata progressivamente "conglobata" (unificata) all'interno dello stipendio tabellare, perdendo la natura di voce separata ma costituendo parte integrante del lordo fisso. 
* Assegno Funzionale: è un'indennità economica fissa e continuativa legata esclusivamente all'anzianità di servizio e al merito, introdotta per valorizzare la permanenza nel ruolo al raggiungimento di determinati scaglioni di anni di servizio (es. 17, 27 e 32 anni), senza che ciò comporti un cambio di grado o qualifica.

# Struttura della carriera e rivalutazione dello stipendio
## La progressione di carriera iniziale
Il modello assume come parametro di riferimento economico a regime la retribuzione della figura del **Maresciallo**, economicamente equiparata all'"Area dei Funzionari" delle Agenzie Fiscali (Comparto Funzioni Centrali).

Tuttavia, l'accesso a questo quadro retributivo prevede un'iniziale progressione di carriera non lineare, strutturata secondo i seguenti scaglioni temporali dall'arruolamento:
* Mesi 0 – 6: status giuridico ed economico di "Allievo" (trattamento giornaliero parametrato).
* Mesi 6 – 24: grado di "Finanziere" (finestra di transizione di 18 mesi).
* Dal 24° mese in poi: ingresso nella progressione di carriera "lineare" standard.
Tutti i dettagli storici ed evolutivi di questa dinamica sono consultabili nel dataset dedicato Progressione_carriera.csv.

## Lo stipendio
Così come descritto sopra, sono previsti 3 "gradi" prima di iniziare col grado di "Maresciallo" (solo quest'ultimo equiparabile all'Area Funzionari delle Agenzie Fiscali, in termini di stipendio, responsabilità e indennità): **Allievo**, **Finanziere **(per la finestra di 18 mesi) e **Maresciallo **(a regime).

Per ciascun ruolo viene determinato l'Imponibile IRPEF (ovvero l'importo "lordo fiscale") sottraendo dal lordo tabellare le ritenute previdenziali e assistenziali fisse. L'applicazione delle aliquote IRPEF e delle detrazioni fiscali viene demandata esclusivamente ai moduli di simulazione

| Ruolo / Grado | Periodo di Riferimento | Retribuzione Lorda Mensile | Ritenute Previdenziali Totali | Imponibile IRPEF (Lordo Fiscale) |
| :--- | :--- | :---: | :---: | :---: |
| **Allievo** | Mesi 0 – 6 | € 1.268,95 (base 30gg) | € 111,67 | € 1.157,28 |
| **Finanziere** | Mesi 6 – 24 (18 mesi) | € 1.714,80 | € 172,55 | € 1.542,25 |
| **Maresciallo** | Regime (Dal 24° mese) | € 2.032,39 | € 218,05 | € 1.814,34 |

### Dettaglio voci per ogni Grado
**L'Allievo**
La retribuzione dell'Allievo non è espressa su base mensile ma viene calcolata su paga giornaliera, la quale è parametrata al 74% dello stipendio mensile del Finanziere diviso per 30. Gli allievi non subiscono le detrazioni minori, ma sono soggetti alla sola ritenuta INPDAP.
* Paga Giornaliera: (€ 1.714,80 / 30) * 74% = € 42,30
* Retribuzione Mensile Convenzionale (base 30gg): € 1.268,95
Ritenute applicate:
* Ritenuta INPDAP (8,80%): € 111,67
* Imponibile IRPEF risultante: **€ 1.157,28**

**Finanziere** (18 mesi)
Preso come riferimento il valore tabellare stabilito, l'imponibile fiscale viene decurtato delle quattro ritenute previdenziali e assistenziali standard:
* Retribuzione Lorda Mensile: € 1.714,80
Ritenute applicate:
* INPS: € 120,25
* Fondo Credito: € 4,78
* Opera di Previdenza: € 23,76
* Fondo Previdenza: € 23,76
* Totale detrazioni: € 172,55
* Imponibile IRPEF risultante: **€ 1.542,25**

**Maresciallo** (Fase a Regime)
Rappresenta il target finale della progressione iniziale, per poi proseguire per la progressione di carriera definita nel file progressione_carriera.csv. Il calcolo dell'imponibile segue la medesima struttura del Finanziere, applicata ai parametri retribuitivi del grado:
* Retribuzione Lorda Mensile: € 2.032,39
Ritenute applicate:
* INPS: € 151,95
* Fondo Credito: € 6,04
* Opera di Previdenza: € 30,03
* Fondo Previdenza: € 30,03
* Totale detrazioni: € 218,05
* Imponibile IRPEF risultante: **€ 1.814,34**

Nelle simulazioni verrà utilizzata la retribuzione lorda annua e la retribuzione netta annua al fine di evidenziare l'impatto della contribuzione al fondo pensione da parte del dipendente (al fine di ricevere il "match contributivo" da parte del datore di lavoro, l'1% della RAL)


# Metodo di calcolo per la rivalutazione dello stipendio
Per la determinazione della crescita media annua della retribuzione è stato applicato il modello del Tasso annuo di crescita composto (CAGR). Questo approccio consente di isolare e neutralizzare le irregolarità temporali dei rinnovi contrattuali intermedi. L'incremento retributivo complessivo viene così tradotto in un tasso di crescita geometrico costante, parametrizzato sull'esatto numero di giorni intercorsi tra la data iniziale e quella finale del periodo analizzato (fissata al 01/01/2024, data dell'ultimo aggiornamento disponibile del CCNL).

## La rivalutazione del c.d. "assegno funzionale"
A differenza dello stipendio tabellare, l'analisi storica dell'"Assegno Funzionale" (_guarda assegno_funzionale.csv_) evidenzia dinamiche profondamente differenti, caratterizzate da una totale assenza di rivalutazione nel lungo periodo:
1. la reale progressione economica di questa indennità si è concentrata esclusivamente nel quinquennio 2001-2005, per poi arrestarsi definitivamente a partire dal 2008.
2. con la riorganizzazione del 2008, l'Amministrazione ha ridefinito sia i requisiti temporali d'accesso (ridotti e fissati a 17, 27 e 32 anni di servizio) sia i relativi importi, congelandoli di fatto ai valori massimi espressi nel 2005.
3. da quel momento (vedi punto 2), per oltre 16 anni, le cifre nominali sono rimaste totalmente statiche (registrando in alcuni passaggi persino una microscopica flessione nominale). Questa totale assenza di indicizzazione si traduce, all'interno delle simulazioni, in una progressiva e severa perdita del potere d'acquisto reale a causa dell'effetto erosivo dell'inflazione.

A tal fine, nella simulazione, tale indennità non vedrà rivalutazioni.
