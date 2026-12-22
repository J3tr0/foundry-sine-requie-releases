# Sine Requie Anno XIII per Foundry VTT · distribuzioni

## Installazione stabile · Foundry VTT 14.366 o successivo

Installa **Tarocchi** e **Sine Requie Anno XIII**. Se vuoi un mondo già preparato, scegli anche il Quickstart dell’avventura. Per copiare un URL fai clic destro sul collegamento e scegli **Copia indirizzo link**. Incollalo nel campo *Manifest URL*.

| Pacchetto | Versione | Tipo | Manifest |
|---|---|---|---|
| Tarocchi | 0.1.2 | Modulo richiesto | [module.json](https://github.com/J3tr0/foundry-sine-requie-releases/releases/latest/download/module.json) |
| Sine Requie Anno XIII | 0.1.16 | Sistema | [system.json](https://github.com/J3tr0/foundry-sine-requie-releases/releases/latest/download/system.json) |
| Per la vita di un amico · Terre Perdute | 0.1.3 | Quickstart facoltativo | [quickstart-amico.json](https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-amico/quickstart-amico.json) |
| Un compito semplicissimo · Soviet | 0.1.0 | Quickstart facoltativo | [quickstart-compito.json](https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-compito/quickstart-compito.json) |

## Come iniziare su The Forge con Game Manager attivo

1. Installa i pacchetti dalla tabella e crea un mondo vuoto con il sistema **Sine Requie Anno XIII**. Puoi scegliere l’avventura dopo essere entrato.
2. Entra come Cartomante. In **Gestione moduli** attiva Tarocchi e il Quickstart scelto, salva e accetta la ricarica.
3. Conferma la preparazione del mondo. Se entrambi i Quickstart sono attivi, scegli una sola avventura. Per *Un compito semplicissimo* conferma il passaggio a **Soviet** se richiesto.
4. Apri **Regia** nei diari, assegna a ciascun giocatore il permesso **Proprietario** sul suo personaggio e attiva la scena quando sei pronto.

Se hai chiuso la domanda, cerca **Prepara il mondo** nelle impostazioni del Quickstart. In un mondo già popolato usa il compendio **Avventure** per importare l’avventura.

## Canali e URL dei manifest

| Canale | Sistema | Modulo |
|---|---|---|
| Beta (prove) | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/beta/system.json` | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/beta/module.json` |
| Stabile | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/latest/download/system.json` | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/latest/download/module.json` |

Un pacchetto installato dal canale beta riceve gli aggiornamenti beta; uno installato dal canale stabile non li vede.

Ogni release ha un tag immutabile (`sr-<sistema>_tarocchi-<modulo>`), con i due ZIP, i manifest e `SHA256SUMS.txt`. Restano pubblicate le versioni stabili e l'ultima beta; le beta precedenti sono state rimosse il 10/12/2026.

## Quickstart facoltativo · «Per la vita di un amico»

**A che cosa serve.** È un modulo **separato e facoltativo** (`sine-requie-quickstart-amico` 0.1.3) che prepara un mondo nuovo per giocare: ambientazione Terre Perdute, l’avventura introduttiva «Per la vita di un amico» (12 personaggi e PNG, 12 oggetti, 4 scene), i diari per giocatori e Cartomante e un Benvenuto narrativo. Chi gioca normalmente non ne ha bisogno e il sistema funziona uguale senza.

**Dipendenze.** Richiede il sistema Sine Requie (0.1.12 o successivo, consigliata la 0.1.16) e il modulo Tarocchi (0.1.1 o successivo): se i Tarocchi mancano, il Setup propone di installarli da solo («Install Dependency Automatically»).

**Come installarlo.** Ha un proprio manifest, distinto da quello dei Tarocchi:

| Elemento | URL |
|---|---|
| Manifest | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-amico/quickstart-amico.json` |
| Pacchetto (0.1.3) | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-amico-0.1.3/sine-requie-quickstart-amico-0.1.3.zip` |

In Foundry VTT 14: *Add-on Modules → Install Module*, incolla l'URL del manifest del Quickstart e premi *Install* (installa prima sistema e Tarocchi dai loro manifest, se non ci sono già).

**Due modi di prepararlo.**

1. **Attivando il modulo in un mondo Sine Requie nuovo** (anche con The Forge o senza usare il Setup): *Gestione moduli* → attiva il Quickstart. Il Cartomante attivo riceve la domanda «Preparare questo mondo per Per la vita di un amico?». Senza conferma non cambia nulla; la domanda non si ripete e il comando resta in *Impostazioni → Sine Requie Quickstart → Prepara il mondo*.
2. **Dal Setup di Foundry**: *Game Worlds → Create World*, avventura «Per la vita di un amico», sistema Sine Requie. Al primo ingresso del Cartomante il mondo si completa da solo (una volta sola).

**Mondo già usato.** In un mondo con contenuti o partite il Quickstart non propone nulla: il comando spiega perché e rimanda all’importazione ordinaria dal compendio «Avventure». Nessun documento esistente viene sovrascritto, nessuna scena attivata e nessun personaggio assegnato.

**Benvenuto e Regia.** Ogni giocatore vede il diario «Benvenuto» **una sola volta**, all'ingresso (anche se si collega prima del Cartomante e anche dopo una reimportazione dell'avventura), poi lo ritrova nel Diario. Il diario «Regia» è **riservato al Cartomante** e contiene le prime istruzioni.

**Personaggi e scene.** I quattro personaggi giocanti ci sono già, ma **l'assegnazione ai giocatori è manuale** (Permessi → Proprietario): nessun personaggio è assegnato da solo e nessuna scena è attivata da sola.

**Modulo obbligatorio solo nel mondo creato dal Setup.** Foundry rende obbligatorio il modulo nei mondi creati dal Setup con il Quickstart: la casella in *Gestione moduli* resta bloccata. Nei mondi preparati attivando il modulo resta facoltativo: disattivandolo i documenti importati restano nel mondo.


## Quickstart facoltativo · «Un compito semplicissimo»

Modulo **separato e facoltativo** (`sine-requie-quickstart-compito` 0.1.0) che prepara un mondo nuovo in ambientazione Soviet con l’avventura «Un compito semplicissimo»: quattro personaggi pregenerati, diari per giocatori e Cartomante e scene. Richiede il sistema 0.1.16 e il modulo Tarocchi.

| Elemento | URL |
|---|---|
| Manifest | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-compito/quickstart-compito.json` |
| Pacchetto (0.1.0) | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-compito-0.1.0/sine-requie-quickstart-compito-0.1.0.zip` |

Si installa e si prepara come il Quickstart precedente: dal Setup alla creazione del mondo, oppure attivando il modulo in un mondo Sine Requie nuovo. Se sono attivi entrambi i Quickstart, una sola domanda fa scegliere l’avventura. I personaggi non sono assegnati ai giocatori e nessuna scena viene attivata da sola.

## Installazione

Per giocare usa il canale **stabile**.

1. In Foundry VTT 14, *Add-on Modules → Install Module*: incolla l'URL del manifest del modulo e premi *Install*.
2. *Game Systems → Install System*: incolla l'URL del manifest del sistema e premi *Install*.
3. Prima di aggiornare un mondo esistente, fai un backup della cartella dei dati.

## Aggiornamento

Aggiorna **sempre entrambi** i pacchetti, prima il modulo *Tarocchi* e poi il sistema (oppure «Update All»): aggiornando solo il sistema, Foundry non aggiorna da solo il modulo richiesto, che resterebbe a una versione inferiore a quella che il sistema richiede. Dopo una nuova pubblicazione l'aggiornamento può comparire con un paio di minuti di ritardo.

Se hai installato uno o entrambi i Quickstart, controlla anche gli aggiornamenti di ciascun modulo.

**Dal canale beta alla stabile:** l'aggiornamento automatico non cambia canale. Con un backup fatto, ripeti l'installazione qui sopra con gli URL stabili, sopra la versione già presente.

## Ripristino di una versione precedente

Per tornare a una versione stabile precedente (o all'ultima beta) scarica lo ZIP dalla sua release versionata, verifica l'impronta con `SHA256SUMS.txt` e installalo manualmente al posto della versione attuale (prima il modulo, poi il sistema), con Foundry chiuso e un backup dei dati.

## Attribuzioni

Progetto amatoriale **non ufficiale**, senza affiliazione con gli autori o gli editori di *Sine Requie Anno XIII*. Il nome del gioco, l'ambientazione e i testi del manuale appartengono ai rispettivi titolari; i pacchetti richiedono il manuale per giocare e ne riportano solo riferimenti di pagina e sintesi funzionali alle regole.

Le illustrazioni dei pacchetti sono state prodotte nell'ambito di questo progetto e la loro distribuzione in questi pacchetti è autorizzata dal titolare del progetto. I font sono distribuiti con le rispettive licenze (SIL OFL 1.1, Apache 2.0), incluse accanto ai file. Per il resto non è indicata alcuna licenza: non è concesso alcun permesso di riuso al di fuori dell'uso dei pacchetti in Foundry VTT.
