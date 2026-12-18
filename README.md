# Sine Requie Anno XIII per Foundry VTT · distribuzioni

Questo repository contiene **solo i pacchetti installabili** del sistema e del modulo dei tarocchi per Foundry VTT 14. I sorgenti sono in un repository privato.

> **Stato: versione stabile 0.1.8** (18/12/2026). Sistema 0.1.8 con modulo Tarocchi 0.1.0, provata su Foundry VTT 14.370 (minimo 14.366). Novità: avventura «Per la vita di un amico» pronta da importare dal compendio Avventure (personaggi, PNG, oggetti illustrati, mappe e diari per giocatori e Cartomante), importazione che non sovrascrive i documenti già presenti. Il canale beta resta separato, per le prove. Le note di ogni [release](https://github.com/J3tr0/foundry-sine-requie-releases/releases) riportano novità e limiti.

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

Un pacchetto installato dal canale beta riceve gli aggiornamenti beta; uno installato dal canale stabile non li vede.

Ogni release ha un tag immutabile (`sr-<sistema>_tarocchi-<modulo>`), con i due ZIP, i manifest e `SHA256SUMS.txt`. Restano pubblicate le versioni stabili e l'ultima beta; le beta precedenti sono state rimosse il 10/12/2026.

## Installazione

Per giocare usa il canale **stabile**.

1. In Foundry VTT 14, *Add-on Modules → Install Module*: incolla l'URL del manifest del modulo e premi *Install*.
2. *Game Systems → Install System*: incolla l'URL del manifest del sistema e premi *Install*.
3. Prima di aggiornare un mondo esistente, fai un backup della cartella dei dati.

## Aggiornamento

Aggiorna **sempre entrambi** i pacchetti, prima il modulo *Tarocchi* e poi il sistema (oppure «Update All»): aggiornando solo il sistema, Foundry non aggiorna da solo il modulo richiesto, che resterebbe a una versione inferiore a quella che il sistema richiede. Dopo una nuova pubblicazione l'aggiornamento può comparire con un paio di minuti di ritardo.

**Aggiornamento dalla 0.1.3.** Fai un backup e premi *Update* sul sistema: si passa direttamente alla 0.1.5, la 0.1.4 non è stata pubblicata da sola. Tarocchi resta alla 0.1.0.

**Dal canale beta alla stabile:** l'aggiornamento automatico non cambia canale. Con un backup fatto, ripeti l'installazione qui sopra con gli URL stabili, sopra la versione già presente.

## Ripristino di una versione precedente

Per tornare a una versione stabile precedente (o all'ultima beta) scarica lo ZIP dalla sua release versionata, verifica l'impronta con `SHA256SUMS.txt` e installalo manualmente al posto della versione attuale (prima il modulo, poi il sistema), con Foundry chiuso e un backup dei dati.

## Attribuzioni

Progetto amatoriale **non ufficiale**, senza affiliazione con gli autori o gli editori di *Sine Requie Anno XIII*. Il nome del gioco, l'ambientazione e i testi del manuale appartengono ai rispettivi titolari; i pacchetti richiedono il manuale per giocare e ne riportano solo riferimenti di pagina e sintesi funzionali alle regole.

Le illustrazioni dei pacchetti sono state prodotte nell'ambito di questo progetto e la loro distribuzione in questi pacchetti è autorizzata dal titolare del progetto. I font sono distribuiti con le rispettive licenze (SIL OFL 1.1, Apache 2.0), incluse accanto ai file. Per il resto non è indicata alcuna licenza: non è concesso alcun permesso di riuso al di fuori dell'uso dei pacchetti in Foundry VTT.
