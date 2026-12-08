# ANIM — Automatic Network Interface Management

**Gestisci automaticamente le schede di rete di Windows attraverso operazioni pianificate.**

ANIM è un'applicazione Windows Batch progettata per automatizzare l'attivazione e la disattivazione delle interfacce di rete.

Permette di configurare fino a dieci schede di rete e pianificarne la disattivazione e la riattivazione a orari prestabiliti. Include inoltre un'attività di riavvio settimanale forzato e una raccolta di utility per il monitoraggio, la generazione dei LOG e la manutenzione dell'installazione.

Il progetto è particolarmente utile in ambito aziendale, dove può essere necessario mantenere i computer accesi durante la notte gestendone automaticamente la connettività di rete.

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)

---

## Indice

- [Introduzione](#introduzione)
- [Caratteristiche principali](#caratteristiche-principali)
- [Come funziona ANIM](#come-funziona-anim)
- [Requisiti di sistema](#requisiti-di-sistema)
- [Download](#download)
- [Installazione](#installazione)
- [Rilevamento delle schede di rete](#rilevamento-delle-schede-di-rete)
- [Configurazione](#configurazione)
- [Installazione delle operazioni pianificate](#installazione-delle-operazioni-pianificate)
- [Utilizzo di una piattaforma RMM](#utilizzo-di-una-piattaforma-rmm)
- [Configurazione del risparmio energetico](#configurazione-del-risparmio-energetico)
- [Servizi automatizzati](#servizi-automatizzati)
  - [DisableNetwork.bat](#disablenetworkbat)
  - [EnableNetwork.bat](#enablenetworkbat)
  - [ForcedReboot.bat](#forcedrebootbat)
- [Utility](#utility)
  - [LogGenerator.cmd](#loggeneratorcmd)
  - [TemporaryFileRemove.bat](#temporaryfileremovebat)
  - [Oops.bat](#oopsbat)
  - [Uninstall.bat](#uninstallbat)
- [Strumenti aggiuntivi](#strumenti-aggiuntivi)
- [Riepilogo dell'installazione](#riepilogo-dellinstallazione)
- [Installazione in ambiente di dominio](#installazione-in-ambiente-di-dominio)
- [Risoluzione dei problemi](#risoluzione-dei-problemi)
- [Problemi conosciuti](#problemi-conosciuti)
- [Informazioni sul progetto](#informazioni-sul-progetto)
- [Licenza](#licenza)

---

## Introduzione

ANIM è l'acronimo di **Automatic Network Interface Management**.

Si tratta di un'applicazione Windows Batch che gestisce automaticamente le interfacce di rete selezionate in base a una pianificazione prestabilita.

La configurazione originale prevede i seguenti orari:

| Operazione | Pianificazione predefinita |
|---|---|
| Disattivazione delle schede di rete | Tutti i giorni alle 21:00 |
| Attivazione delle schede di rete | Tutti i giorni alle 06:30 |
| Riavvio forzato del sistema | Ogni sabato alle 16:00 |

Tutti e tre gli orari possono essere personalizzati.

Lo scopo di ANIM è consentire a un computer di rimanere acceso durante la notte, disabilitando le interfacce di rete selezionate.

Questa soluzione può risultare utile negli ambienti in cui i computer devono rimanere disponibili per operazioni locali, senza mantenere necessariamente la connettività di rete al di fuori dell'orario lavorativo.

## Caratteristiche principali

- Gestione automatizzata delle interfacce di rete.
- Supporto per un massimo di dieci schede di rete.
- Rilevamento delle interfacce tramite `netsh` di Windows.
- Disattivazione e riattivazione pianificata della rete.
- Riavvio settimanale forzato del sistema.
- Creazione automatica delle attività tramite Utilità di pianificazione di Windows.
- Compatibilità con piattaforme RMM.
- Generazione di LOG diagnostici dettagliati.
- Esecuzione manuale dei servizi principali.
- Annullamento di un riavvio pianificato.
- Utility per la disinstallazione.
- Collegamenti rapidi agli strumenti di gestione di Windows.

## Come funziona ANIM

ANIM è composto da diversi file Batch e CMD.

I componenti principali sono:

| File | Funzione |
|---|---|
| `ShowInterface.bat` | Visualizza e salva l'elenco delle schede di rete installate |
| `Configuration.cmd` | Definisce quali schede di rete devono essere gestite |
| `ALWAYS ON.bat` | Installa le operazioni pianificate |
| `DisableNetwork.bat` | Disabilita le schede di rete configurate |
| `EnableNetwork.bat` | Abilita le schede di rete configurate |
| `ForcedReboot.bat` | Riavvia il computer |
| `LogGenerator.cmd` | Genera i LOG diagnostici |
| `TemporaryFileRemove.bat` | Rimuove i file temporanei e i LOG |
| `Oops.bat` | Annulla uno spegnimento o un riavvio pianificato |
| `Uninstall.bat` | Rimuove ANIM e le relative operazioni pianificate |

L'applicazione utilizza principalmente strumenti già integrati in Windows:

- `NETSH`
- `SCHTASKS`
- `SHUTDOWN`
- `TIMEOUT`
- `FSUTIL`

## Requisiti di sistema

- Microsoft Windows.
- Privilegi di amministratore per l'installazione e la gestione delle interfacce di rete.
- Almeno un'interfaccia di rete.
- Utilità di pianificazione di Windows.
- Directory di installazione `C:\ANIM`.

Per i computer che devono rimanere operativi durante la notte, è necessario configurare le opzioni di risparmio energetico affinché il sistema operativo non entri in sospensione durante le operazioni pianificate.

## Download

Il pacchetto originale ANIM 1.0 è disponibile sul sito del progetto.

| Proprietà | Valore |
|---|---|
| Progetto | ANIM |
| Versione | 1.0 |
| Lingua | Inglese |
| Archivio | `ANIM 1.0.zip` |
| Dimensione | 7.670 byte |
| MD5 | `bbe5a6aefbc68279a604461e26bec052` |
| Licenza | CC BY-NC-SA 4.0 |

[Scarica ANIM](https://www.ware.altervista.org/)

[Articolo originale del progetto](https://ilfavolosomondodileo.wordpress.com/2026/02/14/usiamo-anim-per-gestire-automaticamente-le-schede-di-rete/)

## Installazione

Scarica l'archivio ed estrai il suo contenuto direttamente nella directory principale dell'unità `C:`.

Il percorso di installazione previsto è:

```text
C:\ANIM
```

La struttura risultante sarà la seguente:

```text
C:\ANIM
│
├── UTILITY
│   ├── ncpa.cpl
│   ├── powercfg.cpl
│   └── taskschd.msc
│
├── ALWAYS ON.bat
├── DisableNetwork.bat
├── EnableNetwork.bat
├── ForcedReboot.bat
├── Oops.bat
├── ShowInterface.bat
├── TemporaryFileRemove.bat
├── Uninstall.bat
├── Configuration.cmd
└── LogGenerator.cmd
```

I file svolgono funzioni differenti e devono rimanere all'interno della directory di installazione.

## Rilevamento delle schede di rete

Prima di configurare ANIM è necessario identificare le interfacce di rete installate nel computer.

Esegui:

```batch
ShowInterface.bat
```

Lo script esegue:

```batch
@ECHO OFF

TITLE ShowInterface

COLOR 02

CLS

netsh interface show interface

netsh interface show interface > ShowInterface.txt

PAUSE

EXIT
```

Il comando:

```batch
netsh interface show interface
```

visualizza le interfacce di rete disponibili, indicando lo stato amministrativo, lo stato della connessione, il tipo e il nome.

L'output viene inoltre salvato nel file:

```text
C:\ANIM\ShowInterface.txt
```

Questo file consente di consultare più facilmente le interfacce disponibili e decidere quali dovranno essere gestite automaticamente da ANIM.

Puoi anche aprire il pannello Connessioni di rete di Windows eseguendo:

```batch
ncpa.cpl
```

## Configurazione

Apri il file `Configuration.cmd` con Blocco note o Notepad++.

Il file contiene dieci variabili che identificano le interfacce di rete gestite da ANIM.

```batch
SET INTERFACE01=

SET INTERFACE02=

SET INTERFACE03=

SET INTERFACE04=

SET INTERFACE05=

SET INTERFACE06=

SET INTERFACE07=

SET INTERFACE08=

SET INTERFACE09=

SET INTERFACE10=
```

Inserisci i nomi esatti visualizzati da `ShowInterface.bat`.

Ad esempio:

```batch
SET INTERFACE01=Ethernet

SET INTERFACE02=Ethernet 2

SET INTERFACE03=Ethernet 3

SET INTERFACE04=Wi-Fi

SET INTERFACE05=vEthernet (Ethernet 2)

SET INTERFACE06=vEthernet (Ethernet)

SET INTERFACE07=vEthernet (Ethernet 3)

SET INTERFACE08=vEthernet (Wi-Fi)

SET INTERFACE09=

SET INTERFACE10=
```

### Regole di configurazione

- I nomi delle interfacce devono corrispondere esattamente a quelli riportati da Windows.
- Non racchiudere i nomi delle interfacce tra virgolette.
- È possibile utilizzare gli spazi.
- Le variabili non utilizzate devono rimanere vuote.
- È possibile configurare fino a dieci interfacce.

Per facilitare l'identificazione delle schede di rete, è consigliabile mantenere lo stesso ordine utilizzato da `ShowInterface.bat`.

Ad esempio, se l'elenco mostra `vEthernet (Ethernet 2)` prima di `vEthernet (Ethernet)`, mantieni lo stesso ordine nel file di configurazione.

## Installazione delle operazioni pianificate

ANIM utilizza l'Utilità di pianificazione di Windows per eseguire automaticamente i propri servizi.

Lo script di installazione crea tre attività pianificate:

| Nome attività | Eseguibile | Frequenza | Orario predefinito |
|---|---|---|---|
| `EnableNetwork` | `EnableNetwork.bat` | Giornaliera | 06:30 |
| `DisableNetwork` | `DisableNetwork.bat` | Giornaliera | 21:00 |
| `ForcedReboot` | `ForcedReboot.bat` | Settimanale, sabato | 16:00 |

I comandi originali utilizzati per l'installazione sono:

```batch
SCHTASKS /Create /RU "DOMINIO\Administrator" /RP "password" /SC DAILY /TN "EnableNetwork" /TR "C:\ANIM\EnableNetwork.bat" /ST 06:30 /F /RL HIGHEST

SCHTASKS /Create /RU "DOMINIO\Administrator" /RP "password" /SC DAILY /TN "DisableNetwork" /TR "C:\ANIM\DisableNetwork.bat" /ST 21:00 /F /RL HIGHEST

SCHTASKS /Create /RU "DOMINIO\Administrator" /RP "password" /SC WEEKLY /D SAT /TN "ForcedReboot" /TR "C:\ANIM\ForcedReboot.bat" /ST 16:00 /F /RL HIGHEST
```

Sostituisci:

- `DOMINIO\Administrator` con l'account amministrativo appropriato.
- `password` con la password del relativo account.
- Gli orari di esecuzione con quelli desiderati.

Per un computer non appartenente a un dominio, specifica il nome dell'account locale appropriato.

Il parametro `/F` consente di sostituire un'attività già esistente con lo stesso nome.

Il parametro `/RL HIGHEST` richiede il massimo livello di privilegi disponibile.

Esegui lo script di installazione almeno una volta utilizzando un account dotato di privilegi amministrativi.

### Script di installazione: ALWAYS ON.bat

Se non utilizzi una piattaforma RMM, crea un file Batch denominato:

```text
ALWAYS ON.bat
```

Inserisci al suo interno i tre comandi `SCHTASKS` mostrati in precedenza.

Esegui il file una volta con i privilegi di amministratore.

Eseguendolo nuovamente, le attività pianificate esistenti verranno sostituite. Questa possibilità è utile quando desideri modificare gli orari senza dover ricreare manualmente ogni attività.

## Utilizzo di una piattaforma RMM

ANIM può essere distribuito attraverso una piattaforma RMM (Remote Monitoring and Management).

L'articolo originale descrive un'implementazione attraverso NinjaOne.

Crea uno script Batch utilizzando le seguenti impostazioni:

| Proprietà | Valore |
|---|---|
| Nome | ALWAYS ON |
| Descrizione | MANAGES NETWORK INTERFACES |
| Linguaggio | Batch |
| Sistema operativo | Windows |
| Architettura | Tutte |
| Esegui come | Sistema |
| Variabili dello script | Nessuna |
| Parametri | Nessuno |

Inserisci nello script i tre comandi per la creazione delle attività pianificate.

La piattaforma RMM potrà quindi eseguire l'installazione da remoto sul computer di destinazione.

Questa soluzione è particolarmente utile quando ANIM deve essere distribuito su più computer in un ambiente aziendale.

La stessa installazione può essere eseguita anche senza un RMM, utilizzando il file `ALWAYS ON.bat`.

## Configurazione del risparmio energetico

ANIM si affida all'Utilità di pianificazione di Windows. Se il computer entra in sospensione, le operazioni pianificate potrebbero non essere eseguite agli orari previsti.

Questo aspetto è particolarmente importante per i computer portatili, nei quali la chiusura del coperchio può attivare automaticamente la sospensione.

Apri le impostazioni di risparmio energetico di Windows eseguendo:

```batch
powercfg.cpl
```

### Computer fissi

Configura il piano di risparmio energetico attivo affinché:

- Il computer non entri mai in sospensione.
- Le operazioni pianificate possano essere eseguite mentre il computer rimane acceso.

Verifica inoltre il comportamento dei pulsanti di alimentazione e disabilita l'avvio rapido, se richiesto dalla procedura di installazione.

### Computer portatili

Configura il notebook affinché la chiusura del coperchio non provochi la sospensione del sistema.

Questa impostazione è particolarmente importante quando il portatile viene utilizzato con una docking station e deve rimanere operativo durante la notte.

Considera che un notebook che non entra in sospensione consuma più energia e potrebbe generare ulteriore calore.

Prima di trasportare il computer all'interno di uno zaino o di un altro spazio chiuso, ripristina le impostazioni di risparmio energetico appropriate.

## Servizi automatizzati

### DisableNetwork.bat

Questo script disabilita tutte le interfacce di rete specificate nel file `Configuration.cmd`.

L'operazione principale viene eseguita attraverso il comando:

```batch
netsh interface set interface name="NOME_INTERFACCIA" admin=DISABLED
```

Lo script:

1. Carica il file `Configuration.cmd`.
2. Verifica che le interfacce configurate esistano.
3. Avvia la procedura di generazione dei LOG, se disponibile.
4. Elabora le interfacce configurate.
5. Visualizza lo stato corrente delle schede di rete.
6. Disabilita ogni interfaccia selezionata.
7. Registra la conclusione dell'operazione.

Lo script contiene anche una sezione dedicata alla gestione degli errori.

Se `Configuration.cmd` non è disponibile oppure una delle interfacce specificate non viene trovata, viene visualizzato un messaggio di errore che identifica il problema.

L'implementazione originale visualizza anche i riferimenti per contattare l'amministratore di rete.

### EnableNetwork.bat

Questo script esegue l'operazione inversa.

Abilita tutte le interfacce di rete specificate nel file `Configuration.cmd`.

Il comando principale è:

```batch
netsh interface set interface name="NOME_INTERFACCIA" admin=ENABLED
```

Il flusso di esecuzione è simile a quello di `DisableNetwork.bat`:

1. Carica la configurazione.
2. Verifica che le interfacce configurate esistano.
3. Avvia la generazione dei LOG, se disponibile.
4. Elabora le interfacce selezionate.
5. Abilita ogni interfaccia.
6. Registra la conclusione dell'operazione.

Entrambi gli script possono essere eseguiti manualmente.

Per farlo, utilizza un account amministrativo e seleziona **Esegui come amministratore** dal menu contestuale di Windows.

### ForcedReboot.bat

Questo script esegue il riavvio pianificato del sistema.

L'implementazione originale è:

```batch
@ECHO OFF

TITLE Reboot

COLOR 02

CLS

CD C:\ANIM

CALL Configuration.cmd

shutdown /r /t 300 /d p:5:19 /c "YOUR COMPUTER WILL RESTART IN 5 MINUTES"
```

Il comando:

```batch
shutdown /r /t 300 /d p:5:19 /c "YOUR COMPUTER WILL RESTART IN 5 MINUTES"
```

utilizza i seguenti parametri:

| Parametro | Funzione |
|---|---|
| `/r` | Riavvia il computer |
| `/t 300` | Imposta un conto alla rovescia di 300 secondi |
| `/d p:5:19` | Specifica un motivo di riavvio pianificato |
| `/c` | Visualizza un messaggio che descrive il motivo del riavvio |

Windows considera un timeout positivo come implicante il comportamento di chiusura forzata delle applicazioni attraverso `/f`.

L'utente dispone quindi di cinque minuti per salvare i documenti aperti e chiudere le applicazioni prima del riavvio.

La pianificazione predefinita prevede l'esecuzione ogni sabato alle 16:00.

## Utility

### LogGenerator.cmd

`LogGenerator.cmd` è un'utility diagnostica che genera file di LOG contenenti informazioni su ANIM e sull'ambiente Windows.

Può essere richiamato da altri script Batch o CMD.

Esempio:

```batch
IF EXIST LogGenerator.cmd CALL LogGenerator.cmd START DisableNetwork
```

Il parametro specificato durante la chiamata diventa il titolo di una sezione all'interno del LOG generato.

Ad esempio:

```batch
CALL LogGenerator.cmd START EnableNetwork
```

Il LOG conterrà la seguente intestazione:

```text
START EnableNetwork
```

I file vengono salvati nella directory:

```text
C:\ANIM\LOG
```

Ogni file viene identificato attraverso il seguente formato:

```text
YYYYMMDD.log
```

Ad esempio:

```text
20260210.log
```

Il LOG contiene:

- Data e ora dell'operazione.
- Descrizione del processo in esecuzione.
- Variabili di configurazione di ANIM.
- Variabili d'ambiente di Windows.
- Stato corrente delle interfacce di rete configurate.
- Informazioni tecniche sulle schede di rete.
- Informazioni sulle operazioni pianificate.
- Informazioni sulla configurazione di rete ottenute attraverso `ipconfig /all`.

L'utility interroga inoltre le seguenti attività pianificate:

- `DisableNetwork`
- `EnableNetwork`
- `ForcedReboot`

#### Gestione della generazione dei LOG

Gli script principali richiamano `LogGenerator.cmd` soltanto quando il file è disponibile.

Ad esempio:

```batch
IF EXIST LogGenerator.cmd CALL LogGenerator.cmd START EnableNetwork
```

Se non desideri generare LOG, puoi eliminare o rinominare `LogGenerator.cmd`.

L'implementazione originale genera informazioni diagnostiche durante la normale esecuzione. Un errore che si verifica prima dell'avvio della procedura di logging potrebbe non produrre alcun file di LOG.

#### Sezioni personalizzate

Il testo specificato durante la chiamata a `LogGenerator.cmd` viene utilizzato come intestazione della sezione.

Esempi:

```batch
CALL LogGenerator.cmd START DisableNetwork

CALL LogGenerator.cmd START EnableNetwork

CALL LogGenerator.cmd EXAMPLE
```

L'implementazione originale supporta intestazioni di lunghezza elevata, suddividendole in righe da un massimo di 100 caratteri.

### TemporaryFileRemove.bat

Questa utility consente di eliminare i file temporanei e i dati di LOG.

I comandi originali sono:

```batch
@ECHO OFF

TITLE TemporaryFileRemove

COLOR 02

CLS

IF EXIST ShowInterface.txt DEL /Q ShowInterface.txt

IF EXIST LOG RMDIR /S /Q LOG
```

Vengono eliminati:

- `ShowInterface.txt`
- La directory `LOG` e tutto il suo contenuto.

Lo script non richiede alcuna conferma prima di eliminare i file.

Non sono necessari privilegi di amministratore.

### Oops.bat

`Oops.bat` permette di annullare uno spegnimento o un riavvio di Windows già pianificato.

Il comando principale è:

```batch
shutdown /a
```

Se è già stato avviato un conto alla rovescia per il riavvio, eseguire questo script consente di tentare di interromperlo.

Esempio:

```batch
@ECHO OFF

TITLE Oops

COLOR 02

CLS

shutdown /a
```

Quando l'annullamento riesce, Windows visualizza una notifica.

### Uninstall.bat

`Uninstall.bat` si occupa di rimuovere ANIM dal computer.

La procedura di disinstallazione:

1. Elimina l'attività pianificata `DisableNetwork`.
2. Elimina l'attività pianificata `EnableNetwork`.
3. Elimina l'attività pianificata `ForcedReboot`.
4. Elimina la directory `C:\ANIM`.

Lo script originale definisce i nomi delle attività attraverso alcune variabili:

```batch
SET TASK01=DisableNetwork

SET TASK02=EnableNetwork

SET TASK03=ForcedReboot

SET TASK04=
SET TASK05=
SET TASK06=
SET TASK07=
SET TASK08=
SET TASK09=
SET TASK10=
```

Se necessario, è possibile specificare ulteriori nomi di attività nelle variabili rimanenti.

#### Procedura di disinstallazione

Prima di eseguire il programma di disinstallazione:

1. Copia o sposta `Uninstall.bat` al di fuori di `C:\ANIM`.
2. Apri il menu contestuale del file.
3. Seleziona **Esegui come amministratore**.
4. Attendi il completamento della disinstallazione.
5. Elimina manualmente la copia residua di `Uninstall.bat`.

Lo script deve essere eseguito al di fuori della directory di installazione perché durante l'esecuzione elimina `C:\ANIM`.

Sono necessari i privilegi di amministratore per rimuovere correttamente le attività pianificate.

## Strumenti aggiuntivi

La directory `UTILITY` contiene tre collegamenti agli strumenti di gestione di Windows.

```text
C:\ANIM\UTILITY
│
├── ncpa.cpl
├── powercfg.cpl
└── taskschd.msc
```

| File | Funzione |
|---|---|
| `ncpa.cpl` | Apre Connessioni di rete |
| `powercfg.cpl` | Apre Opzioni risparmio energia |
| `taskschd.msc` | Apre Utilità di pianificazione |

Questi strumenti consentono di accedere rapidamente alle impostazioni di Windows utilizzate da ANIM.

## Riepilogo dell'installazione

Segui questi passaggi per installare ANIM su un computer Windows non appartenente a un dominio.

1. Scarica `ANIM 1.0.zip`.
2. Estrai l'archivio in `C:\`.
3. Esegui `ShowInterface.bat`.
4. Consulta l'elenco delle interfacce rilevate.
5. Modifica `Configuration.cmd`.
6. Inserisci i nomi delle schede di rete da gestire.
7. Modifica `ALWAYS ON.bat` configurando le credenziali dell'account e gli orari di esecuzione.
8. Configura le opzioni di risparmio energetico di Windows per impedire la sospensione durante le operazioni pianificate.
9. Esegui `ALWAYS ON.bat` come amministratore.

ANIM è ora installato.

Puoi eseguire manualmente i seguenti script con privilegi di amministratore:

- `DisableNetwork.bat`
- `EnableNetwork.bat`
- `ForcedReboot.bat`

In alternativa, attendi che vengano eseguiti automaticamente dalle attività pianificate.

## Installazione in ambiente di dominio

Quando ANIM viene utilizzato in ambito aziendale su computer appartenenti a un dominio, la procedura di installazione può essere gestita da remoto dal reparto IT.

Procedura consigliata:

1. Scarica `ANIM 1.0.zip` sul computer del reparto IT.
2. Estrai l'archivio.
3. Copia la directory `ANIM` in `C:\` sul computer di destinazione.
4. Esegui `ShowInterface.bat` sul computer del dipendente.
5. Configura `Configuration.cmd` specificando le interfacce di rete da gestire.
6. Prepara lo script di installazione `ALWAYS ON`.
7. Configura l'account amministrativo e gli orari di esecuzione.
8. Configura le opzioni di risparmio energetico del computer.
9. Distribuisci ed esegui lo script di installazione con privilegi amministrativi.

Se disponi di una piattaforma RMM, utilizzala per distribuire lo script da remoto.

In alternativa, esegui `ALWAYS ON.bat` direttamente sul computer di destinazione.

Le attività pianificate potranno successivamente essere gestite attraverso l'Utilità di pianificazione di Windows.

## Risoluzione dei problemi

### ANIM non riesce a gestire automaticamente le schede di rete

Verifica che:

- L'account specificato nello script di installazione disponga dei privilegi di amministratore.
- La password dell'account sia corretta.
- Lo script di installazione sia stato eseguito almeno una volta con privilegi amministrativi.
- Le attività pianificate siano state create correttamente.
- I nomi delle interfacce configurate corrispondano a quelli rilevati da Windows.

### La mattina le schede di rete rimangono disabilitate

Controlla le opzioni di risparmio energetico di Windows.

Il computer non deve entrare in sospensione prima dell'esecuzione dell'attività pianificata `EnableNetwork`.

Verifica anche le impostazioni dell'avvio rapido se il computer non si comporta come previsto.

### Vengono visualizzati errori durante l'avvio di DisableNetwork.bat o EnableNetwork.bat

Assicurati che `ALWAYS ON.bat` sia stato eseguito almeno una volta con privilegi di amministratore.

Le attività pianificate devono essere create con i permessi appropriati.

### Una scheda di rete non viene trovata

Esegui:

```batch
ShowInterface.bat
```

Confronta i nomi visualizzati con quelli presenti nel file:

```text
Configuration.cmd
```

Correggi eventuali differenze di digitazione, spazi mancanti o nomi errati.

## Problemi conosciuti

### L'ultimo carattere di chiusura non viene visualizzato

L'articolo originale documenta un problema di visualizzazione che interessa i nomi delle interfacce di rete terminanti con una parentesi chiusa.

Ad esempio:

```text
vEthernet (Ethernet)
```

In alcuni blocchi di comandi Batch, il carattere finale `)` potrebbe non essere visualizzato correttamente nell'output della console.

L'articolo analizza la struttura dei relativi blocchi `IF` e spiega come riprodurre il problema.

### Uscita inaspettata

Il progetto originale documenta un problema relativo all'uscita inaspettata del programma in una sezione separata dedicata alla risoluzione dei problemi.

Per ulteriori dettagli, consulta l'articolo originale.

## Informazioni sul progetto

**Progetto:** ANIM — Automatic Network Interface Management  
**Versione:** 1.0  
**Autore:** Leonardo Pumo  
**Sito web:** [Il Favoloso Mondo di Leo](https://ilfavolosomondodileo.wordpress.com/)  
**Articolo:** [Usiamo ANIM per gestire automaticamente le schede di rete](https://ilfavolosomondodileo.wordpress.com/2026/02/14/usiamo-anim-per-gestire-automaticamente-le-schede-di-rete/)

---

## Licenza

ANIM © 2026 Leonardo Pumo viene distribuito con licenza:

**Creative Commons Attribuzione - Non commerciale - Condividi allo stesso modo 4.0 Internazionale (CC BY-NC-SA 4.0).**

[Consulta il testo integrale della licenza](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)
