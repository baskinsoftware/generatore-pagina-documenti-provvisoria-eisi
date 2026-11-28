# Generatore Pagina Documenti EISI

*Release 26.0b8 — Daniele Lolli (UncleDan) feat. Claude AI — 2026-11-28*

Programma HTML in un unico file, senza installazione e senza connessione (si apre con un doppio clic nel browser). Legge un CSV con l'elenco dei documenti e genera il blocco HTML da incollare nella pagina Area Download di eisi.it (WordPress, tema Avada).

## Versione online

- Versione beta: <https://baskinsoftware.github.io/generatore-pagina-documenti-provvisoria-eisi/beta/>
- Versione stabile: <https://baskinsoftware.github.io/generatore-pagina-documenti-provvisoria-eisi/> (finché `main` non contiene l'app, porta alla beta)

## Come si usa

1. Apri `pwa/Generatore_Pagina_Documenti_EISI.html` nel browser (oppure la versione online, vedi sopra).
2. Trascina il file CSV nell'area indicata (oppure scegli il file, oppure incolla il contenuto nella casella apposita).
3. Il codice si genera da solo. Controlla riepilogo, avvisi e anteprima.
4. Premi **Copia codice** e incollalo in un blocco **HTML puro** di Fusion Builder. In alternativa, **Scarica .html**.

## Formato del CSV

Quattro colonne: `Categoria`, `Documento`, `Link vecchio`, `Link nuovo` (separatore virgola, punto e virgola o tabulazione).

- Riga di categoria: compilata solo la prima colonna.
- Riga di documento: prima colonna vuota, titolo nella seconda.
- Le righe "Memo…" iniziali e le righe vuote sono ignorate.

## Tipo di scheda in base al "Link nuovo"

| Link nuovo | Scheda |
|---|---|
| File (pdf, doc, xls, zip…) | Icona del tipo di file, "1 file", pulsante **Download** |
| YouTube | Icona video, "Video esterno (YouTube)", pulsante **Guarda** |
| Pagina web (senza estensione di file, es. `https://eisi.it/societa/#toc_Infortuni`) | Icona documento nera, "Pagina del sito", pulsante **Visita** |
| Vuoto | Titolo grigio, icona generica grigia, "0 file", nessun link né pulsante; commento `<!-- TODO: inserire link -->` |

Il blocco comprende l'indice con ancore, una sezione per categoria, i link "Torna all'indice" e i pulsanti **Correnti** / **Archivio** (Archivio per ora è disabilitato: i documenti archiviati non sono ancora gestiti).

## Opzioni

- **Correzioni ai titoli** (`cerca=>sostituisci`, una per riga): correggono refusi e normalizzano i titoli.
- **Nota per i titoli con [\*]**: testo mostrato sotto la categoria interessata.
- **Cartella delle icone**: dove il sito tiene le icone dei tipi di file.
- Pulsanti Correnti/Archivio e commento TODO attivabili o disattivabili.

Le opzioni vengono ricordate dal browser.

## Controlli automatici

Il riepilogo segnala, tra l'altro: link nuovo identico per più documenti, link che punta ancora al vecchio sito, link fuori da eisi.it, estensioni sconosciute, link vecchio presente ma nuovo mancante, indirizzi non validi.

## Note

- L'anteprima è indicativa: font e colori dei link dipendono dal tema Avada.
- Le icone dei file si vedono solo online (sono caricate da eisi.it).
- I pulsanti e lo stile delle schede sono definiti nel blocco, con selettori limitati all'elemento `#eisi-pagina-documenti`, per non interferire con il tema.
