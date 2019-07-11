# Event Handling

Event handling in **TrollHunter** is so easy!

## on
**_on_** attribute of html element is used to listen on that element.
Attribute value can be real javascript event, eg; **_click,mouseout,submit,etc_**.

## action
**_action_** attr of html element is used to set event listener of an element.
Attribute values are js-function names that are set By **setActions** of troll-hunter app.
```html
<button on="click" action="LOGGER">Add</button>
```

```javascript
let actions = {
    LOGGER(){
       console.log("button clicked!")
    }
}
let app = new TrollHunter();
app.setActions(actions);
```
