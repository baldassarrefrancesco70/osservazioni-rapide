# Osservazioni rapide

Pagina web per osservare in classe dall'iPad. Funziona anche senza rete e si aggiunge alla schermata Home.

Indirizzo: https://baldassarrefrancesco70.github.io/osservazioni-rapide/

- **Registro** (dal secondo periodo, gennaio 2027): ogni tocco crea una registrazione con data e ora, classe, numero di elenco, gruppo, etichetta, esito (solo per la domanda diretta) e nota facoltativa.
- **Quadro**: distribuzione per gruppo per ogni studente, cronologia per studente, andamento per settimane o mesi, non osservati da più di N giorni. Si calcola nella pagina, sui dati del dispositivo.
- **Attività**: sessioni con criteri e livelli D-C-B-A facoltativi, esportate in JSON per i fogli di classe.
- **Nota libera**: una registrazione di solo testo per uno studente, fuori dai tre gruppi.

## Dove stanno i dati

Solo nella memoria del dispositivo (`localStorage`): nessuna chiamata di rete, nessun dato in questo repository, che contiene soltanto l'interfaccia. Le esportazioni (`*.csv`, `*.json`) sono escluse da `.gitignore` e non vanno mai aggiunte.

Chiavi in `localStorage`:

| Chiave | Contenuto |
| --- | --- |
| `osservazioni-rapide-v1` | classi ed elenchi (con i nomi), sessioni di attività; finché non lo elimini da Esporta, l'archivio della griglia del primo trimestre |
| `osservazioni-rapide-eventi-v1` | registro degli eventi, eventi eliminati, impostazioni del quadro |

Le due chiavi sono separate di proposito: il registro cresce ogni giorno e si salva da solo, senza riscrivere il resto. Il limite di Safari è di circa 5 MB per indirizzo; la pagina mostra la memoria usata in Esporta e avvisa oltre 3,5 MB.

## Etichette

Gruppi, etichette ed esiti sono definiti in un solo punto di `index.html`: l'oggetto `REGISTRO`, all'inizio della sezione «REGISTRO DEGLI EVENTI».

- Gli `id` finiscono nel CSV: **non cambiarli mai**.
- Per rinominare, cambia solo `nome`.
- Per togliere un'etichetta dai pulsanti senza perdere lo storico: `attiva: false`.
- Per aggiungerne una: una riga con un `id` nuovo, minuscolo, senza spazi.

## CSV del registro degli eventi

File `eventi_<classe>_<data>.csv` (oppure `eventi_tutte_<data>.csv`). UTF-8 senza BOM, separatore `;`, ogni campo tra virgolette, righe terminate da CRLF, prima riga di intestazione. Ogni esportazione contiene **tutte** le registrazioni presenti sul dispositivo: per l'analisi basta l'ultima. Le registrazioni eliminate o annullate non compaiono.

| Colonna | Tipo | Contenuto |
| --- | --- | --- |
| `id` | testo | identificativo univoco e stabile della registrazione |
| `data` | `AAAA-MM-GG` | giorno, ora locale |
| `ora` | `HH:MM:SS` | ora locale |
| `classe` | testo | nome della classe sul dispositivo (es. `4A FIL`) |
| `n` | intero | numero di elenco |
| `gruppo` | codice | `DIS` distrazione o disturbo · `SOL` partecipazione su sollecitazione · `ATT` partecipazione attiva · `NOTA` nota libera |
| `etichetta` | codice | `distrazione`, `disturbo`, `domanda_diretta`, `richiesta_chiarimento`, `collegamento`, `proposta`, `studio_a_casa`, `correzione_errore`, `nota_libera` |
| `esito` | codice o vuoto | solo per `domanda_diretta`: `adeguata`, `parziale`, `non_data` |
| `nota` | testo o vuoto | nota facoltativa, a capo sostituiti da spazi; sempre presente per `nota_libera` |
| `registrato_il` | ISO 8601 | istante della registrazione, con fuso (es. `2027-01-12T10:42:05+01:00`) |
| `modificato_il` | ISO 8601 | ultima modifica (nota); uguale a `registrato_il` se mai modificata |

Il gruppo è quello dell'etichetta **al momento della registrazione**. Nel quadro le note libere (`NOTA`) non entrano nelle distribuzioni per gruppo. Nuove colonne, se mai serviranno, si aggiungeranno solo in fondo.

Lettura in Python:

```python
import pandas as pd
df = pd.read_csv("eventi_4A_2027-01-31.csv", sep=";", dtype=str, encoding="utf-8")
df["n"] = df["n"].astype(int)
df["registrato_il"] = pd.to_datetime(df["registrato_il"])
```

## CSV dell'archivio del trimestre

Formato `id;classe;data;n;PAR;IMP;COL;USO;nota`, con `+`, `-` o vuoto nelle colonne degli aspetti. Esportabile da Esporta finché l'archivio è sul dispositivo; dopo l'eliminazione resta solo nei file già esportati.

## Copia di sicurezza

Esporta › Salva copia di sicurezza: un file JSON con tutto (classi con i nomi, archivio, sessioni, registro). Va tenuta sul Mac, non in cartelle condivise. Il ripristino unisce i dati: per ogni registrazione tiene la versione modificata più di recente e non fa ricomparire quelle eliminate.

## Regola per gli aggiornamenti

A ogni modifica di `index.html` (o di un altro file della pagina) cambia il nome della cache in `sw.js`:

```js
const CACHE = 'osservazioni-v6';   // → 'osservazioni-v7', …
```

## Cronologia

- v6: nota libera; eliminazione dell'archivio del trimestre dal dispositivo.
- v5: interruttore dei cognomi anche nel Registro.
- v4 (gennaio 2027): registro a eventi e quadro al posto della griglia; archivio del trimestre.
- v3: aggiornamenti immediati con la rete.
- v2: modalità Attività e Legenda.
- v1: griglia +/− e esportazione per i fogli.
