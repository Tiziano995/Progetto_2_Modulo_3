Progetto 2 - Regressione Multi-Target su Linnerud
Questo progetto e stato sviluppato per il Progetto 2 del Modulo 3 "M3 Machine Learning (Master in Python, AI & Machine Learning)" del corso Epicode. L'obiettivo principale e confrontare modelli di regressione riducendo un problema Multi-Target a due versioni Single-Target: una tramite PCA sui target e una tramite selezione manuale del target Waist.

==================================================================================================================================
Scenario del progetto
==================================================================================================================================
Il dataset utilizzato e Linnerud, un dataset classico di machine learning con 20 campioni, 3 feature numeriche e 3 target numerici.
I target originali (Weight, Waist, Pulse) vengono trasformati in due scenari distinti per consentire un confronto diretto tra modelli di regressione.

==================================================================================================================================
Struttura del progetto
==================================================================================================================================
PROGETTO_2_MODULO_3
    ├── Progetto_2_Modulo_3.ipynb   # Notebook principale del progetto
    └── README.md                   # Documentazione del progetto

==================================================================================================================================
Schema dei dati
==================================================================================================================================
Feature del dataset Linnerud (X):

Chins
Situps
Jumps

Target originali (Y):

Weight
Waist
Pulse

==================================================================================================================================
Descrizione dettagliata delle sezioni
==================================================================================================================================

## Sezione 1: Data Exploration & Preprocessing
Obiettivo didattico: analizzare il dataset e preparare feature e target per il training.

Passaggi eseguiti:

Caricamento del dataset Linnerud con sklearn
Creazione di DataFrame Pandas per X e Y
Analisi descrittiva iniziale con df.describe()
Standardizzazione delle feature X con StandardScaler
Standardizzazione dei target Y con StandardScaler
Verifica esplicita: media circa 0 e deviazione standard circa 1 per X

Risultato: dati standardizzati e pronti per la fase di target engineering.

==================================================================================================================================
## Sezione 2: Target Engineering
Obiettivo: ridurre il problema Multi-Target in due problemi Single-Target confrontabili.
==================================================================================================================================

Scenario A - PCA (target composto):

Applicazione PCA(n_components=1) alla matrice Y standardizzata
Utilizzo della prima componente principale (PC1) come target composto
Varianza spiegata da PC1 sui target: circa 0.7014

Scenario B - Selezione manuale:

Selezione del target Waist standardizzato come target rappresentativo

Risultato: due target ridotti (PCA e Manual_Waist) pronti per il training.

==================================================================================================================================
## Sezione 3: Addestramento e Valutazione
Obiettivo: confrontare piu modelli sugli stessi dati e sugli stessi due scenari di target.
==================================================================================================================================

Modelli utilizzati:

LinearRegression
Ridge (alpha = 1.0)
Lasso (alpha = 0.1)

Per ogni modello vengono calcolate:

Mean Squared Error (MSE)
R2 Score

Risultati principali (training su tutto il dataset):

Linear
PCA target      -> MSE: 1.2689, R2: 0.3970
Manual (Waist)  -> MSE: 0.4522, R2: 0.5478

Ridge
PCA target      -> MSE: 1.2759, R2: 0.3936
Manual (Waist)  -> MSE: 0.4567, R2: 0.5433

Lasso
PCA target      -> MSE: 1.3324, R2: 0.3668
Manual (Waist)  -> MSE: 0.5157, R2: 0.4843

Risultato: nello scenario manuale (Waist), il modello Linear ottiene il miglior R2.

==================================================================================================================================
## Sezione 4: Analisi e Visualizzazione
Obiettivo: visualizzare in 2D la relazione tra feature ridotte e target composto.
==================================================================================================================================

Passaggi eseguiti:

PCA sulle feature standardizzate con n_components=2
Uso di PC1 delle feature come asse X
Uso del target PCA (n_components=1 sui target) come asse Y
Ri-addestramento di Linear, Ridge, Lasso sulla sola PC1 delle feature
Tracciamento delle tre rette di regressione con R2 in legenda

R2 nel grafico finale (PC1 feature -> target PCA):

Linear: 0.229
Ridge:  0.228
Lasso:  0.226

Risultato: i tre modelli mostrano performance simili nella proiezione 1D su PC1.

==================================================================================================================================
Guida all'esecuzione
==================================================================================================================================
1. Requisiti di Sistema
Python 3.10+
Jupyter Notebook o VS Code con estensione Jupyter

2. Installazione dipendenze
Utilizzare la seguente stringa in PowerShell o nel virtual environment:
pip install numpy pandas matplotlib scikit-learn jupyter

3. Avvio notebook
jupyter notebook

Aprire:
Progetto_2_Modulo_3.ipynb

Eseguire le celle in ordine sequenziale dall'alto verso il basso.

==================================================================================================================================
Risultati ottenuti
Sezione                                |              Output                                  |              Dettaglio
1                                      |        Data exploration                              |              Statistiche descrittive + standardizzazione
2                                      |        Target engineering                            |              PCA target (PC1) + target manuale Waist
3                                      |        Regressione comparativa                       |              MSE e R2 per Linear, Ridge, Lasso su 2 scenari
4                                      |        Visualizzazione finale                        |              Scatter + rette su PC1 con R2 in legenda
==================================================================================================================================

Note tecniche
La standardizzazione e fondamentale per confrontare correttamente feature e target su scale diverse
La valutazione e svolta sul training set completo, quindi i punteggi non rappresentano generalizzazione out-of-sample
La PCA sui target comprime l'informazione dei 3 target in una sola variabile continua
Il confronto manuale con Waist permette una baseline interpretabile

Tecnologie utilizzate
Tecnologia               |           Utilizzo

NumPy                    | Calcolo numerico
Pandas                   | Esplorazione e gestione dati
Matplotlib               | Visualizzazione grafici
Scikit-learn             | Dataset, scaling, PCA, regressione, metriche
Jupyter Notebook         | Sviluppo e presentazione del progetto

==================================================================================================================================

Progetto svolto da: Tiziano Russo
Corso: M3 Machine Learning (Master in Python, AI & Machine Learning)
