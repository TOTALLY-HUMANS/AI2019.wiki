1. Poltetaan SD-kortille Raspbian Lite (ei työpöytää), täysi versio ei mahdu kunnolla SD-kortille.
2. Bootataan SD-kortti Raspberry Pissä, jossa on kiinni näyttö ja näppäimistö (voi olla mikä tahansa Raspberry Pi).
3. Lisätään wpa_supplicant -tiedosto, jotta laite osaa yhdistää verkkoon itsestään. Raspi-configia ei ole asennettuna Raspbian Litessä tai se ei toimi.


[https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)


> Adding the network details to the Raspberry Pi

Open the wpa-supplicant configuration file in nano:

sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

Go to the bottom of the file and add the following:

network={
    ssid="testing"
    psk="testingPassword"
}> 


**HOX: Miten varmistamme, että voimme tarvittaessa muuttaa verkon tietoja? Laitehan täytyy kytkeä kisajärjestäjien verkkoon. SSH:n yli tämä lienee aika riskialtista ja voi helposti johtaa siihen, että laite ei enää yhdistä. Voiko tätä asetusta muuttaa käyttiksen BOOT-partitiolta**