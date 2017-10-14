The examples below assume the following constants are declared.

```
const { generate, create, timeCoded, timeDecoded } = Glad.token;
```

** Uniqueness **

The probability is extremely low that duplicate tokens will be created if you are generating long enough tokens. However, it can happen.

Uniqueness is not built in. It's up to you to ensure uniqueness. If uniqueness is crucial to your use case, please use something more robust or add to the token using unique things such as a database record id.

** Radix **

The default Radix is url safe so your tokens can safely be used in URLs.
`ABCDEFGHIJKLMNOPQRSTUVWXYZ-0987654321_abcdefghijklmnopqrstuvwxyz`

You can use your own radix or view the ones available under `Glad.token.radixes`.

** create a 6 character token **

`generate(6);`

** create a 12 character token **

`generate(12);`


** create a new tokenizer from a provided radix **

```
let myTokenizer = create('0123456789');
myTokenizer.generate(6) => 6 characters, only digits
```

** create a TimeEncoded Token **

	`let timeToken = timeCoded()`

** decode a TimeEncoded Token **

	`let tokenCreatedAt = timeDecoded(timeToken)`


