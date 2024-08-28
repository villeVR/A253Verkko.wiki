# TCP/IP-verkot

Nykyisin lähes kaikki tietoverkot toimivat **TCP/IP**-protokollan varassa. Se on lyhenne sanoista **Transmission Control Protocol / Internet Protocol**. Liikenne internetissä liikkuu IP-osoitteen perusteella. Käyttäjät eivät kuitenkaan kirjoita osoitteita suoraan, vaan käyttävät koneiden nimiä. Yleensä nimi selviää hakukoneella, kuten Googlea tai Bingiä käyttämällä. **DNS-palvelu (Domain Name Service)** vaihtaa nimen sitä vastaavaksi IP-osoitteeksi.

## IP-osoitteet

Nykyisin käytetään rinnan kahta erilaista IP-osoitejärjestelmää **IPv6** ja **IPv4**. IPv6 on uudempi standardi, jossa osoitteen pituus 128 bittiä, josta 48 bittiä on koneen verkkokortin osoitetta. Pääosa järjestelmistä kuitenkin käyttää edelleen vanhaa 32 bittistä IPv4 standardia. Siinä IP-osoite on ns. looginen osoite, jonka käyttäjä tai koneen asentaja määrittelee koneelle. Sen lisäksi määritellään ns. **verkkopeite** eli **maski**, joka kertoo, mitkä bitit osoitteessa kuuluvat verkon osoitteeseen ja mitkä ovat koneen osoitetta verkon sisällä. Lisäksi tarvitaan vielä erillinen fyysinen osoite, jota kutsutaan **MAC-osoitteeksi** (Media Access Control).

## Luokan A253 koneen asetukset
`ipconfig /all`-komennolla katsottuna koneen verkkoasetukset ovat suraavat:

```shell
   Connection-specific DNS Suffix  . : starasoft.intra
   Description . . . . . . . . . . . : Intel(R) Ethernet Connection (7) I219-LM
   Physical Address. . . . . . . . . : 84-A9-3E-8C-24-63
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::3dbc:c3e1:f0a6:23b7%13(Preferred)
   IPv4 Address. . . . . . . . . . . : 192.168.253.118(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Wednesday, 21 August 2024 9.20.47
   Lease Expires . . . . . . . . . . : Thursday, 29 August 2024 9.20.47
   Default Gateway . . . . . . . . . : 192.168.253.1
   DHCP Server . . . . . . . . . . . : 10.66.0.2
   DHCPv6 IAID . . . . . . . . . . . : 109357374
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-2D-E1-3C-23-84-A9-3E-8C-24-63
   DNS Servers . . . . . . . . . . . : 10.66.0.2
                                       10.66.0.3
   NetBIOS over Tcpip. . . . . . . . : Enabled
```

Näiden tietojen perusteella saadaan piirrettyä kaaviokuva luokan verkosta:

