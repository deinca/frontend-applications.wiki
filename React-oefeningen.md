# React for beginners in 5 houres
**Hieronder komen de oefeningen te staan die heb gedaan gedurende cursus.** | [Bron: React Course](https://scrimba.com/p/p7P5Hd/cM7K3Hk)

## Oefening 1 | **ReactDOM & JSX**

```js
import React from 'react';
import ReactDOM from 'react-dom';

ReactDOM.render(<div><ul><li>Item</li><li>Item</li><li>Item</li></ul></div>, document.getElementById('root'));

```
**Oefening van freecodecamp.org** | [Bron](https://www.freecodecamp.org/learn/front-end-libraries/react/create-a-complex-jsx-element)

```js
// write your code here
const JSX = 

<div>
<h1>Hello World!</h1>
<p>This is my first app in react</p>
<ul>
<li>With an unoderlist</li>
</ul>
</div>
;
```

## Oefening 2 | **React Functional Components**

```js
import React from 'react';
import ReactDOM from 'react-dom';

function Myapp (){
  return (
    <div className="comp1">
    <h1>Loquino el latino</h1>
    <p>Todo esta chachi si voy a mis vacaciones favoritos como:</p>
    <ul>
    <li>The loquino island</li>
    <li>The lonqinoland</li>
    <li>The loquinotowers</li>
    </ul>
    </div>
  )  
};

ReactDOM.render( <Myapp/>, document.getElementById('root'));
```
```css
**Extra challenge**

body { 
    background: #010101;
    color: #e1e1e1;
}

h1 {
    border-bottom: 1px solid green;
    padding: 0 0 13px 0;
}

p {
    text-transform: uppercase;
    font-weight: 600;
}
```
## Oefening 3 | **React Parent/Child Component**
![ReactDom structure](https://github.com/Loquino/frontend-applications/blob/master/proces%20afbeeldingen/React%20capture.JPG)
### Parent Component
```js
import React from "react"
import Footer from "./Footer"
import Header from "./Header"
import MainContent from "./MainContent"

function App() {
    return (
        <div>
            <Header />
            <MainContent />
            <Footer />
        </div>
    )
}

export default App
```

### Child Components
```js
//header section
import React from 'react';

function Header (){
    return (
        <div>
            <header>
                <h1>Titel or logo</h1>
                <ul>
                    <li>Home</li>
                    <li>About</li>
                    <li>Contact</li>
                </ul>
            </header>
        </div>
    )
}

export default Header
```
```js
//main section
import React from 'react';

function MainContent (){
    return (
        <div>
            <main>
                <h2>This is my main content</h2>
            </main>
        </div>
    )
}

export default MainContent
```

```js
// Deze is al gemaakt door de docent
import React from "react"

function Footer() {
    return (
        <footer>
            <h3>This is my footer element</h3>
        </footer>
    )
}

export default Footer
```
## Oefening 4 | todo list 
import React from "react"

```js
function App() {
    return (
        <div>
            <input type="checkbox" />
            <p>Placeholder text here</p>
            
            <input type="checkbox" />
            <p>Placeholder text here</p>
            
            <input type="checkbox" />
            <p>Placeholder text here</p>
            
            <input type="checkbox" />
            <p>Placeholder text here</p>
        </div>
    )
}

export default App
```
## Oefening 5 | Styling REACT CSS classes

Bij React is het zo dat je classes kan maken zodanig dat het leesbaar in Vanilla JavaScript DOM API. Dit komt omdat V-JS de classes aanroept op de volgende manier: `document.getElementById("something").className += " new-class-name"` zo kan je classen manipuleren om ze bijvoorbeeld een ander klasnaam te geven. Daarom is het goed om te weten dat je de bij een REACT html tag `className=""` gebruikt ipv de standaard `class=""`
**Voorbeeld**
REACT
`<header className="navbar">This is the header</header>`
NORMAL HTML
`<header class="navbar">This is the header</header>`

### Complete site + Componeten en CSS

```html
<html>
    <head>
        <link rel="stylesheet" href="style.css">
    </head>
    <body>
        <div id="root"></div>
        <script src="index.pack.js"></script>
    </body>
</html>
```

```js

// index
import React from "react"
import ReactDOM from "react-dom"

import App from "./App"

ReactDOM.render(<App />, document.getElementById("root"))

// App (Parrent js file) 
import React from "react"

import Header from "./components/Header"
import MainContent from "./components/MainContent"
import Footer from "./components/Footer"

function App() {
    return (
        <div>
            <Header />
            <MainContent />
            <Footer />
        </div>
    )
}

export default App

// Componenten
// HEADER
import React from "react"

function Header() {
    return (
        <header className="navbar">This is the header</header>
    )
}

export default Header

// MAIN

import React from "react"

function MainContent() {
    return (
        <main className="main-content">This is the main section</main>
    )
}

export default MainContent

// FOOTER
import React from "react"

function Footer() {
    return (
        <footer className="footer">This is the footer</footer>
    )
}

export default Footer
```

```css
body {
    margin: 0;
}

.navbar {
    height: 100px;
    background-color: #333;
    color: whitesmoke;

    text-align: center;
    font-size: 30px;
    display: flex;
    justify-content: center;
    align-items: center;
}

.main-content {
    height: 5em;
    background-color: #e1e1e1;
    padding: 1em;
    font-size: 16px;
}

.footer {
    height: 100px;
    background-color: #333;
    color: whitesmoke;
    margin-bottom: 15px;
    text-align: center;
    font-size: 30px;
    display: flex;
    justify-content: center;
    align-items: center;
}
```
## Oefening 6| JSX to JavaScript and Back 

Bij het gebruik maken van JSX moeten we weten dat het een look a like is als normaal HTML maar het is en blijft javaScript xml. Binnen JSX kunnen is het mogelijk om javaScript te gebruiken. Dit is hartikke handig, je moet eens voorstellen dat je bepaalde componenten wil je een (HTML) JSX tag dynamisch maken door het volgende te doen.

### JSX in een line. 
Hieronder heb je een voobeeld waar je alleen binnen de acolades javaScript kan gebruiken.

```js
function App(){
  const firstName = "Loquino"
  const lastName = "Latino"
  
  return (
<h1>Hallo mijn naam is {firstName +''+ lastName}</h1> // Hallo mijn naam is Loquino Latino
  )
}
```
### JSX in gedeeltes.
Hieronder zie een voorbeeld waar je binnen een javaScript gedeelte wee JSX kan gebruiken, zodat je in verschillende stukjes javascript kan gebruiken tussen de acolades.
```js
function App(){
  const firstName = "Loquino"
  const lastName = "Latino"
  
  return (
<h1>Hallo mijn voornaam is {`${firstName} en mijn achternaam is ${lastName}`}</h1> // Hallo mijn voornaam is Loquino en mijn achternaam is Latino.
  )
}
```
Oefening 7 | Inline Styling 
React geeft jou de mogelijkheid om je website dynamischer te maken. Dit kan door inline styling toe te passen binnen JSX. Dit kan op twee manier, hieronder laat ik het zien met een paar voorbeelden. Zo ga het verschil tussen die twee manieren laten zien maar ook het verschil tussen de normale HTML versie JSX.

**Normale versie HTML**
`<h1 style="color: #FF8C00">Good night!</h1>`

### Inline styling objecten binnen JSX tags

`<h1 style="color: #FF8C00">Good {timeOfDay}!</h1>`

### Buiten de inline styling objecten JSX tags

**JSX versie**

```js
function App() {
  const styles = {
    color: "#FF8C00", 
    backgroundColor: "#FF2D00",
    fontSize: "200px"
  }
  
  return (
    <h1 style={styles}>Good {timeOfDay}!</h1>
  )
}
```

## Oefening 8 | Multiple component call

### Child component
```js
import React from "react"

function TodoItem() {
    return (
        <div className="todo-item">
            <input type="checkbox" />
            <p>Placeholder text here</p>
        </div>
    )
}

export default TodoItem
```
### Parrent component

```js
import React from "react"
import TodoItem from "./TodoItem"

function App() {
    return (
        <div className="todo-li">
            <TodoItem />
            <TodoItem />
            <TodoItem />
            <TodoItem />
        </div>
    )
}

export default App
```
## Oefening 9 | React props
Binnen react wordt er een parameter props gebruikt om bepaalde data in te laden in bepaalde gedeeltes binnen een functionele multiple component. Binnen de tutorial die heb gevolgd, wordt deze parameter uitgelegd binnen twee gedeeltes.

### Concept | Attributes binnen HTML
Binnen deze concept wordt de props vergeleken met de attributes in HTML. Binnen deze HTML kan je in bepaalde HTML tags attributes meegeven zoals: href="http//:www.jouwebsite", src="./jouwafbeelding" type="checkbox" ect.
```html
<body>
        <a href="https://google.com">This is a link</a>
        <input placeholder="First Name" name="" type=""/>
        <img src=""/>
</body>
```
## Zo kan je het gebruiken | Reuseable Components
Binnen react kunnen we multiple functional components maken (dat is hoe ik het benoem). Dit kan je toepassen voor verschillende doelen. Een doel hiervan is om content blokken dynamisch te maken. Hiervoor moet je denken aan blokken met bij voorbeeld:
1. [Afbeelding]
2. [Titel]
3. [Autor]
4. [Datum]

Deze elementen van een content blok of card zien we vaak op FaceBook of YouTube. Deze content kan dynamischer door ze in een list te zetten zodat je zo een website hebt met verschillende opgestapelde cards of content naast elkaar. De content die erop komt word uit een dataset opgehaald en gecompiled door de framework en vormgegeven door de client site in de browser. Dit uitgelegd kan ik hieronder met een voorbeeld verder uitleggen hoe een React component die kan en wat het mogelijk maakt dat dit uitgevoerd kan worden met de props parameter.

## Uitleg React Props
Om te beginnen laat ik hieronder een normale child component zien:

```js
import React from "react"

function ContactCard() {
    return (
        <div className="contact-card">
            <img src="http://placekitten.com/300/200"/>
            <h3>Mr. Whiskerson</h3>
            <p>Phone: (212) 555-1234</p>
            <p>Email: mr.whiskaz@catnap.meow</p>
        </div>
    )
}

export default ContactCard
```
Van deze component maken we straks functionele component en hierdoor kunnen we een dynamisch en multiple componenten. Voor dat dat gebeurt moeten we eerste weten wat de essentie is van het maken van een dynamische functie. Hieronder laat ik dit zien met een voorbeeld: 
```js
// Hieronder maken we een functie waar er twee parameters worden meegegeven. 
// Deze parameters worden terug geroepen met een functie dat `a` en `b` bij elkaar worden geteld.

function addNumbers(a, b) {
    return a + b
}
// Hierdoor kan je deze functie altijd gebruiken voor verschillende uitkomsten zoals hieronder.
addNumbers(5, 10) // 15
adsNumbers(13, 20) // 33
```
Een dynamische functie zoals je hierboven ziet, maak je voor het doel om het programma te gebruiken met verschillende parameters. (Is zeg maar te vergelijken met een gummybears fabriek, in deze fabriek is er een sjabloon gemaakt zodat alle beertjes hetzelfde vorm krijgen maar je kan ze andere kleuren met geven.)

Binnen React wordt dit ook gebruikt met een parameter die heet PROPS deze parameter haalt alle properties die een geëxporteerde component mee krijgt. Hieronder laat ik dat zien met een voorbeeld.

**COMPONENT**
```js
import React from "react"
// de functie met de parameter props
function ContactCard(props) {
    return (
        <div className="contact-card">
//hieronder worden de properties geroepen door de props en de values van de properties.
            <img src={props.imgUrl}/>
            <h3>{props.name}</h3>
            <p>Phone: {props.phone}</p>
            <p>Email: {props.email}</p>
        </div>
    )
}

export default ContactCard
```

**GEEXPORTEERDE COMPONENT MET PROPERTIES**
```js

            <ContactCard 
                name="Mr. Whiskerson" 
                imgUrl="http://placekitten.com/300/200" 
                phone="(212) 555-1234" 
                email="mr.whiskaz@catnap.meow"
            />
```
**COMPONENTEN MET EEN OBJECT (MET PROPERTIES)**
```js
<ContactCard 
 contact={
         {name: "Mr. Whiskerson", 
          imgUrl: "http://placekitten.com/300/200", 
          phone: "(212) 555-1234", 
          email: "mr.whiskaz@catnap.meow"}
         }
/>
```

### In het praktijk 

**INDEX**

```js
import React from 'react';
import ReactDOM from 'react-dom';

import App from './App';

ReactDOM.render(<App />, document.getElementById('root'));
```

**APPLICATIE**

```js
import React from 'react';

import MyJoke from './Joke.js';

function App(){
  return (
    <div>
      <MyJoke joke={{
          titel:"Joke 1",
          comment:"Het leven is wat men wilt zien"
      }}/>
        <MyJoke joke={{
            titel:"Joke 2",
            comment:"Wat maken we van een kebab!?"
        }}/>
      <MyJoke joke={{
          titel:"Joke 3",
          comment:"ORK ORK ORK eten doe je met een fork"
      }}/>  
    </div>
  )  
};

export default App;
```

**COMPONENT**

```js
import React from 'react'
import App from './App.js'

function MyJokes(props){
    return (
     <div className="block">
        <h1>{props.joke.titel}</h1>
        <p>{props.joke.comment}</p>
     </div>   
    )
}

export default MyJokes
```

**HTML**

```html
<html>
    <head>
        <link rel="stylesheet" href="style.css">
    </head>
    <body>
        <div id="root"></div>
        <script src="index.pack.js"></script>
    </body>
</html>
```

**CSS**

```css
body {
    margin: 0 5%;
}

.block {
    background: #ececec;
    padding: 1em;
    margin-bottom: 1em;
    border-radius: 5px;
    box-shadow: #000 0px 0.5px 5px;
}
```
## Oefening 10 | Mapping Components 
Met de vorige oefening konden we alleen multiple componenten met dezelfde waardes herbouwen. Nu we dit begrijpen kunnen we naar de volgende stap en dat is een REUSEABLE componenten maken met een willekeurige data (verschillende waardes). Dit noemen nerds Mapping. Mapping houd in dat je een high order function maakt. Deze functie draait tot aan de laatste data dat hij vind in de dataset. De dataset die in JSON gemaakt is, wordt er objecten met waardes gelezen. De high order function leest door middel van de map method alle objecten en kan je de waardes binnen het object gebruiken om ze weer te geven in een component. De waardes geef da mee als properties zodat de components de waardes lezen binnen props parameter. Dit laat ik hieronder met een voorbeeld zien. Je kan dit op twee manieren doen.

### Extend higher order function

```js
 const nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10] // dit is de data, deze wordt gezet in een variable "NUMS"
    const doubled = nums.map(function(num) { // in de variable doubled wordt de .map method met een functie zodat 
        return num * 2
    })
    console.log(doubled) // [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
    
```
### Arrow higher order function single
```js
 const nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10] 
    const doubled = nums.map( num => num * 2) 
    console.log(doubled) // [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
```

### Arrow higher order function multiple
```js
 const nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10] 
    const doubled = nums.map( num => {
                    return (
                             num * 2
                           )
                    }) 
    console.log(doubled) // [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
```
###  In het praktijk
// INDEX

```js
import React from 'react'
import ReactDOM from 'react-dom'

import App from "./App"

ReactDOM.render(<App />, document.getElementById('root'))
```
// APP COMPONENT
```js
import React from "react";
import Product from './Product';
import productsData from "./vschoolProducts"; // hiermee haal ik de database op

function App() {
// Hieronder maak ik een variable waar ik met de .map method een loop maak door de data. Binnen de .map method parameter wordt er gezegt dat voor elke data haal je de product component en maak je properties aan met de data values die je wilt meegeven als props in de componeten.

    const productComponents = productsData.map(product => <Product key={product.id} 
    name={product.name} description={product.description} price={product.price}/>)
  return (
    <div>
        {productComponents}
    </div>
  )
}

export default App
```
//PRODUCT CHILD COMPONENT
```js

import React from 'react';
import App from './App.js';

function Product(props){
    return (
        <div>
            <h1>{props.name}</h1>
            <p>{props.description}</p> 
            <p>{props.price}</p>
        </div>
    )
}

export default Product;
```
## Oefening react todo phase 3
```js
import React from "react"
import TodoItem from "./TodoItem"
import todosData from "./todosData"

function App() {
    const TodoComponenten = todosData.map(list => <TodoItem key={list.id} value={list.completed} name={list.text}/>)
    return (
        <div className="todo-list">
            {TodoComponenten}
        </div>
    )
}

export default App
```
```js
import React from "react"

function TodoItem(props) {
    return (
        <div className="todo-item">
            <input type="checkbox" checked={props.value}/>
            <p>{props.name}</p>
        </div>
    )
}

export default TodoItem
```
## Oefening 11 | Class-based Component
In de opdrachten dat ik hiervoor heb gemaakt heb ik functies gebruikt om componenten aan te maken. Deze componenten kunnen ook worden gebouwd met EJS 6 classes. Zo kan je digitale logica meegeven in binnen het `render` method. Dit betekent dat de logica eerst wordt uitgevoerd voordat de class uitgevoerd wordt. Hieronder laat ik de twee versies zien:

```js
import React from "react"
import ReactDOM from "react-dom"

class App extends React.Component{
    render(){
        return (
            <div>
                <Header username='Loquino'/>
                <Greeting />
            </div>
        )
    }
}
// // #1
// class App exten() {
//     return (
//         <div>
//             <Header />
//             <Greeting />
//         </div>
//     )
// }
class Header extends React.Component{
    render (){
        return (
        <header>
            <p>Welcome, {this.props.username}!</p>
        </header>
        )
    }
}

// // #2
// function Header(props) {
//     return (
//         <header>
//             <p>Welcome, {props.username}!</p>
//         </header>
//     )
// }

class Greeting extends React.Component{
    render (){
        const date = new Date()
        const hours = date.getHours()
        
        let timeOfDay
    
        if (hours < 12) {
            timeOfDay = "morning"
        } else if (hours >= 12 && hours < 17) {
            timeOfDay = "afternoon"
        } else {
            timeOfDay = "night"
        }
        
        return (
            <h1>Good {timeOfDay} to you, sir or madam!</h1>
        )
    }
}

// // #3
// function Greeting() {
//     const date = new Date()
//     const hours = date.getHours()
//     let timeOfDay
    
//     if (hours < 12) {
//         timeOfDay = "morning"
//     } else if (hours >= 12 && hours < 17) {
//         timeOfDay = "afternoon"
//     } else {
//         timeOfDay = "night"
//     }
//     return (
//         <h1>Good {timeOfDay} to you, sir or madam!</h1>
//     )
// }

ReactDOM.render(<App />, document.getElementById("root"))
```
### debug state practice
**With bugs**
```js
import React from "react"

// Challenge:
// Given an incomplete class-based component without a constructor, 
// add a constructor and initialize state to fix the broken component.

class App extends Component() {
    return (
        <div>
            <h1>{this.state.name}</h1>
            <h3>{this.state.age} years old</h3>
        </div>
    )    
}

export default App

```

**Without bugs**
```js
import React from "react"

class App extends React.Component {  // Hier beginnen we met de class aan te maken.
    constructor() {  // Er wordt een constructor aangemaakt om waardes mee te geven.
        super() // De global function roept allemaal goederen uit de parrent(SUPER)class **DEZ FUNCTIE MOET ALTIJD GEBRUKT WORDEN ALS JE EEN CONSTRUCTOR AANMAAKT**
        this.state = { // Met deze state maken we een object
            name:'Loquino', // met bepaalde objecten
            age:'25'
        }
    }
    render(){
        return (
            <div>
                <h1>{this.state.name}</h1>
                <h3>{this.state.age} years old</h3>
            </div>
        )   
    } 
}

export default App

```
### State practice 2

```js
// We zetten import open zodat we de react libery kunnen gebruiken
import React, {Component} from 'react';

// We maken een class aan waarbij we een React component aanmaken 
class App extends React.Component {
// We zetten binnen deze component een constructor, 
// zodat we gebruik kunnen maken van de state 
// (_The State of a component is an object that holds some 
// information that may change over the lifetime of the component.(“ReactJS | State in React - GeeksforGeeks,” 2018)_).
    constructor(){
        super(); // Super functie is vraagt de parrent class om de goederen te gebruiken
                //(https://stackoverflow.com/questions/40433463/what-does-calling-super-in-a-react-constructor-do)
        this.state = {
            estado: false
        }
    }
// Met de Render methode kunnen we logica meegeven voor dat de component uitgevoerd wordt binnen de return functie.
    render(){
// We maken een let variabel ( zie het als een potje waar we straks de waardes binnen de state in de constructor methode kunnen veranderen)
        let elEstado
// We maken een if else condition functie zodat we een bepaalde logica kunnen meegeven aan de state. 
        if (this.state.estado === true){ // Als de waarde van de state object is waar (true) zet de onderstaande conditie zien
            elEstado = 'Estas' // Estas en linea!
        }
        else {  // Als waarde niet waar (false) is, zet de onderstaande conditie
            elEstado = 'No estas'
        }
        return(
            <div>
                // Binnen de JSX roep de state object op.
                <h1>{elEstado} en linea!</h1>
            </div>
        )
    }
}

export default App
```
## Oefening 12 | Handling Events in React

```js
import React from "react"
//Hieronder in een functie waar die 'I was clicked' uitprint, deze functie wordt later geroepen binnen een mouse event propertie geroepen/gebruikt
function handleClick() {
    console.log("I was clicked")
}

// https://reactjs.org/docs/events.html#supported-events

function App() {
    return (
        <div>
            // Ik maak hier een anomymous arrow function zodat de mouse event in de conlose.log 'I was hovered' kan uitprinten als ik over de afbeelding met mijn mouse hover.
            <img onMouseOver={() => console.log('I was hovered')} src="https://www.fillmurray.com/200/100"/>
            <br />
            <br />
            // hieronder wordt een mouse event gebruikt die uit de handleClick wordt geroepen.
            <button onClick={handleClick}>Click me</button>
        </div>
    )
}

export default App

```
## Oefening 13 | React setState: Changing the state

```js

import React from "react"

class App extends React.Component {
    constructor() {
        super()
        this.state = {
            count: 0
        }
// Om de waardes van de state te kunnen veranderen ga ik mijn eigen method functie aanmaken. 
        this.handleClick = this.handleClick.bind(this)
    }

// Hieronder maken we een eigen method waar een functie wordt uitgevoerd zodra er op de onClick React event wordt gelickt
    handleClick() {
// Binnen deze method wordt er een React setState method gebruikt.
        this.setState(prevState => {  
// In deze setState maken we een functie waar de ik de waarde van de parrent sate kan veranderen door de waarde op te 
// tellen binnen een object. Deze vraag ik terug met de return in een anonymous function waar ik een parameter gebruikt 
// met de huidige waarde in de state.
            return {
                count: prevState.count +1
            }

// hieronder een aantekening van een normale functie ipv een arrow functie.
            // function  (prevState){ 
            //     return {
            //         count: prevState.count +1
            //     }
        })
    }

    render() {
        return (
            <div>
                // Hieronder haal de waarde binnen de huidige state in een h1
                <h1>{this.state.count}</h1>
                // Hieronder haal ik de waaarde (binnen deze class) uit de handleClick method.
                <button onClick={this.handleClick}>Change!</button>
            </div>
        )
    }
}

export default App
```
