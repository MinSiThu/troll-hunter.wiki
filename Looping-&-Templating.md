# Looping 

**TrollHunter** allows looping and templating.

```javascript
let state = {
    people:["john","simon","carter"]
}
let templates = {
    peopleProfile(value,index){
       return `
            <h3>${index}. ${value}</h3>
       `;
    }
}
let app = new TrollHunter(state);
app.setTemplates(templates);
```

In html file,
```html
<div loop="people" template="peopleProfile"></div>
```
