In dit project was routing niet echt nodig maar ik heb wel geleerd hoe het moet in de periode, dus dacht ik dat het geen kwaad kon om het te implementeren. 
Het is even wat documentatie ( & StackOverflow) lezen maar daarna is het eigenlijk vrij goed te doen.
Er is namelijk een npm package voor; `react-router-dom`. Dit zorgt ervoor dat je client-side kan routen.

Hieronder zie je een opzet van routing van  mijn App.js. Al deze code is neit zichtbaar in je browser en begeeft zich 'achter de schermen'.

### App.js
```js
import React from 'react';
import { BrowserRouter as Router, Route, Routes } from "react-router-dom";

function App() {
    return (
        <Router> // hiermee begin je
            <div className='app'>
                <NavBar />
                <Routes> // hierin definieer je paths
                    <Route path='/' element={<Home />} /> // voor elke pagina moet je een aparte route met daarin het component die je renderen.
                    <Route path='/about' element={<About />} />
                </Routes>
        <Footer />
            </div>
        </Router>
    )
}

export default App;

```

### Navigation
Hieronder zie je mijn navigatie voor deze applicatie. Het is erg simpel, je gebruikt namelijk een Link tag om aan tegeven waar je naartoe zal gaan navigeren. Dit wordt later omgezet in een <a> element.
```js
<div className="nav">
    <ul>
        <li>
            <Link to="/">Home</Link>
        </li>
        <li>
            <Link to="/about">About</Link>
        </li>
    </ul>
</div>
```

### Bronnen
https://v5.reactrouter.com/web/guides/quick-start     
https://stackoverflow.com/questions/63124161/attempted-import-error-switch-is-not-exported-from-react-router-dom