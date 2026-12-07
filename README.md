# Sine Requie Anno XIII per Foundry VTT · distribuzioni

Questo repository contiene **solo i pacchetti installabili** del sistema e del modulo dei tarocchi per Foundry VTT 14. I sorgenti sono in un repository privato.

> **Stato: beta pubblica (pre-release), non funzionalmente conclusa.** La versione corrente è quella dei manifest del canale beta e dell'[elenco delle release](https://github.com/J3tr0/foundry-sine-requie-releases/releases); le note di ogni release riportano novità e limiti. Il canale stabile non ha ancora versioni.

## Pacchetti

| Pacchetto | Tipo | Contenuto |
|---|---|---|
| `sine-requie` | Sistema | Schede e creazione del personaggio, prove e richieste, combattimento e danno assistito, avventure e sessioni, compendi |
| `sine-requie-tarocchi` | Modulo (richiesto dal sistema) | Motore e illustrazioni del mazzo di tarocchi |

Il sistema richiede il modulo: Foundry lo installa dal manifest indicato nel sistema.

## Canali e URL dei manifest

| Canale | Sistema | Modulo |
|---|---|---|
| Beta (prove) | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/beta/system.json` | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/beta/module.json` |
| Stabile | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/latest/download/system.json` | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/latest/download/module.json` |

Gli URL del canale beta sono attivi. Quelli del canale stabile funzioneranno solo dopo la prima versione stabile. Un pacchetto installato dal canale beta riceve gli aggiornamenti beta; uno installato dal canale stabile non li vede.

Ogni versione resta disponibile in una release con tag immutabile (`sr-<sistema>_tarocchi-<modulo>`), con i due ZIP, i manifest e `SHA256SUMS.txt`.

## Installazione

1. In Foundry VTT 14: *Sistemi di gioco → Installa sistema*, incolla l'URL del manifest del sistema del canale scelto.
2. Conferma l'installazione del modulo richiesto *Sine Requie Anno XIII — Tarocchi*.
3. Prima di aggiornare un mondo esistente, fai un backup della cartella dei dati.

## Aggiornamento

Aggiorna **sempre entrambi** i pacchetti, prima il modulo *Tarocchi* e poi il sistema (oppure «Update All»): aggiornando solo il sistema, Foundry non aggiorna da solo il modulo richiesto, che resterebbe a una versione inferiore a quella che il sistema richiede. Dopo una nuova pubblicazione l'aggiornamento può comparire con un paio di minuti di ritardo.

## Ripristino di una versione precedente

Scarica lo ZIP della versione voluta dalla sua release versionata, verifica l'impronta con `SHA256SUMS.txt` e installalo manualmente al posto della versione attuale (prima il modulo, poi il sistema), con Foundry chiuso e un backup dei dati.

## Limiti noti

Le carte e i messaggi riservati sono nascosti nelle finestre del gioco, ma restano leggibili dalla console del browser. Il malus delle ferite è proposto in attacco, difesa e richieste di prova, non nelle prove rapide del giocatore né nei Maggiori. Stordimento, distanze e contatto, guarigione e registri di sopravvivenza non sono automatizzati.

## Attribuzioni

Progetto amatoriale **non ufficiale**, senza affiliazione con gli autori o gli editori di *Sine Requie Anno XIII*. Il nome del gioco, l'ambientazione e i testi del manuale appartengono ai rispettivi titolari; i pacchetti richiedono il manuale per giocare e ne riportano solo riferimenti di pagina e sintesi funzionali alle regole.

Le illustrazioni dei pacchetti sono state prodotte nell'ambito di questo progetto e la loro distribuzione in questi pacchetti è autorizzata dal titolare del progetto. I font sono distribuiti con le rispettive licenze (SIL OFL 1.1, Apache 2.0), incluse accanto ai file. Per il resto non è indicata alcuna licenza: non è concesso alcun permesso di riuso al di fuori dell'uso dei pacchetti in Foundry VTT.
