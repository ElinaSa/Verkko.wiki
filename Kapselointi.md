# Verkkomallit
Tietoliikenteessä käytetään useita erilaisia standardeja määrittelemään sitä, missä muodossa dataa pitää lähettää ja vastaanottaa. Kansainvälisellä standardointijärjestö ISO:lla (International Standardisation Organisation) on ns. viitemalli (reference model), johon viitataan kun halutaan kuvata verkkojen ja ohjelmistojen toimintaa. Perustavoitteena on modulaarinen rakenne, jossa sovelluksen eri osat hoitavat tarkasti rajattuja toimintoja puuttumatta toisen osan toimintoihin. Menetelmästä käytetään nimitystä **kapselointi** (encapsulation).

## OSI-malli
ISO:n OSI-malli (Open Systems Interconnection Reference Model) suunniteltiin alun perin standardiksi, mutta käytännössä se on viitekehys toimintojen kuvaamiseen. OSI-malli koostuu 7 kerroksesta, joista kukin hoitaa yhden tehtävän. TCP/IP ei ole mallin mukainen, mutta useimmissa dokumenteissa viitataan vastaaviin OSI-kerrosten numeroihin, jolloin niiden summittaisesta osaamista on hyötyä.

| Numero | Englanti | Suomi | Tehtävät |
|---|---|---|---|
7 | Application | Sovellus | Varsinaiset ohjelmiston toiminnot
6 | Presentation | Esitystapa | Koodijärjestelmät, pakkaus ja salaus
5 | Session | Istunto | Kirjautuminen ja käyttäjähallinta
4 | Transport | Kuljetus | Miten datavirta pilkotaan lähetysyksiköiksi
3 | Network | Verkko | Miten reititys ja liikenteen priorisointi hoidetaan
2 | Datalink | Siirtoyhteys | Miten 