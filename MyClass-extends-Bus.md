Can I extend μBus like I can extend Node's EventEmitter?

Yes, definitely. It'd be the same as you do in Node:

```js
  class MyClass extends Bus {
     constructor() {
       super();
     }

     yo() {
        this.emit('yo!', {cool: true});
     }
  }

  let myInstance = new MyClass();

  myInstance.on('some-event', (info) => {
    console.log(info); // ':D'
  });

  myInstance.on('yo!', (info) => {
    console.log(info); // {cool: true}
  });

  myInstance.yo();

  setTimeout(() => {
     myInstance.emit('some-event', ':D');
  }, 1000);
```