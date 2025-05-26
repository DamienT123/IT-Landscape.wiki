## **1) Inleiding**

## Wat is Docker?

Docker is software die gemaakt is voor systeembeheerders en ontwikkelaars. Het is vooral nuttig voor toepassingen zoals serverdiensten en commandline-tools. In theorie kun je ook grafische applicaties draaien met Docker, maar het is niet de eerste keuze voor desktopsoftware.

Docker gebruikt **containertechnologie**. Dat wordt vaak verward met virtualisatie, maar het is fundamenteel anders. Een container is geen virtuele machine, maar een normaal proces dat ‘denkt’ dat het zich in een eigen geïsoleerde omgeving bevindt.

Je installeert binnen Docker dus geen compleet besturingssysteem, zoals bij een virtuele machine. In een Docker-container kun je bijvoorbeeld serversoftware draaien zoals:

- **Nginx** (webserver)
- **Pi-hole** (advertentieblokkering)
- **MariaDB** (database)

## Hoe gebruik je Docker?

Het eenvoudigst gebruik je Docker-containers met **Linux** als basis, op een host-computer die ook op Linux draait. Met **Windows 10 of hoger** kun je ook Linux-containers op Windows draaien dankzij **Windows Subsystem for Linux versie 2 (WSL2)**. Windows-containers op Windows Servers vormen een aparte categorie.

## Geschiedenis

Docker werd in **2010** opgericht onder de naam **dotCloud** door **Kamel Founadi**, **Solomon Hykes** en **Sebastien Pahl**. Het begon als een intern project bij dotCloud, gestart door Hykes in Frankrijk. In **2013** werd het bedrijf hernoemd naar **Docker Inc.**

Docker werd voor het eerst gepresenteerd aan het publiek tijdens **PyCon 2013** en werd in maart van dat jaar open-source. Oorspronkelijk gebruikte Docker **LXC** als runtime, maar vanaf versie **0.9** (in 2014) schakelde het over naar een eigen component, **libcontainer**, geschreven in de programmeertaal **Go**.

In **2017** startte Docker het **Moby-project** voor open onderzoek en ontwikkeling.

(sources: https://en.wikipedia.org/wiki/Docker_(software)#:~:text=Hykes%20started%20the%20Docker%20project,as%20its%20default%20execution%20environment.
https://www.ct.nl/achtergrond/wat-is-docker-en-waarom-zou-je-het-gebruiken-uitleg/)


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