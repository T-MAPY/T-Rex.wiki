# T-Rex
Aplikace umožňuje sledování pohybu zařízení Android a zasílání pozic na definovaný server.

##  Instalace

* Podporován je Android 4.1 a vyšší, včetně nainstalovaných aktualizací
* K zařízení je třeba mít přiřazen účet Google
* V zařízení je nutné mít povolenou instalaci aplikaci z neznámých zdrojů (mimo Google Play). Popis např. zde: [http://www.cnet.com/how-to/how-to-install-apps-outside-of-google-play/](http://www.cnet.com/how-to/how-to-install-apps-outside-of-google-play/)
* Aplikaci je možné stáhnout přímo v zařízení ve webovém prohlížeči z URL: [http://distrib.tmapy.cz/pub/distrib/t-rex/index.html](http://distrib.tmapy.cz/pub/distrib/t-rex/index.html). Stažení aplikace je nutné potvrdit.
* Po stažení je možné spustit instalaci přímo z nástroje Stahování, nebo z jiného souborového manažera, ve kterém kliknutím na soubor t-rex.apk instalaci spustíte.

## Nastavení

* V menu Nastavení je nutné zadat minimálně dvě položky
 * **URL adresa** - adresa serveru, kam se mají pozice odesílat
 * **Identifikátor zařízení** - řetězec, který identifikuje zařízení
* Další nastavení umožňují zpřesnit způsobe lokalizace a odesílání pozic na server
 * _Způsob lokalizace_ - na výběr je několik metod lokalizace zařízení. Čím vyšší přesnost, tím větší spotřeba energie během lokalizace.
 * _Frekvence lokalizace_ - interval ve kterém bude zařízení zjišťovat svoji polohu (uvedený ve vteřinách)
 * _Vzdálenost, vyvolávající odeslání_ - vzdálenost od naposledy odeslané pozice, která vyvolání nového odeslání pozice na server (v metrech). Např. hodnota 100 znamená, že pokud je zařízení alespoň 100 metrů od poslední odeslané pozice, tak se aktuálně zjištěná pozice odešle. Pokud je vzdálenost kratší, tak se pozice neodesílá (pokud ovšem není splněna podmínka odeslání na základě frekvence (viz. níže))
 * _Frekvence odesílání_ - nejdelší časový interval, ve kterém je pozice odesílána na server. Předpokládá se, že tento interval bude delší, než frekvence zjišťování polohy. Tento interval je vhodné nastavit podle toho jak má zařízení často odesílat pozici v případě, že se nepohybuje a není tak splněna podmínka minimální vzdálenosti (viz. výše).
 * _Kalmanův filtr_ - nastavení filtrování poloh z GPS. Díky tomuto filtru jsou eliminovány polohy, které neodpovídají skutečnosti, díky snížené přesnosti zaměření GPS. V nastavení by měla být uvedena hodnota, která odpovídá zhruba průběrné rychlosti pohybu, v metrech za sekundu. Může být o něco vyšší - např. pro chůzi je vhodná hodnota 3m/s.
 * _Nevypínat obrazovku při lokalizaci_ - pokud je tato volba nastavena, tak zařízení nevypíná obrazovku při běžící lokalizaci zařízení
 * _Kontrolovat aktualizace_ - při zaškrtnutí této volby bude aplikace při startu automaticky provádět kontrolu nových verzí.

## Uživatelské rozhraní

* Aplikace má pouze jedno tlačítko, kterým se zapíná a vypíná lokalizace zařízení
* Po spuštění lokalizace je možné okno aplikace zavřít, nebo přejít do jiné aplikace. Lokalizace bude probíhat nadále. 
* V Notifikační liště se objeví zpráva, že je lokalizace T-Rex spuštěna. Kliknutím na tuto zprávu je možné znovu zobrazit hlavní okno aplikace, kde je možné lokalizaci vypnout.

## Server

* Na server se odesílají data ve formátu HTML formuláře (HTTP metoda POST), kde jsou tyto položky
 * i = ID zařízení (libovolný řetězec)
 * a = latitude (WGS84) (double)
 * o = longitude (WGS84) (double)
 * l = nadmořská výška (double)
 * s = rychlost pohybu (float)
 * b = směr pohybu (float)
 * t = čas GPS pozice ve formátu "yyyy-MM-dd'T'HH:mm:ss"