# Sine Requie Anno XIII per Foundry VTT · distribuzioni

Questo repository contiene **solo i pacchetti installabili** del sistema e del modulo dei tarocchi per Foundry VTT 14. I sorgenti sono in un repository privato.

> **Stato: nessuna versione pubblicata.** Le prime versioni sono in prova (beta). Questa pagina verrà aggiornata dopo la verifica indipendente.

## Pacchetti

| Pacchetto | Tipo | Contenuto |
|---|---|---|
| `sine-requie` | Sistema | Schede, prove, danno assistito, creazione del personaggio, compendi |
| `sine-requie-tarocchi` | Modulo (richiesto dal sistema) | Motore e illustrazioni del mazzo di tarocchi |

Il sistema richiede il modulo: Foundry lo installa dal manifest indicato nel sistema.

## Canali e URL dei manifest

| Canale | Sistema | Modulo |
|---|---|---|
| Beta (prove) | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/beta/system.json` | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/beta/module.json` |
| Stabile | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/latest/download/system.json` | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/latest/download/module.json` |

Gli URL funzionano solo dopo la pubblicazione della prima versione del canale. Un pacchetto installato dal canale beta riceve gli aggiornamenti beta; uno installato dal canale stabile non li vede.

Ogni versione resta disponibile in una release con tag immutabile (`sr-<sistema>_tarocchi-<modulo>`), con i due ZIP, i manifest e `SHA256SUMS.txt`.

## Installazione

1. In Foundry VTT 14: *Sistemi di gioco → Installa sistema*, incolla l'URL del manifest del sistema del canale scelto.
2. Conferma l'installazione del modulo richiesto *Sine Requie Anno XIII — Tarocchi*.
3. Prima di aggiornare un mondo esistente, fai un backup della cartella dei dati.

## Aggiornamento

Aggiorna **sempre entrambi** i pacchetti, prima il modulo *Tarocchi* e poi il sistema (oppure «Update All»): aggiornando solo il sistema, Foundry non aggiorna da solo il modulo richiesto, che resterebbe a una versione inferiore a quella che il sistema richiede. Dopo una nuova pubblicazione l'aggiornamento può comparire con un paio di minuti di ritardo.

## Ripristino di una versione precedente

Scarica lo ZIP della versione voluta dalla sua release versionata, verifica l'impronta con `SHA256SUMS.txt` e installalo manualmente al posto della versione attuale (prima il modulo, poi il sistema), con Foundry chiuso e un backup dei dati.

## Attribuzioni

Progetto amatoriale **non ufficiale**, senza affiliazione con gli autori o gli editori di *Sine Requie Anno XIII*. Il nome del gioco, l'ambientazione e i testi del manuale appartengono ai rispettivi titolari; i pacchetti richiedono il manuale per giocare e ne riportano solo riferimenti di pagina e sintesi funzionali alle regole.

Le illustrazioni dei pacchetti sono state prodotte nell'ambito di questo progetto; la documentazione della loro provenienza è in corso di completamento. Le condizioni d'uso e di distribuzione dei contenuti sono ancora da definire: finché non è indicata una licenza, non è concesso alcun permesso di riuso.
