# Sine Requie Anno XIII per Foundry VTT · distribuzioni

Questo repository contiene **solo i pacchetti installabili** del sistema e del modulo dei tarocchi per Foundry VTT 14. I sorgenti sono in un repository privato.

> **Versione stabile 0.2.7** · Foundry VTT 14 (minimo 14.366). Sistema 0.2.7 e Tarocchi 0.1.3 invariato: «Per la vita di un amico» e «Un compito semplicissimo» stanno interamente nel loro modulo, da installare per giocarle. Ogni pacchetto ha la sua release con le sue novità.

## Manifest pronti da incollare (anche su The Forge)

| Pacchetto | Versione | Manifest |
|---|---|---|
| Sistema Sine Requie | 0.2.7 | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/latest/download/system.json` |
| Tarocchi | 0.1.3 | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/latest/download/module.json` |
| Per la vita di un amico | 0.2.3 | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-amico/quickstart-amico.json` |
| Un compito semplicissimo | 0.2.1 | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-compito/quickstart-compito.json` |
| Una famiglia tranquilla | 0.1.1 | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-famiglia/quickstart-famiglia.json` |
| Il fantasma della strega | 0.1.5 | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-strega/quickstart-strega.json` |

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

Dalla 0.2.2 ogni pacchetto ha la sua release (`sistema-<versione>`, `tarocchi-<versione>`, `quickstart-<avventura>-<versione>`) con le sue novità; le versioni precedenti restano sotto `sr-<sistema>_tarocchi-<modulo>`. Restano pubblicate le versioni stabili e l'ultima beta; le beta precedenti sono state rimosse il 10/12/2026.

## Quickstart facoltativo · «Per la vita di un amico (mondo pronto)»

**A che cosa serve.** È un modulo **separato e facoltativo** (`sine-requie-quickstart-amico` 0.2.3) che prepara un mondo nuovo per giocare: ambientazione Terre Perdute, l’avventura introduttiva «Per la vita di un amico» (12 personaggi e PNG, 12 oggetti, 4 scene), i diari per giocatori e Cartomante e un Benvenuto narrativo. Serve per giocare questa avventura, che sta tutta nel modulo; il sistema funziona uguale senza.

**Dipendenze.** Richiede il sistema Sine Requie (0.2.0 o successivo) e il modulo Tarocchi (0.1.1 o successivo): se i Tarocchi mancano, il Setup propone di installarli da solo («Install Dependency Automatically»).

**Come installarlo.** Ha un proprio manifest, distinto da quello dei Tarocchi:

| Elemento | URL |
|---|---|
| Manifest | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-amico/quickstart-amico.json` |
| Pacchetto (0.2.3) | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-amico-0.2.3/sine-requie-quickstart-amico-0.2.3.zip` |

In Foundry VTT 14: *Add-on Modules → Install Module*, incolla l'URL del manifest del Quickstart e premi *Install* (installa prima sistema e Tarocchi dai loro manifest, se non ci sono già).

**Due modi di prepararlo.**

1. **Attivando il modulo in un mondo Sine Requie nuovo** (anche con The Forge o senza usare il Setup): *Gestione moduli* → attiva il Quickstart. Il Cartomante attivo riceve la domanda «Preparare questo mondo per Per la vita di un amico?». Senza conferma non cambia nulla; la domanda non si ripete e il comando resta in *Impostazioni → Sine Requie Quickstart → Prepara il mondo*.
2. **Dal Setup di Foundry**: *Game Worlds → Create World*, avventura «Per la vita di un amico (mondo pronto)», sistema Sine Requie. Al primo ingresso del Cartomante il mondo si completa da solo (una volta sola).

**Ambientazione.** La preparazione e l’importazione propongono quella dell’avventura con la casella già spuntata; senza spunta resta quella del mondo.

**Mondo già usato.** In un mondo con contenuti o partite il Quickstart non propone nulla: il comando spiega perché e rimanda all’importazione ordinaria dal compendio dell’avventura. Nessun documento esistente viene sovrascritto, nessuna scena attivata e nessun personaggio assegnato.

**Benvenuto e Regia.** Ogni giocatore vede il diario «Benvenuto» **una sola volta**, all'ingresso (anche se si collega prima del Cartomante e anche dopo una reimportazione dell'avventura), poi lo ritrova nel Diario. Il diario «Regia» è **riservato al Cartomante** e contiene le prime istruzioni.

**Personaggi e scene.** I quattro personaggi giocanti ci sono già, ma **l'assegnazione ai giocatori è manuale** (Permessi → Proprietario): nessun personaggio è assegnato da solo. Preparando il mondo si attiva «La mappa del viaggio»; le altre scene le attivi tu.

**Modulo obbligatorio solo nel mondo creato dal Setup.** Foundry rende obbligatorio il modulo nei mondi creati dal Setup con il Quickstart: la casella in *Gestione moduli* resta bloccata. Nei mondi preparati attivando il modulo resta facoltativo: disattivandolo i documenti importati restano nel mondo.


## Quickstart facoltativo · «Un compito semplicissimo»

