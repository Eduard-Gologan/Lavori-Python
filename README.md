# Esercizi di analisi dati e statistica in Python

Tre progetti d'esame del corso Data Analytics di Boolean (2025). Ogni notebook risponde a domande precise su un
dataset reale: caricamento e pulizia dei dati, aggregazioni con pandas, grafici e test statistici.

## Contenuto

| Notebook | Dataset | Cosa mostra |
|---|---|---|
| `Eduard Gologan Final Assignment P1.ipynb` | Stipendi di oltre 20.000 professionisti del software in India | Filtri e ricerca di sottostringhe, `groupby`, conteggi, conversione da rupie a dollari con un'API di cambio |
| `Eduard Gologan Final Assignment P2.ipynb` | Finanziamenti alle startup indiane (3 anni) | Unione di più CSV con un ciclo, conversione dei tipi, classifiche degli investitori, scatterplot stipendio medio / finanziamenti per città |
| `Final Assignment Statistics Eduard Gologan.ipynb` | Consumo di cibo ed emissioni di CO2 per paese; campioni da 6 distribuzioni | Statistica descrittiva, boxplot per categoria, test di permutazione sulle medie di pollame e pesce, riconoscimento delle distribuzioni |

## Alcuni risultati

- I finanziamenti alle startup indiane nei 3 anni analizzati ammontano a circa **271,5 miliardi di dollari** (2.343 operazioni).
- Il consumo medio di pollame e di pesce **è diverso in modo significativo**: il test di permutazione dà p = 0,0001, quindi si rifiuta l'ipotesi nulla di medie uguali.

## Flusso di lavoro e strumenti

```mermaid
flowchart LR
    A[CSV] --> B[pandas<br/>pulizia e tipi]
    B --> C[groupby, filtri,<br/>aggregazioni]
    C --> D[matplotlib / seaborn<br/>grafici]
    C --> E[NumPy<br/>test statistici]
```

- **Python**: pandas, NumPy, matplotlib, seaborn
- **Jupyter Notebook**

## Struttura del repository

```
Lavori-Python/
├── Eduard Gologan Final Assignment P1.ipynb          # pandas: stipendi dei professionisti software
├── Eduard Gologan Final Assignment P2.ipynb          # pandas: finanziamenti alle startup
└── Final Assignment Statistics Eduard Gologan.ipynb  # statistica: CO2, test di permutazione, distribuzioni
```

## Come consultarli

I notebook sono già eseguiti: puoi leggere codice, risultati e grafici direttamente su GitHub.

Per eseguirli in locale:

```bash
git clone https://github.com/Eduard-Gologan/Lavori-Python.git
cd Lavori-Python
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

I dataset del corso non sono inclusi nel repository: per rieseguire le celle servono i file CSV originali,
da mettere nei percorsi indicati nei notebook.
