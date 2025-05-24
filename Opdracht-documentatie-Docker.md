## **1) Inleiding**

Wat is Docker?
Docker is software die gemaakt is voor systeembeheerders en ontwikkelaars. Het kan vooral nuttig zijn voor toepassingen zoals serverdiensten en voor commandline-tools. In theorie krijg je ook grafische applicaties aan de praat met Docker, maar het is niet de eerste keuze voor desktopsoftware.

Docker gebruikt containertechnologie: dat wordt vaak op één hoop gegooid met [virtualisatie](https://www.ct.nl/reviews/virtuele-machine-voor-windows/), maar verschilt daar fundamenteel in. Een container is geen virtuele ma­chine, maar een normaal proces dat wordt wijsgemaakt dat het zich in een optimale nepwereld bevindt.

Binnen Docker kun je dus geen compleet besturingssysteem installeren, zoals in een virtuele machine. In een Docker-container kan bijvoorbeeld serversoftware draaien zoals de Nginx webserver, [Pi-hole](https://www.ct.nl/workshops/malware-en-reclame-filteren-met-de-raspberry-pi-en-pi-hole/) adblocker of MariaDB database.

Hoe gebruik je Docker?
Het makkelijkst gebruik je containers met [Linux](https://www.ct.nl/dossiers/linux/) als basis, op een computer (host) die ook op Linux draait. Met Windows 10 of hoger is het ook mogelijk Linux-containers op Windows te draaien (dankzij [Windows Subsystem for Linux](https://www.ct.nl/nieuws/windows-subsysteem-linux-installeren-en-configureren/) versie 2, WSL2). Windows-containers op Windows-servers zijn een verhaal op zich.

Geschiedenis


(sources: https://www.ct.nl/achtergrond/wat-is-docker-en-waarom-zou-je-het-gebruiken-uitleg/


## **2) Installatie docker desktop**

* Ga naar de volgende link om docker Desktop de downloaden: https://www.docker.com/products/docker-desktop/

* Eenmaal op deze pagina scrol je naar beneden tot je 'Download Docker Desktop' ziet staan, je klikt hierop en kiest vervolgens het juiste besturingsysteem van jouw computer, in mijn geval is dit Windows.

![Screenshot 2025-04-08 115900](https://github.com/user-attachments/assets/6907ba60-a960-40a9-ae3c-504238b09708)

* De installatie applicatie word gedownload na je een locatie hebt gekozen waar het opgeslagen word op uw PC. Dit is vrij te kiezen, ik kies voor mijn locale downloads folder. Druk op Save om de download te starten. (dit is een .exe file)

![Screenshot 2025-04-08 120318](https://github.com/user-attachments/assets/d0223f64-6010-4320-87d2-7fe1eb902d9b)

* Je kan de vooruitgang van je download volgen in je browser. Heb geduld, de downloadtijd kan variëren naar gelang van uw downloadsnelheid.

![Screenshot 2025-04-08 120704](https://github.com/user-attachments/assets/a8c36d74-4cef-4f28-8cf2-cc0217459cab)

* Eenmaal gedownload, zal de 'Docker Desktop Installer.exe' zichtbaar zijn in de locatie die u vooraf hebt gekozen.

![Screenshot 2025-04-08 120936](https://github.com/user-attachments/assets/7ae52e4e-a9a8-4316-a539-7e4e581103eb)

* Dubbelklik hierop, en geef toestemming om de applicatie en het installatie proces van Docker Desktop te starten.

* Het programma kan geïnstalleerd worden met de standaard instellingen, dus druk op OK en Docker desktop zal geïnstallerd worden.

* Je zal een bericht zien dat de Installatie gelukt is, en kan op CLOSE klikken. 

![Screenshot 2025-04-08 122158](https://github.com/user-attachments/assets/a4d6db99-52ed-495e-9517-5e7111a94a14)

Gefeliciteerd, je hebt succesvol Docker Desktop geïnstalleerd.