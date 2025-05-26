# Inleiding tot mijn gekozen CMS

Voor dit project heb ik gekozen voor **Drupal** als CMS.  
In eerste instantie wilde ik eigenlijk met **WordPress** werken, omdat ik dit tijdens mijn stage al gebruikt had en er dus al een beetje vertrouwd mee was.  
Maar toen ik begon met het opzetten van WordPress via Docker, bleek dit ingewikkeldze te zijn dan ik had verwacht. Ik liep tegen allerlei foutmeldingen aan en de installatie lukte niet.

Daarom besloot ik over te schakelen naar **Drupal**, en dat ging beter.  

De achterliggende programmeertalen van Drupal zijn:

- PHP

- HTML/CSS

- JavaScript:

- Twig (template engine):




## Belangrijkste concepten van Drupal

- **Content Types**: Verschillende soorten inhoud zoals "Artikel" of "Basispagina", elk met hun eigen velden.
- **Blocks & Regions**: De layout wordt opgebouwd met blokken die je in vaste zones (regions) plaatst.
- **Nodes**: Elke inhoud (pagina, artikel, enz.) wordt gezien als een "node".
- **Modules**: Hiermee voeg je extra functies toe, zoals formulieren of SEO.
- **Taxonomy**: Voor het ordenen van inhoud met categorieën en tags.
- **Thema’s**: Bepalen de visuele stijl van je website.

