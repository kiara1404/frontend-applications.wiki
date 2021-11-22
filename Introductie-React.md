Ik ben begonnen met een `npx create-react-app hello-world` command in mijn terminal. Hierbij kreeg ik een heleboel files die ik nog niet nodig had of begreep, dus heb ik het geminimaliseerd. 
Ik ben begonnen met de documentatie van [React](https://reactjs.org/docs/) te lezen. Na een tijdje ben ik begonnen om de voorbeelden die zij in de documentatie geven, zelf toe te passen. Ik heb de belangrijkste bevindingen hieronder gezet;

### Components & render()

```js
import React from 'react';
import ReactDOM from 'react-dom';


function Welcome(props) {

  return (
      <h1>Hello, {props.name}</h1>
  );

}
function App() {
  return (
    <div>
      <Welcome name="Wes" />
      <Welcome name="Kiara" />
      <Welcome name="Gaby" />
    </div>
  )
}



ReactDOM.render(
  <App />,
  document.getElementById('root')
);


```

### Maak een klok met React

```js
function tick() {
  const element = (
    <div>
      <h1>Hello, world!</h1>
      <h2>It is {new Date().toLocaleTimeString()}.</h2>
    </div>
  );
  ReactDOM.render(
    element,
    document.getElementById('root')
  );
}

setInterval(tick, 1000);

```
De klok hierboven werkt naar behoren in de browser doordat de callback functie `setInterval(tick, 1000)` ervoor zorgt dat de `render()` functie elke keer opnieuw wordt aangeroepen. Normaal gesproken hoort een render() maar één keer aangesproken te worden. Dus heb ik met behulp van de [React documentatie](https://reactjs.org/docs/state-and-lifecycle.html) deze code omgebouwd naar een goed werkende en herbruikbare component.

Je begint met het maken van een nieuwe component en zet hierin de bovenstaande code:
```js
function Clock(props) {
  return (
    <div>
      <h1>Hello, world!</h1>
      <h2>It is {new Date().toLocaleTimeString()}.</h2>
    </div>
  );
}

  function tick() {
    ReactDOM.render(
      <Clock date={new Date()} />, document.getElementById('root')
    )
  }


setInterval(tick, 1000)
```
Met het voorbeeld hierboven houdt je wel hetzelfde probleem als eerst; door de setInterval() wordt de render() functie elke keer opnieuw aangeroepen. Ook wil je dat update van de UI (de render() functie) een deel uitmaakt van de Clock component. Je wil de code hieronder schrijven en ervoor zorgen dat de UI elke seconde ge-update wordt.
```js
ReactDOM.render(
<Clock />,
document.getElementById('root')
);
```

Om ervoor te zorgen dat dit lukt moet je dus een `state` toevoegen aan de `Clock` component. Een state in JavaScript is vergelijkbaar met `props` maar het is private en volledige gecontroleerd bij het component.

#### Converting a Function to a Class:
``` 
1. Create an ES6 class, with the same name, that extends React.Component.
2. Add a single empty method to it called render().
3. Move the body of the function into the render() method.
4. Replace props with this.props in the render() body.
5. Delete the remaining empty function declaration.
```
```js
class Clock extends React.Component { // hier heb je Clock een class gemaakt
  constructor(props) { // bij een class kan je één constructor gebruiken
    super(props);
    this.state = { date: new Date() };
  }

// dezez functie zorgt ervoor dat
  componentDidMount() {
    this.timerID = setInterval(
      () => this.tick(),
      1000
    );
  }
  componentWillUnmount() {
    clearInterval(this.timerID);
  }

  tick() {
    this.setState({
      date: new Date()
    })
  }

  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>It is {this.state.date.toLocaleTimeString()}.</h2>
      </div>
    );
  }
}

ReactDOM.render(
  <Clock />,
  document.getElementById('root')
);

```
![](https://github.com/kiara1404/frontend-applications/blob/main/klok.gif?raw=true)


### Bronnen
https://reactjs.org/docs/components-and-props.html    
https://reactjs.org/docs/state-and-lifecycle.html     
https://learn.co/lessons/react-component-mounting-and-unmounting    
