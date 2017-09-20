
An easy way to create a simple stub is to use swaggerize-express which generates a node server based on the swagger json. 

## Generate server

Install yo and it's swaggerize generator:
```
npm install -g yo
npm install -g generator-swaggerize
```

Make a folder for the apistub somewhere, and download this json into it:
http://api.smallteaser.io/api-docs.json

Go to this folder, and run the generator:
```
yo swaggerize
```

Follow the instructions, supply api-docs.json when asked for.
Also check express as the framework.
When the generation is complete, there should be a **server.js** in the folder, including other generated files and folders.

## Middleware

Install CORS middleware:
```
npm install cors
``` 

Add to server.js
```
var cors = require('cors');
App.use(cors());
```

(Optional) Install Morgan for console logging:
```
npm install morgan
```

Add to server.js:
```
var morgan = require('morgan')

App.use(morgan('dev'))
```

## Reference

* https://github.com/krakenjs/swaggerize-express
* https://github.com/expressjs/cors
* https://github.com/expressjs/morgan