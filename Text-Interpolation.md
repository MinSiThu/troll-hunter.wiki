# Text Interpolation

Troll-Hunter allows you to create reactive State and manipulate text interpolation.

Create a javascript state in Troll Hunter App!
```js
let state = {
    name:"Welcome from Troll Hunter App!"
}
let app = new TrollHunter(state);
app.init();
```
**_init_** is used when you want to start text interpolation

Set **_var_** attribute of h1 element in html.
```html
<h1 var="name"></h1>
```

To update **State**, you can use **_updateState_** method of _**app**_.
```javascript
state.updateState("name","App by Troll Hunter!")
```
