Glad will automatically handle sessions for you. 
However, sometimes you may not want this, or you have a different use case.
If you remove the session object key from `config.js`, Glad will not handle sessions for you. 
It will be up to you to implement it on your own. 
You would likely want to do this in `middleware.js`. 
You can also do a hybrid implementation where glad will handle the session in some cases, and not in others.
In order to accomplish this, you will need to create a file in your App's root directory called session.js.
This file should export a method that receives `req, res, next` and returns a Promise. If you resolve the promise with true, Glad will use it's session middleware, if you resolve with false, Glad will not use session middleware for the request. This allows you to choose whether or not you want to use a session on a request by request basis. It's important that if you do resolve with false, that you invoke `next()`, otherwise the middleware chain will halt and the request will stall then timeout. Futhermore, if you resolve with true, do not invoke `next()`.

#### TLDR:

- if you create a file named session.js, Glad will route the middleware through it first.
- session.js must return a Promise
- resolving true tells Glad to implement the session.
- resolving false tells Glad not to implement the session.
- invoking `next()` and resolving with `true` is a bad idea.
- not invoking `next()` and resolving with `false` will break your App.
- if you don't create the session.js file, Glad will handle sessions normally.
- If you don't want to use sessions at all, remove the session object key from `config.js`
