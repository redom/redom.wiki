# What is RE:DOM?
RE:DOM is a tiny turboboosted JavaScript library for creating user interfaces. With RE:DOM you can develop web apps with 100 % JavaScript and web standards with minimum abstractions. It's like writing vanilla JavaScript, but with some sugar on it.

# Getting started
Easiest way to get started is to create a simple HTML boilerplate page with RE:DOM imported:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>RE:DOM boilerplate</title>
    <style>
      body {
        font-family: sans-serif;
      }
    </style>
  </head>
  <body>
    <script src="https://redom.js.org/redom.min.js"></script>
    <script>
      var el = redom.el;
      var mount = redom.mount;

      var hello = el('h1', 'Hello world!'); // <h1>Hello world!</h1>

      mount(document.body, hello);
    </script>
  </body>
</html>
```

# Syntax
RE:DOM uses [HyperScript](https://github.com/dominictarr/hyperscript) syntax for creating HTML elements:
```js
el('h1', 'Hello world!'); // <h1>Hello world!</h1>

el('h1#hello', 'Hello!'); // <h1 id="hello">Hello!</h1>
el('h1.hello', 'Hello!'); // <h1 class="hello">Hello!</h1>

el('h1', { style: { color: 'red' } }); // <h1 style="color: red;"></h1>
el('h1', { style: 'color: red;' } }); // <h1 style="color: red;"></h1>

el('.hello',
  el('h1', 'Hello world!')
); // <div class="hello"><h1>Hello world!</h1></div>

```
When creating view components, you can also save references while creating elements, but it's optional:
```js
var el = redom.el;
var mount = redom.mount;

function Hello () {
  this.el = el('h1', 
    'Hello ',
    this.target = text('world'), // Save reference to avoid querying
    '!'
  );
  this.update = function (data) {
    this.target.textContent = data;
  }
}

var hello = new Hello();

mount(document.body, hello);
```
It's recommended to use a preprocessor and ES2015 format:
```js
import { el, mount } from 'redom';

class Login {
  constructor () {
    this.el = el('form#login', 
      this.email = el('input', { type: 'email' }),
      this.pass = el('input', { type: 'password' }),
      this.submit = el('button', { type: 'submit' }, 'Sign in')
    );
    this.el.onsubmit = e => {
      e.preventDefault();

      const { email, pass } = this;

      console.log(email, pass);
    };
  }
}

const login = new Login();

mount(document.body, login);
```

# App structure
It's recommended to create a base class and start building the app hierarchially:
```js
import { el, list, mount } from 'redom';

class App {
  constructor () {
    this.el = el('.app',
      this.menu = new Menu(),
      this.content = new Content()
    );
  }
  update (data) {
    this.menu.update(data);
    this.content.update(data);
  }
}

class Menu {
  constructor () {
    this.el = el('.menu',
      this.sections = list('.sections', MenuSection, 'id');
    );
  }
  update (data) {
    this.sections.update(data.sections);
  }
}

class Content {
  constructor () {
    this.el = el('.content',
      this.hello = el('h1', 
        'Hello ',
        this.target = text('world'),
        '!'
      )
    );
  }
  update (data) {
    this.target.textContent = data.hello;
  }
}

const app = new App();

app.update({
  sections: [
    { id: 'hello', name: 'Hello' }
  ],
  hello: 'RE:DOM'
});

mount(document.body, app);
```

..work in progress......