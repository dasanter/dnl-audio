# DNL-Audio

Trasforma un Raspberry Pi in un lettore musicale di rete: si comanda dal telefono, dal PC o da un monitor touch collegato al lettore.

**[Scarica l'ultima versione](https://github.com/dasanter/dnl-audio/releases/latest)**

## Cosa fa

- Musica da **NAS** (SMB e NFS), **dischi USB** e **CD audio**, con copertine e titoli cercati da internet
- **Spotify Connect**, **AirPlay**, **Bluetooth** e **UPnP**
- **Web radio** dall'archivio libero Radio Browser, con preferite, logo e brano in onda
- **Ricerca unica** su libreria, Spotify, Tidal, Qobuz e radio
- **Riproduci dopo**: i brani scelti durante l'ascolto suonano subito dopo quello in corso, nell'ordine di scelta
- **Standby** dall'app, dal monitor o dal pulsante fisico: musica ferma, schermo spento, DAC libero (pulsante tenuto 2 secondi = spegnimento sicuro)
- **Equalizzatore**, crossfeed e filtri FIR; con l'equalizzatore spento il segnale resta bit-perfect, e il **percorso del segnale** mostra cosa arriva davvero al DAC
- DAC **USB** o montato sul Raspberry (HiFiBerry, InnoMaker, Allo, IQaudio, JustBoom), con attesa all'avvio per i DAC lenti a svegliarsi
- **Monitor 7"** facoltativo, con VU meter, analizzatore di spettro e standby
- App **Android** e collegamento a **Home Assistant**
- Aggiornamenti dalle impostazioni, con possibilità di tornare alla versione precedente

## Cosa serve

- Raspberry Pi 4 (il modello su cui è provato); l'immagine è predisposta anche per Pi 5 e 3B+
- L'alimentatore originale del Raspberry
- Una scheda SD di marca da almeno 16 GB: una scheda lenta o difettosa rende il lettore inutilizzabile
- Internet durante l'installazione

## Installazione

1. Scarica il file `DNL-Audio-….img.xz` dall'[ultima versione](https://github.com/dasanter/dnl-audio/releases/latest).
2. Scrivilo sulla scheda con [Raspberry Pi Imager](https://www.raspberrypi.com/software/) → *Usa immagine personalizzata*, lasciando attiva la verifica. La scheda viene cancellata.
3. Collega l'eventuale monitor, inserisci la scheda e accendi. Aspetta 2-3 minuti.
4. Dal telefono collegati alla rete Wi-Fi **DNL-Audio-Setup** e segui la pagina che si apre (se non si apre: `http://10.42.0.1`). Con il cavo di rete collegato apri invece `http://dsaudio.local`.
5. Scegli nome, DAC e rete Wi-Fi, accetta la licenza e premi **Installa DNL-Audio**.
6. Riporta il telefono sul Wi-Fi di casa, apri `http://dsaudio.local` e premi **Continua**.

Servono circa 20 minuti. Il lettore si riavvia da solo due volte: non spegnerlo finché l'app segnala "Installazione ancora in corso".

## Dopo l'installazione

- **NAS:** Impostazioni → Sorgenti musicali.
- **Spotify:** Spotify Connect è spento. Accendilo in Impostazioni → Spotify, premi **Salva** e la prima volta scegli il lettore dall'app Spotify.
- **Cercare su Spotify dal lettore:** servono un account Premium e un'app creata su [developer.spotify.com](https://developer.spotify.com/dashboard), con Redirect URI `https://dasanter.github.io/dnl-audio/spotify.html`. I passi sono nella stessa pagina delle impostazioni.
- **Monitor:** se non lo usi, spegnilo in Impostazioni → Monitor 7".

## Sicurezza

Usa DNL-Audio solo nella rete di casa e non aprirlo verso internet. Puoi proteggere le impostazioni con un PIN.

## Licenza

Copyright 2026 Daniele Santerini. [PolyForm Noncommercial 1.0.0](LICENSE.md): l'uso privato è gratuito, per l'uso commerciale serve l'autorizzazione dell'autore. Il programma è fornito senza garanzie.

La licenza non comprende i diritti sulla musica né l'uso di Spotify, Tidal, Qobuz e degli altri servizi, che hanno condizioni proprie. Programmi di altri autori: [LICENZE-TERZI.md](LICENZE-TERZI.md).

Per problemi o richieste: [Issues](https://github.com/dasanter/dnl-audio/issues).
