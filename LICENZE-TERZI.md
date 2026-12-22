# Componenti di terzi

DNL-Audio non contiene codice di altri: usa programmi separati, installati sul lettore dai rispettivi archivi ufficiali e
già presenti in parte nell'immagine SD. Ognuno resta soggetto alla propria licenza, che prevale su quella di DNL-Audio.
Il testo completo dei pacchetti di sistema è sul lettore in `/usr/share/doc/<pacchetto>/copyright`.

## Audio e sorgenti
- MPD e mpc — GPL-2.0 o successiva — https://www.musicpd.org
- CamillaDSP — GPL-3.0 oppure MPL-2.0 — https://github.com/HEnquist/camilladsp
- Raspotify e librespot (Spotify Connect) — MIT — https://github.com/dtcooper/raspotify
- Shairport Sync (AirPlay) — licenza di tipo MIT, con parti di altri autori — https://github.com/mikebrady/shairport-sync
- upmpdcli (UPnP, Tidal, Qobuz) — LGPL-2.1 o successiva — https://www.lesbonscomptes.com/upmpdcli
- tidalapi — LGPL-3.0 o successiva — https://github.com/EbbLabs/python-tidal
- BlueALSA — MIT — https://github.com/arkq/bluez-alsa
- BlueZ — GPL-2.0 — http://www.bluez.org
- whipper (copia dei CD) — GPL-3.0 — https://github.com/whipper-team/whipper
- cd-paranoia, eject, FLAC, ALSA — GPL, LGPL e BSD

## Sistema
- Raspberry Pi OS e Debian — raccolta di programmi con licenze diverse — https://www.debian.org/legal/licenses
- Firmware del Raspberry Pi — licenza di Raspberry Pi Ltd
- Node.js — MIT; libvips — LGPL-2.1 o successiva; Chromium — BSD e altre; Plymouth e Openbox — GPL-2.0 o successiva
- NetworkManager, Avahi, Samba e cifs-utils, nfs-utils — GPL e LGPL; Certbot — Apache-2.0

## App Android
- AndroidX — Apache-2.0

## Codice sorgente
I pacchetti Debian si scaricano con `apt-get source <pacchetto>` o da https://sources.debian.org; quelli di Raspberry Pi OS da
https://archive.raspberrypi.com/debian; gli altri agli indirizzi qui sopra.

## Servizi
- Elenco delle web radio: Radio Browser (https://www.radio-browser.info), dati liberi curati dagli ascoltatori. I flussi e i loghi appartengono alle rispettive radio.

## Marchi
Spotify, Tidal, Qobuz, Roon, AirPlay e gli altri nomi appartengono ai rispettivi proprietari. DNL-Audio non è un prodotto
di queste aziende né è approvato da loro. La licenza di DNL-Audio, anche commerciale, non comprende i diritti sulla musica
né i permessi d'uso di questi servizi.
