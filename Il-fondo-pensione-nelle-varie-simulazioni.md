Per ogni combinazione di variabili (**età di arruolamento**, **anzianità**, **progressione di carriera**), il modello esegue due simulazioni parallele che si sviluppano lungo l'intera vita lavorativa del militare.

---

## 1. Scenari di Simulazione

### Scenario A: Regime TFS (Trattamento di Fine Servizio)
* **Dinamica lavorativa:** Il dipendente si arruola a una determinata età (es. 18 o 25 anni) e lavora fino al limite di età ordinamentale per il congedo pensionistico (simulato a 61 o 66 anni).
* **Liquidazione:** Al termine della carriera, il militare matura e percepisce il TFS, calcolato secondo le regole del regime pubblicistico (ancorato all'ultima retribuzione tabellare utile).

### Scenario B: Regime TFR + Previdenza Complementare (Fondo Perseo Sirio)
* **Dinamica lavorativa:** la medesima persona, con la stessa progressione stipendiale dello Scenario A, aderisce alla previdenza complementare dall'inizio della sua carriera.
* **Flussi di contribuzione:** l'accantonamento del TFR viene integralmente e annualmente riversato nel fondo pensione, insieme alla quota di contribuzione a carico del lavoratore e al contributo aggiuntivo a carico del datore di lavoro.
* **Liquidazione:** al momento del pensionamento, il montante finale accumulato viene liquidato secondo le regole della previdenza complementare.

---

## 2. Implementazione del Modello "Life Cycle" (Asset Allocation)

Nello Scenario B, il capitale non rimane investito in un comparto statico. Il modello recepisce fedelmente lo strumento automatico di gestione del rischio basato sull'età dell'aderente (**Life Cycle**).

Il portafoglio previdenziale viene ribilanciato automaticamente e integralmente (**100% della posizione**) secondo le seguenti fasce anagrafiche:

* **Dall'avvio dello scenario fino ai 45 anni:** `100% Comparto Azionario`
  * Massimizzazione della crescita del capitale sfruttando un orizzonte temporale di lungo termine.
* **Dai 46 anni ai 50 anni:** `100% Profilo Bilanciato Dinamico`
  * Esposizione bilanciata composta al **70% da azioni** e al **30% da obbligazioni**.
* **Dai 51 anni ai 55 anni:** `100% Profilo Bilanciato Crescita`
  * Modulazione del rischio paritetica, divisa al **50% in azioni** e al **50% in obbligazioni**.
* **Dai 56 anni fino al pensionamento (e oltre):** `100% Profilo Bilanciato Prudente`
  * Protezione del capitale accumulato in prossimità del congedo, strutturata al **30% in azioni** e al **70% in obbligazioni**.

---

## 3. Logica Fiscale e Trattamento dei Rendimenti (Fase di Accumulo)

In conformità con l'**articolo 17, comma 1, del Decreto Legislativo 5 dicembre 2005, n. 252**, i fondi pensione italiani subiscono un'imposta sostitutiva sui risultati netti di gestione maturati in ciascun periodo d'imposta.

Al fine di non sovrastimare la crescita finanziaria del fondo, i vettori dei rendimenti inseriti nel simulatore per i vari comparti sono espressi in **termini NETTI**. Il calcolo alla radice ha previsto l'abbattimento simultaneo di:

* **TER (Total Expenses Ratio):** specifico per il comparto di riferimento.
* **Imposta Sostitutiva del 20%:** applicata sul risultato di gestione. 
  > 💡 **Nota prudenziale:** Il modello tiene conto della riduzione dell'aliquota al **12,5%** per la quota di rendimento derivante da titoli di Stato (italiani o inclusi nella *white list*), che rappresentano la quasi totalità del sottocomparto obbligazionario del fondo.

Di conseguenza, la capitalizzazione composta del montante anno dopo anno avviene su dati già depurati da fisco e costi di gestione.

---

## 4. Fiscalità in uscita (Fase di erogazione) e IRPEF

Al momento del pensionamento, il montante finale accumulato nel Fondo Pensione viene disaggregato e tassato applicando il principio della **"separazione delle componenti"**:

### Componente rendimenti (già Tassati)
La quota di montante derivante dai guadagni finanziari maturati negli anni **non subisce alcuna tassazione** al momento del pensionamento, poiché l'imposta sostitutiva è già stata prelevata annualmente alla fonte durante la fase di accumulo.

### Componente contributiva (tassazione agevolata al 9%)
I flussi derivanti dai versamenti (`TFR` + `Quota Lavoratore` + `Quota Datore di lavoro`) vengono tassati con una ritenuta a titolo d'imposta. 
* La legge prevede un'aliquota del **15%** che si riduce dello **0,30% per ogni anno** di iscrizione successivo al quindicesimo.
* Il limite massimo di abbattimento è del **6%** (raggiungendo un'**aliquota minima del 9%**).

> 📌 **Ipotesi di modello:** In tutte le simulazioni elaborate nel progetto, il militare vanta un'anzianità nella previdenza complementare superiore a 30 anni. Al capitale versato viene pertanto applicata l'aliquota minima del **9%**.

### Il vantaggio fiscale della deduzione IRPEF
Il modello integra un modulo di calcolo per l'ottimizzazione fiscale annua. I versamenti periodici effettuati dal lavoratore (esclusi il TFR e il contributo del datore di lavoro) costituiscono un **onere deducibile** dal reddito complessivo ai fini IRPEF.

Il simulatore calcola annualmente il risparmio fiscale derivante dall'abbattimento dell'imponibile IRPEF del dipendente in base allo scaglione di appartenenza dello stipendio. Questo "recupero fiscale" rappresenta un **flusso finanziario positivo** che ottimizza il rendimento complessivo reale dell'opzione Previdenza Complementare rispetto al TFS.
