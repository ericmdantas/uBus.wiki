Can I extend μBus like I can extend Node's EventEmitter?

Yes, definitely. It'd be the same as you do in Node:

```js
  class MyClass extends Bus {
     constructor() {
       super();
     }
  }

  let myInstance = new MyClass();

  myInstance.on('some-event', (info) => {
    console.log(info);
  });

  setTimeout(() => {
     myInstance.emit('some-event', ':D');
  }, 1000);
```