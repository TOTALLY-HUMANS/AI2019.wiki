1. Poltetaan SD-kortille Raspbian Lite (ei työpöytää), täysi versio ei mahdu kunnolla SD-kortille.

2. Lisätään SD-kortilla olevaan BOOT-kansioon (näkyy tiedostonhallinnassa) tyhjä tiedoston, jonka nimi on `ssh` (ei päätettä). Muutoin Raspbian ei avaa SSH:ta käynnistyessään.
 
3. Bootataan SD-kortti Raspberry Pissä, jossa on kiinni näyttö ja näppäimistö (voi olla mikä tahansa Raspberry Pi).

4. Lisätään wpa_supplicant -tiedosto, jotta laite osaa yhdistää verkkoon itsestään. Raspi-configia ei ole asennettuna Raspbian Litessä tai se ei toimi.

[https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)

Open the wpa-supplicant configuration file in nano:

`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

Go to the bottom of the file and add the following:

```
network={

    ssid="testing"

    psk="testingPassword"

}
``` 

**HOX: Miten varmistamme, että voimme tarvittaessa muuttaa verkon tietoja? Laitehan täytyy kytkeä kisajärjestäjien verkkoon. SSH:n yli tämä lienee aika riskialtista ja voi helposti johtaa siihen, että laite ei enää yhdistä. Voiko tätä asetusta muuttaa käyttiksen BOOT-partitiolta. Sinänsä yhdistettäviä verkkoja voi lisätä monta wpa_supplicantiin.**

4. Laitetaan SD-kortti Pi Zeroon ja käynnistetään se - laitteen tulisi kytkeytyä pyydettyyn verkkoon SSH auki noin minuutissa. 

5. Otetaan ssh-yhteys pi:hin. Oletuskäyttäjätunnus ja salasana ovat `pi` ja `raspbian`.

`ssh pi@ip-osoite`

**HOX: oletustunnukset kannattanee vaihtaa ennen kilpailua**

6. Asennetaan git, jotta voimme asentaa robottiin haluamaamme tavaraa `sudo apt install git.


