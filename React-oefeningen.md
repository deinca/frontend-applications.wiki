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