# ZEDBOY

Webapp NES installabile (PWA). Avviare da un hosting statico o da un server locale: i service worker non funzionano con `file://`.

## Aggiungere/sostituire giochi
1. Copiare ogni archivio `.zip` contenente una ROM `.nes` in `assets/games/`.
2. Modificare `assets/games.json` elencando i giochi disponibili, ad esempio:

```json
[
  { "name": "Gioco 1", "file": "gioco-1.zip" },
  { "name": "Gioco 2", "file": "gioco-2.zip" }
]
```

3. Per rimuovere un gioco, cancellare la sua voce dal JSON e il relativo ZIP. Per sostituirlo, caricare il nuovo ZIP e aggiornare la voce.
4. `background.png` va nella root, accanto a `index.html`. È usato solo come texture della scocca; lo schermo e i comandi restano separati.

Gli ZIP devono contenere almeno un file `.nes`. Il catalogo viene letto da `assets/games.json`; non è possibile enumerare automaticamente i file di una cartella su un hosting statico standard.

## Avvio locale
Usare un server statico (ad esempio `python -m http.server 8000`) e aprire `http://localhost:8000`.
Il motore jsnes e JSZip sono caricati da CDN, quindi al primo avvio serve una connessione.
