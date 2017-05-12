# How to create a handler using these skeleton

***

For create a handler in application is only necesary follow these steps:

1. Import BaseHandler class

```javascript
const BaseHandler = require('../core/base-handler');
```

2. Extends from BaseHandler

```javascript
class AddressHandler extends BaseHandler
```

3. Make a constructor and set the custom vars to use in handler

```javascript
constructor(server) {

    super(server);  //call parent constructor

    this.serializer = 'addresses'; //set the serializer to use, by default it not set

    this.model = this.em.getModel('address'); //set the entity model to pass to service

    this.relatedEntities = null; //set the others model that entity model has relationships example:[this.em.getModel('phone'), this.em.getModel('street')]

}
```
If you prefer change service to use in base handler instead of *crud*, you need define inside a constructor the service to use:

```javascript
this.service = this.getService('other-service');
```

5. Export the handler

```javascript
module.exports = AddressHandler;
```