source (https://www.drupal.org/docs/7/understanding-drupal/general-concepts)

## Voorbeelden van websites die Drupal gebruiken

- De website van de **VRT** (Vlaamse Radio- en Televisieomroep)
- De officiële website van de **EU**
- Universiteiten zoals **Harvard** en **Oxford**
- Grote NGO’s zoals **UNICEF**

#Installatiegids van Drupal in docker

- Open een terminal in je code editor naar keuze. In dit geval is dit Visual Studio Code

![Screenshot 2025-05-25 210214](https://github.com/user-attachments/assets/047f80d5-b855-45db-b7d0-f8b25c6b018a)

- Gebruik het commando **`docker pull drupal`**, dit downloadt de officiële Drupal-image van Docker Hub.

![Screenshot 2025-05-25 210129](https://github.com/user-attachments/assets/251a2ba1-d774-4421-b0de-fdb24b77e31d)

- Voeg hierna het commando **`docker pull mysql`** in, dit downloadt de officiële MySQL-image zodat je een databasecontainer kunt opstarten voor Drupal.

![Screenshot 2025-05-25 210302](https://github.com/user-attachments/assets/b37a9e0e-5a28-44b8-b0c6-2175f9a8464a)

- Vervolgens voer je het commando **`docker pull phpmyadmin`** in om de officiële phpMyAdmin-image binnen te halen om je MySQL-database via een webinterface te beheren.

![Screenshot 2025-05-25 210508](https://github.com/user-attachments/assets/8dc5d270-5af4-4c5d-bba6-210b39fa41f7)

Op je Docker Desktop GUI zie je de 3 nodige images om je Drupal website te kunnen beheren.

![Screenshot 2025-05-25 210723](https://github.com/user-attachments/assets/d6d008a0-4a9d-44b5-9025-5a11b35497f0)

- **`docker run -d --name mysqldemo -e MYSQL_ROOT_PASSWORD=drupal mysql:latest`**  
  Start een MySQL-container met de naam mysqldemo en zet het root-wachtwoord op `drupal`.

![Screenshot 2025-05-25 210927](https://github.com/user-attachments/assets/95b18dd5-14b9-4108-98c8-65392a6bde8d)

- Je kan deze container nu bekijken in Docker Desktop

![Screenshot 2025-05-25 211040](https://github.com/user-attachments/assets/d0b489b4-0b59-4461-921c-cdce62c37aeb)

- **`docker run -d --name phpmyadmin-demo --link mysqldbdemo:db -p 8081:80 phpmyadmin/phpmyadmin`**  
  Start een phpMyAdmin-container om je MySQL-database (`mysqldbdemo`) via een webinterface te beheren. De interface is bereikbaar via poort 8081 op je computer.

![Screenshot 2025-05-25 211411](https://github.com/user-attachments/assets/6ff5fe7d-8eb0-456e-903f-dfad98b3ec14)
![Screenshot 2025-05-25 212308](https://github.com/user-attachments/assets/bf4d4ba8-89a9-4a87-bd65-5447fc9ed08f)
![Screenshot 2025-05-25 212459](https://github.com/user-attachments/assets/1dc4eb37-3fd7-490a-888e-d5ee9883d831)
![Screenshot 2025-05-25 212724](https://github.com/user-attachments/assets/2e049abd-3833-433a-8a53-9ec90fe99fd7)
![Screenshot 2025-05-25 212728](https://github.com/user-attachments/assets/440c5274-4bb8-4f28-84f3-8d130e40d475)
![Screenshot 2025-05-25 212748](https://github.com/user-attachments/assets/79983ab4-29f2-4952-ada3-fba09f59842e)
![Screenshot 2025-05-25 212943](https://github.com/user-attachments/assets/8b037c1b-56d5-4609-82a9-5df120c5fefb)
![Screenshot 2025-05-25 213015](https://github.com/user-attachments/assets/fdfb1fac-7769-4528-8da7-6c8f1f75b1ab)
![Screenshot 2025-05-25 213140](https://github.com/user-attachments/assets/01526ef8-0e5b-48c0-aaa0-81269cec9b22)
![Screenshot 2025-05-25 214130](https://github.com/user-attachments/assets/9166bfb3-6b80-4c1a-8e1f-e9184e7ca99a)
![Screenshot 2025-05-25 214130](https://github.com/user-attachments/assets/2bb4ff37-8c49-4e5e-8aa4-06d000ae1710)
![Screenshot 20
![Screenshot 2025-05-25 214459](https://github.com/user-attachments/assets/2809dfc2-aca5-40a6-8c5c-6bbea47a806d)
25-05-25 214257](https://github.com/user-attachments/assets/0377a66a-4df8-4b70-a859-6e3a8b0eac70)
![Screenshot 2025-05-25 220506](https://github.com/user-attachments/assets/80dbc845-168d-4ca0-b63f-2e43e161ded1)
![Screenshot 2025-05-25 220522](https://github.com/user-attachments/assets/b190e0a8-0da3-4e97-88e1-5db847a1fd34)
![Screenshot 2025-05-25 220530](h
![Screenshot 2025-05-25 220848](https://github.com/user-attachments/assets/3e28cd0a-b7a1-44d0-bd0b-b405aad0d3a6)
ttps://github.com/user-attachments/assets/5944aa1d-fea9-4f93-be00-5335e60cfcaf)
![Screenshot 2025-05-25 220547](https://github.com/user-attachments/assets/7a9169cd-6163-4964-99e5-cde8c8a38e2e)
![Screenshot 2025-05-25 220609](https://github
![Screenshot 2025-05-25 221041](https://github.com/user-attachments/assets/8b0578a6-5ef1-4b18-bc38-cc9d2cf3f7ac)
.com/user-attachments/assets/a7b93ac2-e1bb-4385-a060-ed18e3592722)
![Screenshot 2025-05-25 220721](https://github.com/user-attachments/assets/cef53228-e09e-484d-a459-9660926f6eac)
![Screenshot 2025-05-25 221653](https://github.com/user-attachments/assets/2c26c93a-9c49-4d4f-8677-08f088773428)
![Screenshot 2025-05-25 224335](https://github.com/user-attachments/assets/06cb6357-f6c2-4f62-984b-8a170e18292b)
![Screenshot 2025-05-25 224442](https://github.com/user-attachments/assets/e93c7b12-adf4-4853-8cd1-d4b513ee57a8)
![Screenshot 2025-05-25 224451](https://github.com/user-attachments/assets/a167b578-6252-4461-8e59-64d2f577709c)
![Uploading Screenshot 2025-05-25 224525.png…]()
![Screenshot 2025-05-25 225357](https://github.com/user-attachments/assets/fde017e8-5172-4ce2-ab19-a44e3e980045)
![Screenshot 2025-05-25 225428](https://github.com/user-attachments/assets/0ea6826c-9bc6-421b-82ef-a9c97248314a)
![Screenshot 2025-05-25 225439](https://github.com/user-attachments/assets/6d83ca3b-28af-48f9-90d5-01ac65652272)
![Screenshot 2025-05-25 225714](https://github.com/user-attachments/assets/695ef616-d978-430f-962b-408b9cd10b10)

