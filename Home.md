# T-Rex
Aplikace umožňuje sledování pohybu zařízení Android a zasílání pozic na definovaný server.

##  Instalace

* V zařízení Android je nutné mít povolenou instalaci aplikaci z neznámých zdrojů (mimo Google Play). Popis např. zde: [http://www.cnet.com/how-to/how-to-install-apps-outside-of-google-play/](http://www.cnet.com/how-to/how-to-install-apps-outside-of-google-play/)
* Aplikaci je možné stáhnout přímo v zařízení ve webovém prohlížeči z URL: [http://trex.svobodovi.net/t-rex.apk](http://trex.svobodovi.net/t-rex.apk). Stažení aplikace je nutné potvrdit.
* Po stažení je možné spustit instalaci přímo z nástroje Stahování, nebo z jiného souborového manažera, ve kterém kliknutím na soubor t-rex.apk instalaci spustíte.


## Nastavení

* V menu Nastavení je nutné zadat minimálně dvě položky
 * URL adresa - adresa serveru, kam se mají pozice odesílat
 * Identifikátor zařízení - řetězec, který identifikuje zařízení
* Další nastavení umožňují zpřesnit způsobe lokalizace a odesílání pozic na server
 * Způsob lokalizace
 * Frekvence lokalizace
 * Vzdálenost, vyvolávající odeslání
 * Frekvence odesílání
 * Nevypínat obrazovku při lokalizaci

## Server

* Na server se odesílají data ve formátu HTML formuláře (HTTP metoda POST), kde jsou tyto položky
 * i = ID zařízení
 * a = latitude (WGS84)
 * o = longitude (WGS84)
 * l = nadmořská výška
 * s = rychlost pohybu
 * b = směr pohybu
 * t = čas GPS pozice ve formátu "yyyy-MM-dd'T'HH:mm:ss"