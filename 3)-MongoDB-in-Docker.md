# Inleiding MongoDB

## Wat is MongoDB?

MongoDB is een **NoSQL-database**, wat betekend dat het geen traditionele tabellen gebruikt zoals bij klasieke relationele databases. In plaats daarvan werkt MongoDB met flexibele **documenten**, vergelijkbaar met JSON-bestanden. Dit maakt het ideaal voor applicaties die met veel of veranderende data werken, zoals webapps en mobiele apps.

## Hoe slaat MongoDB gegevens op?

- **Documenten**: In MongoDB worden gegevens opgeslagen in documenten, die bestaan uit sleutel-waardeparen (zoals `{"naam": "Jan"}`).
- **Verzamelingen**: Documenten worden gegroepeerd in collecties (vergelijkbaar met tabellen), maar zonder vast schema. Elk document mag er anders uitzien.
- **Flexibele structuur**: Je hoeft niet vooraf te bepalen welke velden elk document heeft. Dit maakt snelle ontwikkeling mogelijks.

## Waarom is MongoDB efficiënt?


- **Indexen**: MongoDB gebruikt indexen om sneller data op te halen, net zoals een index in een boek je snel naar de juiste pagina brengt.
- **Geen dure joins**: Omdat gegevens vaak samen in één document zitten, zijn complexe joins minder vaak nodig.
- **Journal**: MongoDB houdt een logboek bij om gegevens veilig terug te halen na een crash.

## Beschikbaarheid en schaalbaarheid


- **Replicasets**: MongoDB kan automatisch kopieën van je data maken op andere servers. Als één server uitvalt, neemt een andere het over.
- **Horizontale schaalbaarheid**: Je kunt je MongoDB-database laten groeien door extra servers toe te voegen. Dit is handig bij veel verkeer of grote dataset's


MongoDB is snel, flexibel en goed schaalbaar. Het werkt ideaal voor moderne toepassingen waar data niet altijd netjes in hokjes past.

_Source: [mongodb.com](https://www.mongodb.com/company/what-is-mongodb)_

# Installatiegids MongoDB in Docker

- Open een command prompt venster en voer het commando `docker pull mongo` uit. Zo download je de laatste MongoDB container van Docker om snel een MongoDB omgeving te draaien zonder iets te installeren.
![Screenshot 2025-05-26 213042](https://github.com/user-attachments/assets/29e998b2-a663-4942-9f2d-f6f58aa5ce2d)

- Gebruik dit commando om een MongoDB-container te starten:

`docker run -d --name mongo-demo -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=mongo -p 27017:27017 mongo`


![Screenshot 2025-05-26 212527](https://github.com/user-attachments/assets/62d20fc2-eca8-4078-abbf-b46b479a3927)

- Om gebruik te maken van een volume, breid het commando uit met ` -v ~/mongo-data:/data/db mongo`
Het koppelt de map ~/mongo-data op je computer aan de map /data/db in de container. Zo worden alle gegevens van MongoDB op jouw computer bewaard en blijven ze bewaard, ook als je de container stopt of verwijderd.

![Screenshot 2025-05-26 213042](https://github.com/user-attachments/assets/0b02c049-5ad6-430f-b5ca-80a6837f737c)

- Je ziet de MongoDB image in Docker Desktop.

![Screenshot 2025-05-26 212751](https://github.com/user-attachments/assets/aea0b965-1846-4a5b-ae14-bb932e722706)

- In Docker Desktop onder Volumes zie je ook de aangemaakte volume.

![Screenshot 2025-05-26 213118](https://github.com/user-attachments/assets/4c7f9d21-65aa-43e5-a8bc-cc9191fe5bf3)

# MongoDB beheren in visual studio code

- Zoek de MongoDb extensie in visual studio code

![Screenshot 2025-05-26 214716](https://github.com/user-attachments/assets/0700ee25-3b3b-4d8f-bdf4-a2471b5a2c47)

- Klik op **Add Connection**

![Screenshot 2025-05-26 214756](https://github.com/user-attachments/assets/4db709e2-78a8-4e73-9f45-b7ba47f154a7)

- Klik op **Open form**

![Screenshot 2025-05-26 214826](https://github.com/user-attachments/assets/73e06a24-e5a2-45b4-9d46-aef2dd9356a0)

- Voeg de **gebruikersnaam en passwoord** in van je MongoDB database en klik op **save and connect**.

![Screenshot 2025-05-26 214921](https://github.com/user-attachments/assets/fcb70dc0-697c-4dc5-b431-d8f1082625ff)

- Je staat nu verbonden met je MongoDB database.

![Screenshot 2025-05-26 214937](https://github.com/user-attachments/assets/d8fcc53d-0b2c-4145-9804-5975e8c8630c)

- Rechtermuisklik en klik op **add database** om een database toe te voegen.

![Screenshot 2025-05-26 215036](https://github.com/user-attachments/assets/346c2e0f-834e-4068-9585-dac781216892)

- Vul de gegevens in en vul je database met dummy data.

![Screenshot 2025-05-26 215211](https://github.com/user-attachments/assets/e1b4801c-02a1-44da-8bc2-904abbc017c0)

- Klik op de **play** knop om het JavaScript script te runnen.

![Screenshot 2025-05-26 215250](https://github.com/user-attachments/assets/b473c07c-21ad-4220-9c93-c1354e316639)

**Playground Result** geeft het resultaat terug van de **collection.find()** functie en geeft je dummy data terug. Zo kan je testen of het werkt.

![Screenshot 2025-05-26 215604](https://github.com/user-attachments/assets/60a20e7f-fed8-4c3a-b675-63ddbaa7560c)


## Gebruik Docker compose

**Docker Compose** is een hulpmiddel om meerdere Docker-containers te definiëren en beheren via één YAML-configuratiebestand (`docker-compose.yml`).  
Je beschrijft daarin alle **services**, **netwerken**, **volumes**, **omgevingsvariabelen**

- Maak een **docker-compose.yml** bestand aan die er uit ziet als volgt:
![Screenshot 2025-05-26 222131](https://github.com/user-attachments/assets/c8dc1d4b-fcbc-4dbe-b102-01f7faab11ba)

- Open een command prompt uit en de folder van dit bestan, en voer het commando **`docker compose -up`** uit.

![Screenshot 2025-05-26 222204](https://github.com/user-attachments/assets/4ba94c1a-aa3c-4497-a082-26fb610888a8)

Je ziet nu een werkende container in de folder van het uitgevoerde commando.

![Screenshot 2025-05-26 222424](https://github.com/user-attachments/assets/c05e45d3-4a55-4c7e-95d4-df4630af501e)



