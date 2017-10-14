Assume `string === Glad.string` for the examples below.

- color
  - Produces a colorized string for stdout. `string.color('Oh No', 'red')`
  - Can be any color name supported by chalk.js

- deburr
	- converts unicode

    `string.deburr('♥') === 'love'`

  - converts short symbols

    `string.deburr('<3') === 'love'`

    `string.deburr('released w/ stuff') === 'released with stuff'`

    `string.deburr('live && loud') === live and loud'`

    `string.deburr(':) || sad') === 'smile or sad'`

  - converts Latin characters

    `string.deburr('À') === 'A'` <i>See fig s1 at the bottom of the page for a list of all supported characters</i>

  - converts Greek characters

    `string.deburr('α') === 'a'` <i>See fig s2 at the bottom of the page for a list of all supported characters</i>

  - converts Turkish characters

    `string.deburr('ş') === 's'` <i>See fig s3 at the bottom of the page for a list of all supported characters</i>

  - converts Russian characters

    `string.deburr('ф') === 'f'` <i>See fig s4 at the bottom of the page for a list of all supported characters</i>  

- slugify

  Creates a normalized slug from a string

  `string.slugify('San Francisco, CA') === 'san-francisco-ca'`

  `string.slugify('The brown fox w/ βeta') === 'the-brown-fox-with-beta'`

	`string.slugify('good news so you can :)') === 'good-news-so-you-can-smile'`

  If you need to create a multi-variable slug such as `first_name + " " + last_name` etc... consider allowing slugify to do the concatenation for you. `slugify` can receive "n" arguments which become concatenated to form additional segments of the slug.

  `string.slugify('how to create stuff', 'June 17 2017') === 'how-to-create-stuff-june-17-2017'`

- camelize

  `string.camelize("fooze-barz") === 'foozeBarz'`


- titleize

	`string.titelize("fooze barz") === 'Fooze Barz'`

- slasherize

  `string.slasherize("fooze barz") === "fooze/barz"`

- reverseSlasherize

	`string.reverseSlasherize("fooze barz") === "barz/fooze"`

- underscore

	`string.underscore("fooze barz") === "fooze_barz"`


- cleanSpaces

	`string.cleanSpaces("fooze  barz") === "fooze barz"

- endsWith

	`string.endsWith("fooze  barz fooze", "fooze") === true`

  `string.endsWith("fooze  barz", "fooze") === false`


- escape

	`string.escape("fred, barney, & pebbles") === "fred, barney, &amp; pebbles"


- unescape

	`string.unescape("fred, barney, &amp; pebbles") === "fred, barney, & pebbles"`

- escapeRegExp

  escapes a string for use in regexp

  `string.escapeRegExp('[lodash](https://lodash.com/)') === "\\[lodash\\]\\(https://lodash\\.com/\\)"`


- repeat

	`string.repeat("glad", 2) === "gladglad"`


- startsWith

	`string.startsWith("fooze  barz", "fooze") === true`

  `string.startsWith("x fooze  barz", "fooze") === false`


- words

	split a string based on words

  `string.words('fred, barney, & pebbles') === ['fred', 'barney', 'pebbles']`

  split a string based on words and keep elements by regexp

  `string.words('fred, barney, & pebbles', /[^, ]+/g) === ['fred', 'barney', '&', 'pebbles']`

- sentenceCase

	Capitalizes letters at the beginning of a string, and after periods.