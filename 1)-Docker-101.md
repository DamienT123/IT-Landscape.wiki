## **Inleiding**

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


## **Installatie Docker Desktop**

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

## Basiscommando's

Nu we Docker desktop geïnstalleerd hebben kunnen de terminal gebbruiken om a.d.v. commando's een docker container te maken en deze te beheren.

- ## Docker Container Starten

Met het volgende commando start je een Docker-container:

**`docker run -d -p 80:80 docker/getting-started`**

![Screenshot 2025-05-26 222204](https://github.com/user-attachments/assets/bf7a3232-eb4f-4359-a4a8-b645dc7d3ca6)


**`-d`**
Start de container in detached mode, wat betekent dat hij op de achtergrond draait.

**`-p 80:80`**
Mapt poort 80 van de host naar poort 80 in de container.

**`docker/getting-started`**
Dit is de naam van de Docker-image die als voorbeeld wordt gebruikt om de container te starten in de Docker 101 tutorial.

In docker Desktop zie je nu een draaiende container


![Screenshot 2025-05-27 144216](https://github.com/user-attachments/assets/e664c2da-a04d-4966-b105-d9ef3964633b)

## Docker Image Maken

Een Dockerfile is een tekstbestand waarin je stap voor stap beschrijft hoe een Docker image moet worden gebouwd, waarin staat:

- welke basis je gebruikt (bv. Node.js),

- welke bestanden je nodig hebt,

- welke commando’s uitgevoerd moeten worden,

- en wat er moet gebeuren wanneer de container start.

- Docker leest die Dockerfile en maakt daarmee een Docker image.


**`FROM node:18-alpine`**  We gebruiken een Node.js versie als basis.

**`WORKDIR /app`** Stelt de werkdirectory in de container in op /app.

**`COPY . .`** Kopieert alles uit je lokale map naar de /app map in de container.

**`RUN yarn install --production `** Installeert alleen de productiedependencies met Yarn.

**`CMD ["node", "src/index.js"]`**  Dit is het startcommando wanneer de container draait.





Om een Docker Image te maken van je project, maak je een Dockerfile aan in de directory van je project.


![Screenshot 2025-05-27 145603](https://github.com/user-attachments/assets/477201be-4e2d-4a28-8c00-f5ebcb8d0a22)

Open dan een terminal in deze directory en voer het volgende commando uit om zelf je Docker Image te maken:


![Screenshot 2025-05-27 150009](https://github.com/user-attachments/assets/5c867e23-3ecc-40e9-8199-2617bb7e032d)


**`docker build`**

Zegt tegen Docker dat hij een image moet bouwen 

**`-t getting-started`**

Dit geeft je image een naam, in dit geval getting-started.

**`.`**
Dit puntje wil zeggen: gebruik de Dockerfile in de huidige map om de image te bouwen.

## Je app runnen met Docker

We hebben nu een image, tijd om ze te laten draaien!

Gebruik dit commando:

**`docker run -dp 3000:3000 getting-started`**


- Ga naar **`http://localhost:3000/`** en bekijk jouw draaiende applicatie.

![Screenshot 2025-05-27 153147](https://github.com/user-attachments/assets/23623ebe-cb21-41f3-94e7-186772067015)


## Container stoppen en verwijderen in Docker

Als je een Docker-container niet meer nodig hebt, is het een goed idee om die netjes te stoppen en vervolgens te verwijderen. Hieronder leggen we stap voor stap uit hoe je dat doet.

Om te weten welke containers momenteel draaien, gebruik je het volgende commando: **`docker ps`**

Eens je het ID hebt, kun je de container stoppen met: **`docker stop <container-id>``**

## Docker compose

**Docker Compose** is een hulpmiddel om meerdere Docker-containers te definiëren en beheren via één YAML-configuratiebestand (`docker-compose.yml`).  
Je beschrijft daarin alle **services**, **netwerken**, **volumes**, **omgevingsvariabelen**

- Maak een **docker-compose.yml** bestand aan die er uit ziet als volgt:
![Screenshot 2025-05-26 222131](https://github.com/user-attachments/assets/c8dc1d4b-fcbc-4dbe-b102-01f7faab11ba)

- Open een command prompt uit en de folder van dit bestan, en voer het commando **`docker compose -up`** uit.

![Screenshot 2025-05-26 222204](https://github.com/user-attachments/assets/4ba94c1a-aa3c-4497-a082-26fb610888a8)

Je ziet nu een werkende container in de folder van het uitgevoerde commando.

![Screenshot 2025-05-26 222424](https://github.com/user-attachments/assets/c05e45d3-4a55-4c7e-95d4-df4630af501e)


