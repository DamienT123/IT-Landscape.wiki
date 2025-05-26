# MongoDB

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

## Installatiegids MongoDB in Docker

- Open een command prompt venster en voer het commando "docker pull mongo" uit. Zo download je de laatste MongoDB container van Docker om snel een MongoDB omgeving te draaien zonder iets te installeren.
![Screenshot 2025-05-26 213042](https://github.com/user-attachments/assets/29e998b2-a663-4942-9f2d-f6f58aa5ce2d)

- Gebruik dit commando om een MongoDB-container te starten:

`docker run -d --name mongo-demo -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=mongo -p 27017:27017 mongo`


![Screenshot 2025-05-26 212527](https://github.com/user-attachments/assets/62d20fc2-eca8-4078-abbf-b46b479a3927)

