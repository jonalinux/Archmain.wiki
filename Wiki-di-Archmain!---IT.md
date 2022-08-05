# Wiki di Archmain! ![](https://github.com/SlavkoPekaric/Country-Flags-Responsive-CSS-Sprite/blob/master/img/separate/it.png?raw=true)


** Archmain ** è uno script di notifica di aggiornamento per la distribuzione ** Arch Linux **, che consente di installare sia i pacchetti Arch che i pacchetti ** AUR **.

Lo script scritto nella shell si avvia all'accensione del sistema tramite la funzione di autostart, con un consumo inferiore a 600kb di memoria ram, rimane in loop controllando aggiornamenti ogni 60 secondi e invia eventuali notifiche tramite libnotify per segnalare vari aggiornamenti. . Lo script refresh.sh scrive tutte le informazioni necessarie per la GUI.

![Screenshot from 2022-08-05 16-29-07](https://user-images.githubusercontent.com/103053714/183110725-88c4e183-3760-40f2-a864-294324a5de3a.png)

![Screenshot from 2022-08-05 16-33-34](https://user-images.githubusercontent.com/103053714/183111680-45f16c2e-4753-4d7b-b065-5f5c980dec68.png)




## Terminali compatibili
Archmain e' compatibile con i seguenti terminali:

* T1="gnome-terminal"
* T2="konsole"
* T3="xfce4-terminal"
* T4="kgx"
* T5="lxterminal"
* T6="alacritty"
* T7="mate-terminal"
* T8="deepin-terminal"
* T9="qterminal"
* T10="terminator"
* T11="tilix"
* T12="xterm"

## Dipendenze

* base-devel
* git
* wget
* tk
* pikaur
* libnotify
* pacman-contrib

## GUI

![Screenshot from 2022-08-05 13-09-20](https://user-images.githubusercontent.com/103053714/183074540-93db819a-6454-45b7-9dca-68276508efe4.png)

### Aggiorna elenco
L'area dell'elenco in cui vengono caricate le informazioni relative agli aggiornamenti disponibili.
### Informazioni sul sistema
informazioni su alcuni dati di sistema come la versione corrente del kernel, il numero di pacchetti installati, la memoria RAM in uso, lo spazio su disco in uso, la quantità di cache, la presenza di pacchetti orfani, ecc.
### Impostazioni
Alcune impostazioni come l'opzione Ritardo: è possibile impostare un ritardo in minuti per la verifica degli aggiornamenti e la notifica, il valore standard è 60 minuti.
### Pulsanti Installa
È possibile installare tutti gli aggiornamenti tramite il pulsante _Installa_ o solo i pacchetti tramite Pacman senza AUR tramite il pulsante _Solo Pacman_.
### Prossimo controllo
Mostra se la funzione Ritardo è attiva o meno e come lo script aggiornerà la GUI, quindi controlla di nuovo gli aggiornamenti.
### Pulsanti Pulizia
E' possibile gestire la manutenzione del sistema Arch Linux attraverso la pulizia di Cache e Pacchetti orfani.

![Screenshot from 2022-08-05 16-25-48](https://user-images.githubusercontent.com/103053714/183110065-71a4e0f5-3055-49b9-a623-b8d5d370c730.png)


### Installazione del pacchetto
E' possibile installare sia i pacchetti AUR che Pacman digitando nel form di ricerca il nome esatto del pacchetto esistente ad esempio "google-chrome"

![Screenshot from 2022-08-05 16-18-53](https://user-images.githubusercontent.com/103053714/183108717-c08df93e-b73f-432e-8569-f27efdb11c72.png)


## Installa

- git clone https://github.com/JonathanSanfilippo/Archmain.git
- cd Archmain-main
- chmod + x ./install.sh
- ./install.sh