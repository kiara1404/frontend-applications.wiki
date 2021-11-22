Ik ben begonnen met een `npx create-react-app hello-world` command in mijn terminal. Hiierbij kreeg ik een heleboel files die ik nog niet nodig had of begreep, dus heb ik het geminimaliseerd. 
Ik ben begonnen met de documentatie van [React](https://reactjs.org/docs/) te lezen. Na een tijdje ben ik begonnen om de voorbeelden die zij in de documentatie geven, zelf toe te passen. Ik heb de belangrijkste bevindingen hieronder gezet;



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

### Bronnen
https://reactjs.org/docs/components-and-props.html    