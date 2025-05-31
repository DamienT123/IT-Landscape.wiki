# Inleiding

## Wat betekent CI/CD?
CI/CD is een afkorting voor **Continuous Integration en Continuous Delivery / Deployment**. Het is een manier om het proces van software ontwikkelen en live zetten vlotter te laten verlopen, en ook een pak sneller.

Bij **Continuous Integration (CI)** gaat het erom dat ontwikkelaars regelmatig hun code samenvoegen in één centrale codebase. Dit gebeurt meestal automatisch, bijvoorbeeld elke keer wanneer iemand iets wijzigt aan de code. Zo worden fouten sneller ontdekt, en blijft alles beter werken.

**Continuous Delivery en Continuous Deployment (CD)** gaan nog een stap verder. Bij delivery wordt de code automatisch getest en klaargezet om naar productie te gaan. Bij deployment wordt de code effectief automatisch naar productie gebracht. Dus live gezet zonder tussenkomst van een mens. Sommige teams kiezen ervoor om delivery wel te doen, maar deployment nog handmatig te houden.

## Hoe verloopt zo’n CI/CD proces?
Als je CI en CD samen inzet, spreekt men vaak over een CI/CD pipeline. Dat is eigenlijk een geautomatiseerde reeks stappen: van het integreren van nieuwe code, over het testen ervan, tot het effectief deployen naar productie.

Zo’n pipeline wordt meestal opgezet door ontwikkelteams die volgens een DevOps-aanpak werken, of via **SRE (Site Reliability Engineering)**. De bedoeling is dat ontwikkelaars en operations beter samenwerken, zodat alles soepeler en stabieler verloopt.

## Waarom is CI/CD belangrijk?
CI/CD helpt om fouten in de code sneller te vinden en te vermijden, en om updates sneller tot bij de gebruiker te krijgen. Zeker bij grotere applicaties, waar alles al snel ingewikkeld wordt, maakt **CI/CD** het verschil.

Door automatisatie bespaar je veel tijd die anders naar manuele taken zou gaan. Minder fouten, minder wachttijden, en updates die veel sneller online staan. Daardoor kun je ook vlotter inspelen op feedback van gebruikers, wat dan weer leidt tot meer tevreden klanten.

source: https://www.redhat.com/en/topics/devops/what-is-ci-cd

# Installatiegids CI/CD pipeline in github actions met Docker.
Ik ga hiervoor het voorbeeldproject gebruiken van Docker. Gelieve te refereren naar hoofdstuk "1) Docker 101" om dit image te installeren.

- In je repository op **Github** upload je de projectfolder.

![Screenshot 2025-05-28 190125](https://github.com/user-attachments/assets/2e9e054d-73a5-44d4-b5aa-6f226bdd5952)


- Sleep de folder in het onderstaande vak om de bestanden over te dragen.

![Screenshot 2025-05-28 190134](https://github.com/user-attachments/assets/dc0fa0cb-7100-4166-bdd8-cf9b2cbc2c0d)

- Eenmaal het project op je **Github repo** staat kan je de link hiervan copiëren en in je editor naar keuze de **git** clonen.

![Screenshot 2025-05-28 190307](https://github.com/user-attachments/assets/27ed7fac-50dd-43c3-8e95-21119de73ec8)

- Ik gebruik **Visual Studio Code** als editor naar keuze.

![Screenshot 2025-05-28 190324](https://github.com/user-attachments/assets/65d18f00-4b4d-481f-874d-3db276a1101f)

- Maak in de root van je project  een folder aan genaamd **.github/workflows** .

![Screenshot 2025-05-28 190841](https://github.com/user-attachments/assets/ee8cdd12-85a9-4a27-ad1d-9dc58c7d33ff)

- In deze aangemaakt folder maak je het bestand **docker-publish.yml** aan.

Deze code:

- Start automatisch als jij iets verandert in de main branch

- Haalt je code op

- Logt in op GitHub Container Registry

- Bouwt een Docker image op basis van jouw Dockerfile

- Uploadt die image naar GitHub Packages zodat jij (of je team) het kan gebruiken

![Screenshot 2025-05-29 123121](https://github.com/user-attachments/assets/751ef3d0-9a5d-4639-87b0-6518573d8360)

- Gebruik het volgende commando om de wijzigingen aan git toe te voegen: **`git add .github/worksflows/docker-publish.yml`**

![Screenshot 2025-05-28 191041](https://github.com/user-attachments/assets/9b28e2ae-ed55-4b87-8754-1f06af07aaad)

- Voer nu het commando **`git push`** uit en ga terug naar Github. Bij **Actions** zie je nu je CI/CD pipeline.

 
![Screenshot 2025-05-29 123313](https://github.com/user-attachments/assets/05f1fac0-3ee0-4262-a06c-30f02b31dbe4)




Wat gebeurt er nu?

Bij elke push naar de main branch, gaat GitHub Actions:

- je code clonen.

- een Docker image bouwen.

- het image publiceren naar GitHub Container Registry.

Als dit is gelukt, zie je een package verschijnen.

![Screenshot 2025-05-29 123328](https://github.com/user-attachments/assets/7bf66095-0ff9-484c-b1fd-8e294b5c372d)

Beste Meneer Thumas, bedankt om mijn wiki zo aandachtig te lezen en voor uw lessen, ik vond het mega interessant!

Groeten!

Damien 🌟


