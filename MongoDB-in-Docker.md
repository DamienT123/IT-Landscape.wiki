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
