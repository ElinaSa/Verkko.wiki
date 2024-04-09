# TCP/IP-verkon periaate

Kuvassa on kuvattu verkon ydinpalvelut yhden koneen kannalta. Kone on Windows 10 -käyttöjärjestelmää käyttävä työasema. Kaaviossa on koneen TCP/IP-asetusten ikkuna ja siihen liittyvät palvelimet, joiden IP-osoitteet on saatu DHCP-palvelimelta.

## DHCP-palvelu
Nykyaikaisissa koti- ja yritysverkoissa työasemat saavat tarvitsemansa asetukset **Dynamic Host Configuration Protocol**-protokollaa (DHCP)käyttävältä palvelimelta. Se antaa työasemille tyypillisesti seuraavat asetukset:

* IP-osoite
* IP-osoitteen verkko- ja koneosaan jakava verkkolaite (maski)
* Lähimmän reitittimen IP-osoite eli ns. oletusyhdyskäytävä (Default Gateway) 
* Internet-nimipalvelinten (Domain Name Service, DNS) IP-osoitteet

Asetuksissa voi olla myös runsaasti muita koneen toimintaan vaikuttavia asetuksia, mutta yleensä edellä luetellut asetukset riittävät. Nykyisin on käytössä rinnakkain IPv4 ja IPv6 -osoitteet. Palvelin voi jakaa molempia tai useimmin ainoastaan IPv4 -osoitteita.

### DHCP-palvelun toiminta
Käynnistyessään työasema lähettää kaikille lähiverkon koneille osoitetun **DHPC Discovery**-viestin. Jos verkosta löytyy DHCP-palvelin, se vastaa viestiin **DHCP offer**-viestillä, jossa se tarjoaa koneelle IP-asetuksia. Viestin saatuaan työasema lähettää **DHCP Request**-viestin, jolla se tilaa tarjotut asetukset. Lopullisesti asetukset ovat käytettävissä, kun DHCP-palvelin vahvistaa ne **DHCP Acknowledgement**-viestillä.

Työasema saa asetukset käyttöönsä vain määräajaksi (lease time), joka vaihtelee tyypillisesti puolesta tunnista useisiin vuorokausiin. Kun puolet määräajasta on kulunut, työasema yrittää uusia saamansa asetukset lähettämällä DHCP Request-viestin. Jos palvelin vastaa siihen DHCP Acknowledgement -viestillä asetusten käyttöä voidaan jatkaa. Jos palvelimen asetuksia on muutettu, se vastaa **DHCP Not Acknowledged** -viestillä. Silloin vanhojen asetusten käyttöä ei voi enää jatkaa ja asetusten haku alkaa alusta. Näin tehdään myös jos palvelimelta ei saada mitään viestiä.

## DNS-palvelu
Jokainen organisaatio vastaa omien palvelimiensa nimipalveluista. Yleisin nimipalvelu on Domain Name Service. Nimipalvelussa käyttäjä tietää palvelimen nimen ja kysyy sitä vastaavaa IP-osoitetta palvelimelta. Jos kysely koskee jonkin toisen organisaation laitetta, kysely välitetään eteenpäin, esimerkiksi oman operaattorin nimipalvelimelle (Forwarder DNS), joka taas lähettää sen tarvittaessa eteenpäin.

kuva 2

Internetissä tietokoneiden nimet ovat hierarkkisia. Täydellisesti muodostettu nimi (Fully Qualified Domain Name, FQDN) on muotoa `kone.organisaatio.verkkotyyppi.`. Arkisessa käytössä jätetään viimeinen piste pois koneen nimestä. Esim. Rasekon web-palvelimen nimi olisi FQND-muodossa `www.raseko.fi.`. Monet organisaatiot eivät kuitenkaan ylläpidä julkista (internettiin näkyvää) nimipalvelua, vaan ovat ulkoistaneet sen omalle operaattorilleen. Todellisuudessa Rasekon web-palvelinkaan ei ole Rasekon verkossa, vaan web-hotellin palvelimella. Sille on luotu alias. Oikea nimi on `fi-rantala.serano.com` jolle on luotu alias, jotta kone löytyy organisaation nimellä. Nykyisin nimien merkitys Internetissä on vähentynyt, koska koneet saavutetaan pääasiassa hakukoneiden, kuten Googlen, avulla. Organisaation sisäisessä käytössä nimipalvelinten rooli edelleen ensiarvoisen tärkeä. Tästä syystä sisäverkossa on yleensä vähintään kaksi DNS-nimipalvelinta.

## WINS-palvelu
Suuremmissa organisaatioissa saattaa olla useita reitittimien erottamia lähiverkkoja, joissa käytetään **NetBIOS**-nimiä. Ne ovat ei-hierarkkisia konenimiä. Tyypillinen esimerkki voisi olla SQL Server -tietokantapalvelimen instanssinimi. `\\SERVER1\SQLEXPRESS`. Nimi vastaavia IP-osoitteita voi tallentaa **Windows Internet Name Services**-palvelimelle. Jos Sellainen on käytössä DHCP-palvelin kertoo osoitteen työasemille.


