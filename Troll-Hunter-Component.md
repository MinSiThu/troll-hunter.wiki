# Building Component

Troll Hunter supports custom component since version 1.2.0.
Component makes your app better than any other featuers.

```javascript
TrollHunter.createComponent({
   name:"HelloWorld",
   parentEl:"nav",
   data:{
      message:"Troll Hunter App!"
   },
   template(state){
      return `
         <h1>${state.message}</h1>
      `
   }
})
TrollHunter.start();
```

```html
<template th-component="HelloWorld"></template>
```