Een React applicatie heeft vaak erg veel verschillende componenten. Om ervoor te zorgen dat er structuur in je project blijft, wordt het aangeraden om modulair te werken. Hoe zou de structuur van zo'n applicatie eruit kunnen zien?

#### Public folder
* index.html
* logo.png

#### src folder
 **components folder**
 - Header.js
 - Nav.js
 - Title.js
 - d3Graph.js
 - Footer.js

Onderstaande items staan boven de components folder en gelijk aan src
* App.css
* App.js
* index.js
* index.css

`index.js` is dan jouw acces point. Dit is het bestand die aan de browser doorgeeft waar jouw app moet beginnen met renderen. Vanuit daar worden er naar de `imports` gekeken die bovenaan in je bestand staan en gaat op zoek naar die bestanden. Daarom is het zo belangrijk dat alles de goede benaming heeft en op de juiste manier geëxporteerd is. 
Wanneer je in de terminal `create-react-app` gebruikt, krijg je een boilerplate van een standaard react app, dit maakt je leven al een stuk makkelijker.