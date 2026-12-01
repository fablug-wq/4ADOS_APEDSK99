# 4A DOS + APEDSK99

Aggiunge a **4A DOS** (Monty Schmidt, 1987), nella versione per FinalGROM99
preparata da Tursi e JediMatt42, i comandi di
[APEDSK99](https://github.com/jambuur/APEDSK99): si possono montare DOAD,
elencare la SD, usare l'FTP e così via direttamente dal prompt di 4A DOS e
dai file BATCH.

Le normali operazioni su disco di 4A DOS funzionano già con APEDSK99, perché
la sua DSR è quella del controller TI adattata. Questo progetto aggiunge
solo i comandi specifici di APEDSK99.

## Comandi

| Comando | Equivalente TI BASIC | Funzione |
|---|---|---|
| `PDSK n` | `CALL PDSK(n)` | protegge DSKn |
| `UDSK n` | `CALL UDSK(n)` | toglie la protezione a DSKn |
| `LDSK [n]` | `CALL LDSK(n)` | elenca i file di DSKn (senza numero: l'ultimo usato) |
| `MDSK n NOME` | `CALL MDSK(n,"NOME")` | monta il DOAD NOME su DSKn |
| `NDSK n NOME` | `CALL NDSK(n,"NOME")` | rinomina il DOAD montato su DSKn |
| `RDSK NOME` | `CALL RDSK("NOME")` | cancella un DOAD dalla SD |
| `FGET NOME` | `CALL FGET("NOME")` | scarica un DOAD dal server FTP |
| `FPUT NOME` | `CALL FPUT("NOME")` | carica un DOAD sul server FTP |
| `CDIR NOME` | `CALL CDIR("NOME")` | cambia la cartella di lavoro |
| `ADSR NOME` | `CALL ADSR("NOME")` | carica un'altra DSR e fa ripartire 4A DOS |
| `SMAP` | `CALL SMAP` | mostra i DOAD montati e le cartelle |
| `LDIR` | `CALL LDIR` | elenca i DOAD nella cartella |
| `AHLP` | `CALL AHLP` | aiuto di APEDSK99 |
| `TIME` | `CALL TIME` | data e ora dal server NTP |
| `ACFG` | `CALL ACFG` | applica la configurazione di rete (ACFG.DSK su DSK1) |
| `ARST` | `CALL ARST` | mostra la versione e resetta APEDSK99 |
| `PCLS` | `CLOSE` del file `PIO` | chiude la stampa di APEDSKPR e la manda via FTP |

I nomi vanno da 1 a 8 caratteri e si scrivono senza virgolette. 4A DOS li
converte in maiuscolo. Gli elenchi lunghi rispettano `MORE`, e i messaggi
vanno anche su `OUTPUT` se è attivo, come quelli degli altri comandi.

## Cambiare DSR

`ADSR NOME` carica `NOME.DSR` dalla SD e fa ripartire 4A DOS da capo:
banner, `DSK1.AUTO-BAT`, mappature dei DSK di default. Per circa un
secondo lo schermo resta fermo. Se la DSR non esiste compare
"DSR not found" e 4A DOS continua.

Cosa succede. Dopo il comando l'Arduino libera il TI e circa 15 ms dopo si
resetta. Finché `setup()` non riprende il controllo, i suoi pin sono
flottanti e la RAM della scheda è in uno stato indefinito. Quella RAM è sia
la DSR (`>4000`–`>5FFF`) sia la 32K (`>2000`–`>3FFF`, `>A000`–`>FFFF`), dove
stanno il modulo e il workspace di 4A DOS (`>2A0A`). Il TI BASIC sopravvive
perché in quel momento è già tornato al GPL, cioè alla ROM e alla GROM della
console, alla VDP e allo scratchpad. `ADSR` fa lo stesso:

- il modulo legge il nome, spegne gli interrupt e chiama una routine nella
  ROM (`ADSRR` in `src/banner.a99`, a `>63E6`);
- la routine scrive il comando, passa subito al workspace GPL (`>83E0`) e
  aspetta 60 frame della VDP (1 s, contro una finestra di circa 16 ms). Il
  tempo in cui `setup()` tiene fermo il TI non conta;
- controlla che a `>4000` ci sia `>AA` (se no aspetta ancora) e fa ripartire
  4A DOS dalla GROM (`>64E0`): il modulo viene ricopiato e non si conta
  sulla 32K sopravvissuta.

Il co-simulatore non riproduce i pin flottanti. Nei test, subito dopo il
comando, la 32K viene riempita di dati a caso, e si controlla che durante
l'attesa il TI esegua solo la routine nella ROM.

## Stampa con APEDSKPR

Con la DSR APEDSKPR di [apedsk99_mod](https://github.com/fablug-wq/apedsk99_mod)
`PIO` e `RS232` sono la stampante virtuale: quello che si stampa va in
`/PRINT.TXT` sulla SD e parte via FTP quando il file si chiude. 4A DOS però
riapre la stampante a ogni riga e non la chiude mai, né con `PRINT` né con
`OUTPUT OFF`. Per questo:

- serve il firmware di apedsk99_mod aggiornato, in cui un `OPEN` con il file
  ancora aperto continua lo stesso file;
- a stampa finita si dà `PCLS`, che chiude il file e lo manda via FTP. Se il
  server FTP non risponde compare il messaggio d'errore e il file resta sulla SD.

```
PRINT DSK1.LETTERA
PCLS
```

```
OUTPUT ON
DIR
TIME
OUTPUT OFF
PCLS
```

Con `OUTPUT ON` e APEDSKPR gli elenchi su più righe (`LDSK`, `SMAP`, `LDIR`,
`AHLP`) vanno solo sullo schermo. La stampante virtuale usa gli stessi
registri dell'Arduino del comando in corso, e una riga stampata a metà elenco
lo interromperebbe. I messaggi di una riga (`TIME`, gli errori) vengono
stampati. Con la DSR standard e una stampante vera non cambia niente.

## Come funziona

- **Niente BASIC.** Le CALL della DSR leggono i parametri dai token del TI
  BASIC, quindi non si possono chiamare da 4A DOS. Il modulo scrive invece
  direttamente nei registri dell'Arduino mappati in memoria nella RAM della
  DSR (v12s): `CALLBF` a `>5FC8`, `ACOMND` a `>5FE8`, `CALLST` a `>5FC6` e
  `RDINT` a `>5FEA`.
- **Aggancio.** Nella ROM di 4A DOS non c'è spazio libero. Quando una parola
  non è nella tabella comandi, 4A DOS salta a `>653C` ("Illegal Command").
  Lì la patch mette un `B @>2B76`. Il modulo cerca la parola fra i comandi
  APEDSK99 e, se non la trova, mostra il solito "Illegal Command".
- **Dove sta il codice.** Il modulo (606 byte) è nella GROM a `>6500`.
  All'avvio la routine GPL a `>64E0`, chiamata dalla voce del menu, lo
  copia in RAM a `>2B76`–`>2DD3`. Il valore
  iniziale di FSTLOW (`>2028`) passa da `>2B76` a `>2DD4`, così il loader di
  `LOAD` non lo sovrascrive.

Byte modificati:

| File | Indirizzo | Prima | Dopo |
|---|---|---|---|
| 4ADOSC.BIN | `>653C` | `0203 608F` (LI R3,>608F) | `0460 2B76` (B @>2B76) |
| 4ADOSC.BIN | `>63AE` | ramo "INSERT CHARA1" (non più usato) | banner all'avvio; a `>63E6` la routine di `ADSR` ("CHARA1" a `>640D` resta) |
| 4ADOSC.BIN | `>6470` | `0460 71A6` (B @AUTO-BAT) | `0460 63B0` (B @banner) |
| 4ADOSC.BIN | `>779A` | `2B76` | `2DD4` (FSTLOW) |
| 4ADOSG.BIN | `>6004` | `6090` (lista power-up) | `0000` (nessun avvio automatico) |
| 4ADOSG.BIN | `>64B2` | `64D0` (EXIT) | `64E0` (avvio dal menu) |
| 4ADOSG.BIN | `>64B4` | `06` "4A DOS" | `0E` "4ADOS APEDSK99" (nome nel menu) |
| 4ADOSG.BIN | `>64E0` | vuoto | avvio: indirizzo ROM, copia del modulo, LAUNCH |
| 4ADOSG.BIN | `>6500` | vuoto | modulo ADSK |

## Avvio e uscita

Nella versione di JediMatt42 4A DOS partiva da una routine di power-up
a ogni reset, quindi `Q` lo faceva solo ripartire. Questo comportamento
resta nella variante `--mode auto` (`cart/autostart/`), dove a `>6016` il
`BR >6098` diventa `BR >64E0` (indirizzo ROM, copia del modulo, poi LAUNCH). Nella variante
predefinita (`cart/menu/`) la lista power-up
è vuota e 4A DOS parte dalla sua voce nel menu del TI
("4ADOS APEDSK99"):

- dopo aver scelto la cartuccia nel FinalGROM99 compare la schermata
  del TI; dal menu si sceglie 4ADOS APEDSK99;
- `Q` resetta e torna alla schermata del TI.

## Banner

All'avvio 4A DOS ora stampa la versione (come `VER`) e la riga
`+ APEDSK99 commands`, poi esegue `DSK1.AUTO-BAT` se c'è. Il codice
(`src/banner.a99`) sta nell'area della ROM che conteneva la richiesta
"INSERT CHARA1 IN DRIVE 1": con il font in GROM quel ramo non viene più
eseguito, e al suo posto ora c'è un salto al seguito normale.

## File pronti

La cartella `cart/` contiene due versioni già pronte da copiare sulla SD del
FinalGROM99. In entrambe ci sono i comandi APEDSK99 e il banner:

- `cart/menu/`: 4A DOS parte dalla voce "4ADOS APEDSK99" nel menu del TI, e
  `Q` torna alla schermata del TI.
- `cart/autostart/`: 4A DOS parte da solo a ogni reset, come nella versione
  di JediMatt42, e `Q` lo fa ripartire.

## Costruzione

I file originali di 4A DOS non sono nel repository. Servono come input:

```sh
git clone https://github.com/endlos99/xdt99
python3 tools/build.py --rom 4ADOSC.BIN --grom 4ADOSG.BIN --xdt99 ./xdt99            # menu
python3 tools/build.py --rom 4ADOSC.BIN --grom 4ADOSG.BIN --xdt99 ./xdt99 --mode auto  # autostart
python3 tests/test_adsk.py build/adsk.bin
```

Lo script controlla l'SHA-256 dei file originali e i byte da sostituire
prima di applicare le patch. Poi scrive `build/4ADOSC.BIN` e
`build/4ADOSG.BIN`, da copiare sulla SD del FinalGROM99 al posto dei file
originali.

`tests/test_adsk.py` esegue il modulo su un mini-emulatore TMS9900 con un
Arduino simulato. Prova parametri, errori, elenchi su più righe, ARST,
TIME, PCLS, ADSR e gli elenchi con APEDSKPR e `OUTPUT ON`.

## Limiti

- Gli indirizzi dei registri sono quelli della DSR **v12s**. Se una versione
  futura li sposta, bisogna aggiornare `src/adsk.a99`.
- `ACHR` non c'è, perché 4A DOS carica già il proprio set di caratteri.
- `TIME` mostra data e ora, ma non c'è una variabile `NTP$` da riempire.
- Il modulo viene copiato in RAM solo all'avvio della cartuccia. Se un
  programma lanciato da 4A DOS sovrascrive `>2B76`–`>2DD3`, basta riavviare
  4A DOS dal menu del FinalGROM99.
- Una parola di 4 lettere sconosciuta passa prima dal modulo, ma il
  risultato non cambia: "Illegal Command".
