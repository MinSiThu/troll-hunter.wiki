# Conditional Rendering

TrollHunter allows Conditional Rendering.

**_if_** attr of an html element allows element to show up or not.
_**if**_ attribute value should be **boolean** type. **(Recommend)**

```css
.box{
   width:100px;
   height:100px;
   background-color:orange;
}
```

```html
<div class="box" if="showCounter"></div>
```

```javascript
let state = {
    showCounter:true
}
let app = new TrollHunter(state);
state.showCounter = !state.showCounter;
app.updateState("showCounter",state.showCounter);
```