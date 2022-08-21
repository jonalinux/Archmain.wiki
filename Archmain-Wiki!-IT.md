# Wiki di Archmain! ![](https://github.com/SlavkoPekaric/Country-Flags-Responsive-CSS-Sprite/blob/master/img/separate/it.png?raw=true)

**Archmain** è uno script di manutenzione per il sistema **Arch Linux**. Ciò ti consente di installare sia i pacchetti ufficiali che i pacchetti **AUR**, aggiornare tutti i pacchetti, aggiornare anche l'elenco dei mirror e ripristinare i pacchetti danneggiati.

La Gui scritta in Python mostra una comoda dashboard per l'utente, dove controllare lo stato del sistema.
Il controllo automatico all'avvio del sistema è ogni 60 min.

![Screenshot from 2022-08-21 12-45-07](https://user-images.githubusercontent.com/103053714/185791906-bd1fd241-946c-424f-bfca-928edbf2da6d.png)






## Terminali compatibili
Archmain è compatibile con i seguenti terminali:

* T1 = "gnome-terminal"
* T2 = "konsole"
* T3 = "xfce4-terminal"
* T4 = "kgx"
* T5 = "lxterminal"
* T6 = "alacritty"
* T7 = "mate-terminal"
* T8 = "deepin-terminal"
* T9 = "qterminal"
* T10 = "terminator"
* T11 = "tilix"
* T12 = "xterm"

## Dipendenze

* sviluppo di base
* idiota
* wget
* tc
* Pikaur
* libnotificare
* pacman-contrib
* downgrade
*reflector

## GUI


### Console grafica
L'area dell'elenco in cui vengono caricate le informazioni relative agli aggiornamenti disponibili, vengono anche fornite altre informazioni di stato varie. L'area della console e' solo in uscita quindi di lettura, non e' dunque possibile interagire in scrittura.

### Informazioni sul sistema
informazioni su alcuni dati di sistema come la versione corrente del kernel, il numero di pacchetti installati, la memoria RAM in uso, lo spazio su disco in uso, la quantità di cache, la presenza di pacchetti orfani, ecc.

### Impostazioni
Alcune impostazioni come l'opzione Ritardo: è possibile impostare un ritardo in minuti per la verifica degli aggiornamenti e la notifica, il valore standard è 60 minuti.

### Pulsanti Installa
È possibile installare Tutti gli aggiornamenti tramite il pulsante Installa o solo i pacchetti tramite Pacman senza AUR tramite il pulsante Escludi AUR.

### Mirrorlist
è possibile aggiornare la lista dei mirror tramite il pulsante mirrorlist.

![Schermata del 2022-08-06 23-19-57](https://user-images.githubusercontent.com/103053714/183267704-c9004b26-8ee0-4acb-a76a-a45c62cbe360.png)

### Reflector
Aggiorna l'elenco degli specchi utilizzando l'opzione riflettore inserendo il paese nell'apposito campo.
Selezionare i mirror HTTP/HTTPS sincronizzati nelle ultime 12 ore e localizzati in base al Paese scelto e sovrascrivere il file /etc/pacman.d/mirrorlist con i risultati.


### Check now
è possibile verificare manualmente la presenza di nuovi aggiornamenti tramite il pulsante verifica ora.

### Rollback
E' possibile effettuare il rollback di ogni singolo pacchetto digitando il nome nel form di rollback, l'elenco delle possibili scelte tra quelli locali e ufficiali verrà caricato dal server archivio di Arch Linux.

![Schermata del 2022-08-06 23-18-44](https://user-images.githubusercontent.com/103053714/183267685-393d9f2d-a5b1-41bb-b36a-15f80c256af3.png)

last update
ogni volta che viene eseguito un aggiornamento viene scritto un log con gli ultimi aggiornamenti eseguiti.


### Cancella pulsanti
È possibile gestire la manutenzione del sistema Arch Linux pulendo Cache e Pacchetti orfani.


### Installazione del pacchetto
E' possibile installare sia i pacchetti AUR che Pacman digitando nel form di ricerca il nome esatto del pacchetto esistente ad esempio "google-chrome"

![Schermata del 2022-08-06 23-30-09](https://user-images.githubusercontent.com/103053714/183267894-a50fc630-0440-4e12-8198-5e93b4985629.png)



## Installa

- git clone https://github.com/JonathanSanfilippo/Archmain.git
- cd Archmain-main
- chmod +x ./install.sh
- ./install.sh

## Disinstalla
- chmod +x ./uninstall
- ./uninstall