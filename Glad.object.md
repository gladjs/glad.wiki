Assume object refences Glad.object

- get

  Pick a value from an object
  ```
    let o = {foo: {bar : 'foobar' }};
    object.get(o, 'foo.bar') => 'foobar'
  ```

- extend

  Extend `object at argument 1` with `object at argument 2,3,4,n`. The order of extension is from left to right. Duplicate values will be taken from the right-most arguments.

  ```
    let src = {one: 1};
    let ext = {two: 2};
    assert.deepEqual(object.extend(src, ext), {one: 1, two: 2})
  ```

  ```
    let src = {one: 1};
    let ext = {two: 2};
    let ext2 = {three: 3};
    assert.deepEqual(object.extend(src, ext, ext2), {one: 1, two: 2, three: 3});
  ```

  ```
    let src = {one: 1};
    let ext = {one: 2};
    let ext2 = {three: 3};
    assert.deepEqual(object.extend(src, ext, ext2), {one: 2, three: 3});
  ```

  ```
    let src = {one: 1};
    let ext = {two: 2};
    let ext2 = {two: 3};
    let ext3 = {two: 4};
    assert.deepEqual(object.extend(src, ext, ext2, ext3), {one: 1, two: 4});
  ```

- hasPath

  return a boolean value if an object contains a path

  ```
    let src = {one: 1};
    assert.equal(object.hasPath(src, 'one'), true);
    assert.equal(object.hasPath(src, 'one.value.at.nowhere'), false);
  ```

- clone

  return a new object

  ```
    let src = {one: 1, two: {a: 1}};
    assert.deepEqual(object.clone(src), {one: 1, two: {a: 1}});
  ```

  new object should not be passed by reference

  ```
    let src = {one: 1, two: {a: 1} };
    let src2 = object.clone(src);
    src2.two.a = 3;
    assert.equal(src.two.a, 1);
    assert.equal(src2.two.a, 3);
  ```

- set

  set a value at the given path (null/undefined safe)

  ```
    let src = {};
    object.set(src, 'foo', 1);
    assert.equal(src.foo, 1);
  ```

  ```
    let src = {};
    object.set(src, 'foo.bar.baz.x', 1);
    assert.equal(src.foo.bar.baz.x, 1);
  ```

- arrayToObject

	convert an array of arrays to an object

  ```
    let arr  = [['a', 1], ['b', 2]];
    let o = object.arrayToObject(arr);
    assert.equal(o.a, 1);
    assert.equal(o.b, 2);
  ```

- invert

	invert an object (Destructive)    

  ```
    let o = {a: 'A', b: 'B'};
    object.invert(o);
    assert.deepEqual(o, {A: 'a', B: 'b'});
    assert.equal(o.a, undefined);
  ```

- createShallowInvertedClone

  Creates an inverted shallow clone of an object. This is particulary useful when creating data maps. As an example say that you want an Object called usStatesToAbbreviations that acts as a map of U.S States to their respective abbreviation. It would be easy to create the inverse object from it via `createShallowInvertedClone`, which would generate a map of U.S State Abbreviations to their respective State.

  ```
    let o = {a: 'A', b: 'B'};
    let x = createShallowInvertedClone(o);  // Glad.object.createShallowInvertedClone
    assert.deepEqual(x, {A: 'a', B: 'b'});
    assert.equal(x.a, undefined);           // Non-inverted keys should not be present
    assert.deepEqual(o, {a: 'A', b: 'B'});  // Original should be non-inverted
  ```

- select

	select keys from an object (creates a new object)

  ```
    let o = {name: 'fred', email: 'me@mail.com', password: 'secretSquirrel'};
    let fields = object.select(o, 'name', 'email');
    assert.deepEqual(fields, {name: 'fred', email: 'me@mail.com'});
  ```

  select keys from an object via Array

  ```
    let o = {name: 'fred', email: 'me@mail.com', password: 'secretSquirrel'};
    let fields = object.select(o, ['name', 'email']);
    assert.deepEqual(fields, {name: 'fred', email: 'me@mail.com'});
  ```

- drop  

	drop keys from an object

  ```  
    let o = { name: 'fred', email: 'me@mail.com', password: 'secretSquirrel' };
    object.drop(o, 'password');
    assert.deepEqual(o, {name: 'fred', email: 'me@mail.com'});
  ```

  drop keys from an object via Array

  ```
    let o = { name: 'fred', email: 'me@mail.com', password: 'secretSquirrel'  
    object.drop(o, ['password']);
    assert.deepEqual(o, {name: 'fred', email: 'me@mail.com'});
  });
  ```

- selectCombination

 	select values from multiple objects and create a new one

	```
    let a = {
      name: 'fred',
      email: 'me@mail.com',
      password: 'secretSquirrel'
    };
    let b = { sid: '8372487234', last_visit: new Date()};
    let c = { likes : 'stuff', knows: 'things'};
    let o = object.selectCombination([a, b, c], 'name', 'email', 'last_visit', 'likes', 'knows');
    assert.deepEqual(o, { name: 'fred', email: 'me@mail.com', last_visit: b.last_visit, likes : 'stuff', knows: 'things'});
  });
	```

- format

	Create a new object from an existing one, but reformat the keys.
  Individual arguments such as 'email' or 'name' copy the value for the respective key to the new object maintaining the same key name. In order to map a value from the existing array to a new key on the new object, you use an array. [`destination path`, `source path`].

  ```
    let a = {
      name: 'fred',
      email: 'me@mail.com',
      data: {
        stuff: { a: 'a', b: 'b'},
        more : { c: 'value'}
      }
    };

    let o = object.format(a, 'name', 'email', ['stuff', 'data.stuff.a' ], ['value', 'data.more.c']);

    assert.deepEqual(o, {
      name: 'fred',
      email: 'me@mail.com',
      stuff: 'a',
      value : 'value'
    });

  });
  ```

  Format the keys using an array

  ```
    let a = {
      name: 'fred',
      email: 'me@mail.com',
      data: {
        stuff: { a: 'a', b: 'b'},
        more : { c: 'value'}
      }
    };

    let o = object.format(a, [
      'name',
      'email',
      ['stuff', 'data.stuff.a' ],
      ['value', 'data.more.c']
    ]);

    assert.deepEqual(o, {
      name: 'fred',
      email: 'me@mail.com',
      stuff: 'a',
      value : 'value'
    });

  });
  ```

- explode

 	Explode an object

  ```

    let row = {
      'id': 2,
      'contact.name.first': 'John',
      'contact.name.last': 'Doe',
      'contact.email': 'example@gmail.com',
      'contact.info.about.me': 'classified',
      'devices.0': 'mobile',
      'devices.1': 'laptop',
      'some.other.things.0': 'this',
      'some.other.things.1': 'that',
      'some.other.stuff.0.key': 'stuff'
    };

    object.explode(row);

    assert.deepEqual(row, {
      "id": 2,
      "contact": {
        "name": {
          "first": "John",
          "last": "Doe"
        },
        "email": "example@gmail.com",
        "info": {
          "about": {
            "me": "classified"
          }
        }
      },
      "devices": [
        "mobile",
        "laptop"
      ],
      "some": {
        "other": {
          "things": [
            "this",
            "that"
          ],
          stuff : [{
            key : "stuff"
          }]
        }
      }
    });
  });
  ```