Modulo **separato e facoltativo** (`sine-requie-quickstart-compito` 0.2.1) che prepara un mondo nuovo in ambientazione Soviet con l’avventura «Un compito semplicissimo»: quattro personaggi pregenerati, diari per giocatori e Cartomante e scene. Richiede il sistema 0.2.4 e il modulo Tarocchi.

| Elemento | URL |
|---|---|
| Manifest | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-compito/quickstart-compito.json` |
| Pacchetto (0.2.1) | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-compito-0.2.1/sine-requie-quickstart-compito-0.2.1.zip` |

Si installa e si prepara come il Quickstart precedente: dal Setup alla creazione del mondo, oppure attivando il modulo in un mondo Sine Requie nuovo. Se sono attivi entrambi i Quickstart, una sola domanda fa scegliere l’avventura. I personaggi non sono assegnati ai giocatori e nessuna scena viene attivata da sola.

## Quickstart facoltativo · «Una famiglia tranquilla»

Modulo **separato e facoltativo** (`sine-requie-quickstart-famiglia` 0.1.1). IV Reich, 1957: a Vier i Mueller coltivano la terra. Personaggi, diari, carta di Vier e cortile dei Mueller. Richiede il sistema 0.2.4 e il modulo Tarocchi.

| Elemento | URL |
|---|---|
| Manifest | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-famiglia/quickstart-famiglia.json` |
| Pacchetto (0.1.1) | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-famiglia-0.1.1/sine-requie-quickstart-famiglia-0.1.1.zip` |

Si installa e si prepara come i Quickstart precedenti.

## Quickstart facoltativo · «Il fantasma della strega»

Modulo **separato e facoltativo** (`sine-requie-quickstart-strega` 0.1.5). Sanctum Imperium, marzo 1957: quattro personaggi, regia completa, undici luoghi, quattro scene e documenti da consegnare. Richiede il sistema 0.2.0 e il modulo Tarocchi.

| Elemento | URL |
|---|---|
| Manifest | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-strega/quickstart-strega.json` |
| Pacchetto (0.1.5) | `https://github.com/J3tr0/foundry-sine-requie-releases/releases/download/quickstart-strega-0.1.5/sine-requie-quickstart-strega-0.1.5.zip` |

Si installa e si prepara come i Quickstart precedenti.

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

Per tornare dalla 0.2.7 alla 0.2.6 usa la release `sistema-0.2.6` e ripristina il backup del mondo fatto prima dell’aggiornamento.

Per tornare dalla 0.2.6 alla 0.2.5 usa la release `sistema-0.2.5` e ripristina il backup del mondo fatto prima dell’aggiornamento.

Per tornare dalla 0.2.5 alla 0.2.4 usa la release `sistema-0.2.4` e ripristina il backup del mondo fatto prima dell’aggiornamento.

Per tornare dalla 0.2.4 alla 0.2.3 usa la release `sistema-0.2.3`, rimetti i Quickstart precedenti e ripristina il backup del mondo fatto prima dell’aggiornamento.

Per tornare dalla 0.2.3 alla 0.2.2 usa la release `sistema-0.2.2` e ripristina il backup del mondo fatto prima dell’aggiornamento.

Per tornare dalla 0.2.2 alla 0.2.1 usa la release `sr-0.2.1_tarocchi-0.1.2` e ripristina il backup del mondo fatto prima dell’aggiornamento.

Per tornare dalla 0.2.1 alla 0.2.0 usa la release `sr-0.2.0_tarocchi-0.1.2` e ripristina il backup del mondo fatto prima dell’aggiornamento. I Quickstart attuali restano validi.

Per tornare dalla 0.2.0 alla 0.1.17 usa la release `sr-0.1.17_tarocchi-0.1.2` e ripristina il backup del mondo fatto prima dell’aggiornamento. I Quickstart 0.1.5 e 0.1.2 richiedono la 0.2.0: con la 0.1.17 servono le versioni 0.1.4 e 0.1.1.

Per tornare a una versione stabile precedente (o all'ultima beta) scarica lo ZIP dalla sua release versionata, verifica l'impronta con `SHA256SUMS.txt` e installalo manualmente al posto della versione attuale (prima il modulo, poi il sistema), con Foundry chiuso e un backup dei dati.

## Attribuzioni

Progetto amatoriale **non ufficiale**, senza affiliazione con gli autori o gli editori di *Sine Requie Anno XIII*. Il nome del gioco, l'ambientazione e i testi del manuale appartengono ai rispettivi titolari; i pacchetti richiedono il manuale per giocare e ne riportano solo riferimenti di pagina e sintesi funzionali alle regole.

Le illustrazioni dei pacchetti sono state prodotte nell'ambito di questo progetto e la loro distribuzione in questi pacchetti è autorizzata dal titolare del progetto. I font sono distribuiti con le rispettive licenze (SIL OFL 1.1, Apache 2.0), incluse accanto ai file. Per il resto non è indicata alcuna licenza: non è concesso alcun permesso di riuso al di fuori dell'uso dei pacchetti in Foundry VTT.
