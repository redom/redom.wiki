# What is RE:DOM?
RE:DOM (pronounced /ˈriːdəm/, like __freedom__ without the first letter) is a tiny turboboosted JavaScript library for creating user interfaces. With RE:DOM you can develop web apps with 100 % JavaScript and web standards with minimum abstractions. It's like writing vanilla JavaScript, but with some sugar on it.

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

      var hello = el('h1', 'Hello world!') // <h1>Hello world!</h1>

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
When creating view components, you can also use references while creating elements, but it's optional:
```js
class Hello {
  constructor () {
    this.el = el('h1',
      'Hello ',
      this.target = text('world'), // save reference to text node to avoid querying
      '!'
    );
  }
  update (data) {
    this.target.textContent = data;
  }
}
```
You don't have to use the class format if you don't want to:
```js
function Hello () {
  this.el = el('h1', 
    'Hello ',
    this.target = text('world'),
    '!'
  );
  this.update = function (data) {
    this.target.textContent = data;
  }
}
```