![LuokanVerkko](https://github.com/user-attachments/assets/ee12d101-cec2-4b44-813d-877a5bcaa064)

## IPv4-osoitteet
IPv4 osoitteessa on 32 bittiä. Osoite koostuu kone-osasta (host) ja verkko-osasta (network). Teoriassa verkko-osassa voi olla 1-31 bittiä, mutta käytännössä raja yleensä vedetään 8 bitin välein, jolloin puhutaan **luokallisista** (class based) osoitteista. Reitittimissä ja operaattoreiden asiakasverkoissa käytetään yleensä **luokattomia** (Classless Inter Domain Routing, CIDR) osoitteita, joissa maski määritellään tarpeen mukaan.

### Luokalliset IP-osoitteet
| Luokka | Bittimaski | Desimaalimaski | Osoitealue | Osotteita / verkko |
|---|---|---|---|---|
A | /8 | 225.0.0.0 | 0.0.0.0 - 127.255.255.255 | 16 milj.
B | /16 | 255.255.0.0 | 128.0.0.0 - 191.255.255.255 | 65 536
C | /24 | 255.255.255.0 | 192.0.0.0 - 223.255.255.255 | 256

Näiden lisäksi on myös D- ka E-luokka. Ne eivät kuitenkaan ota kantaa verkkobittien määrään. D-luokka on ryhmäosotteita varten (multicast group). Osoitteen alkuosa (ensimmäinen oktetti) on väliltä 224 - 239. E-luokka (Experimental), johon loput osoitteet kuuluvat, on tarkoitettu tilapäiseen käyttöön, kun kehitetään uusia protokollia.

### Luokattomat osoitteet
Luokallisia osoitteita käytettäessä konemäärät ovat joko liian suuria tai liian pieniä. Suuret osoitesarjat (A- ja B-luokat) voidaan jakaa pienempiin osiin, jolloin puhutaan aliverkottamisesta (subnetting) tai pieniä osoitesarjoja voi yhdistää suuremmaksi verkoksi yliverkottamalla (supernetting).

Esimerkiksi jaetaan A-luokka kahdeksi n. 8 miljoonan koneen verkoksi

Alkuperäinen A-luokka `10.0.0.0/8` 16 miljoonaa konetta. Desimaalimaski on 255.0.0.0 (255 on binäärilukuna 11111111 eli 8 kpl. 1-bittejä)

Jaetaan verkko kahtia lisäämällä maskiin 1 bitti `10.0.0.0/9` ja uusi desimaalimaski on `255.128.0.0`

`11111111 00000000 00000000 00000000` on 8 bitin maski ja desimaaliesityksenä `255.0.0.0`

`11111111 10000000 00000000 00000000` on 9 bitin maski ja se desimaalimaskina `255.128.0.0`

> :bulb: Oktetti (octet) tarkoittaa 8 bitin ryhmää. Tietoliikenteessä ei käytetä termiä tavu, koska tavu voi olla myös lyhyempi tai pidempi. Oktetti, jossa kaikki bitit ovat 1-bittejä on desimaalilukuna 255. Jos kaikki bitit ovat 0:a desimaaliarvo on 0.

| Painoarvo | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
2:n potenssi | 2<sup>7</sup> | 2<sup>6</sup> | 2<sup>5</sup> | 2<sup>4</sup> | 2<sup>3</sup> | 2<sup>2</sup> | 2<sup>1</sup> | 2<sup>0</sup>
Desimaaliluku | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1
Bittikuvio | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |
Tulo | 128 | 0 | 0 | 16 | 0 | 0 | 0 | 1 |

Tämän jälkeen tulot lasketaan yhteen `128 + 16 + 1 = 145`

Peitteessä 1-bittien ketju pitää olla katkeamaton. Jos siinä on 0-bittejä 1-bittien välissä, peite on virheellinen. Viimeinen oktetti ei koskaan voi olla pariton eli ensimmäisen 0:n jälkeen saa tulla vain 0-bittejä.

| Painoarvo | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
2:n potenssi | 2<sup>7</sup> | 2<sup>6</sup> | 2<sup>5</sup> | 2<sup>4</sup> | 2<sup>3</sup> | 2<sup>2</sup> | 2<sup>1</sup> | 2<sup>0</sup>
Peitteen arvo | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1
Bittimaski | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |

Sallitut oktetit ovat 
* 128
* 192
* 224
* 240
* 248
* 252

Lisäksi muissa kuin viimeisessä oktetissa voi käyttää 254 ja 255 arvoja.

### Laitemäärän mitoitus
Konebittien määrä ratkaisee kuinka monta laitetta verkkoon mahtuu. Jos verkkobittejä on 8 (A-luokka) koneosoitteelle jää 24 bittiä. Osoitteita on silloin 2<sup>24</sup> kpl. Tässä tapauksessa n. 16 miljoonaa. Koneita verkossa voi kuitenkin olla vain 2<sup>24</sup> - 2 kpl, koska itse verkolle varataan osoite. Toinen osoite tarvitaan, kun halutaan lähettää sama viesti verkon kaikille koneille.

#### Verkon osoite
Verkon osoitteessa kaikki koneosan bitit ovat 0-bittejä. Esim. luokan verkon verkko-osoite on `192.168.253.0/24`. Viimeinen oktetti on binäärilukuna `00000000` ja desimaalilukuna 0.

#### Levitysosoite
Kaikille koneilla osoitetut viestit lähetetään IP-osoitteeseen, jonka koneosan kaikki bitit ovat 1-bittejä. Luokan verkossa se on `192.168.196.253.255/24`, jossa viimeinen oktetti on binäärimuodossa `11111111` ja desimaalimuodossa 255. Tästä osoitteesta käytetään yleisesti nimitystä **broadcast-osoite**. Täsmällinen termi olisi suunnattu levitysosoite (directed broadcast). Tämän lisäksi puhutaan yleislevitysosoitteesta (broadcast address), jonka avulla lähetetään viesti kaikkien verkkojen kaikille koneille. Osoite on silloin `255.255.255.255`. Tällä osoitteella varustettua liikennettä ei saa päästää oman organisaation ulkopuolelle.

Esimerkkejä seuraavassa taulukossa:
| IP-osoite | Verkon osoite | Suunnattu levitysosoite | 
|---|---|---|
10.66.0.62/16 | 10.66.0.0 | 10.66.255.255
172.18.64.1/16 | 172.18.0.0 | 172.18.255.255
192.168.253.100/24 | 192.168.253.0 | 192.168.253.255
83.38.132.1/30 | 83.38.132.0 | 83.38.132.3

Taulukon kolmessa ensimmäisessä esimerkissä verkko- ja koneosan raja menee okteteittain. Viimeisessä on tehty maksimaalinen aliverkotus. Koneosaan jää ainoastaan 2 bittiä.

* `00` verkko-osoite, 0 desimaalilukuna
* `01` koneosoite, 1 desimaalilukuna
* `10` koneosoite, 2 desimaalilukuna
* `11` suunnattu levitysosoite, 3 desimaalilukua

### Yliverkotus
Yliverkotuksessa (supernetting) yhdistetään peräkkäisiä osoitesarjoja toisiinsa. Yleensä tätä tehdään C-luokkien osoitteilla. Esim. käytössä on 192.168.-alkuisia luokkia.

192.168.0.0/24 ja 192.168.1./24 voidaan yhdistää toisiinsa pienentämällä maski 23 bittiin. Tällöin syntyy uusi verkko 192.168.0.0/23, jonka verkko-osoite on 192.168.0.0 ja levitysosoite 192.168.1.255. Tällöin saadaan aikaiseksi n. 500 koneen verkko. Jos bittimäärää maskissa pienennetään 22:en saadaan yhdistettyä 4 peräkkäistä verkkoa yhdeksi 1000 koneen verkoksi. 192.168.0.0, 192.168.1.0, 192.168.2.0 ja 192.168.3.0 osoitesarjat voidaan yhdistää keskenään, jolloin saadaan verkko 192.168.0.0/22, jonka verkko-osoite on 192.168.0.0 ja levitysosoite on 192.168.3.255.

> :warning: Yhdistäminen pitää aina aloittaa alusta eli esim. verkosta 192.168.0.0 Esim. verkkojen 192.168.1.0 ja 192.168.2.0 yhdistäminen ei ole mahdollista. Suuremman osoitesarjan jakaminen pienempiin verkkoihin on paljon helpompaa. Yliverkotuksessa kannattaa käyttää verkkolaskinta, koska se estää väärien verkkojen yhdistämiset.

## Julkiset ja yksityiset  osoitteet
Internetissä tapahtuvassa liikenteessä IP-osoite on osattava ja rekisteröitävä organisaatiolle. Julkisesti näkyville palvelimille ja organisaation Internettiin yhdistävällä reitittimellä pitää olla tällainen **julkinen (public)** osoite. Organisaatioiden sisäisissä verkoissa sen sijaan käytetään **yksityisiä (private)** osoittetita, joita kukaan ei omista. Nämä osoitteet muutetaan Internettiin suuntautuvassa liikenteessä julkisiksi osoitteiksi **osoitteenkääntöpalvelun (NAT, Network Address Translation)** avulla. Yksityisiä osoitteita kutsutaan myös **Intranet** osoitteiksi. Käytettävissä olevat yksityisosoitteet ilmenevät seuraavassa taulukosta:

| Luokka | Sarjat |
|---|---|
A | 10.0.0.0/8
B | 172.16.0.0/16 - 172.31.0.0/16
C | 192.168.0.0/24 - 192.168.255.0/24