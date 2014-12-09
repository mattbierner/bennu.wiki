## Modules
[[parse|parse]] - Core parsers and functionality.
  * [[Running|parse#running]] - Running parsers and extracting results.
  * [[Basic Parsers|parse#basic-parsers]] - The four basic parsers from which all of Bennu's functionality is built.
  * [[Sequencing|parse#sequencing]] - Combinators to execute parsers sequentially.
  * [[Choice|parse#choice]] - Combinators for choosing between multiple potential parsers.
  * [[Enumeration|parse#enumeration]] - Combinators for building lists of results.
  * [[Tokens|parse#tokens]] - Basic token parsing.
  * [[State Interaction|parse#state-interaction]] - Querying and changing the parser or user state.
  * [[Memoization|parse#memoization]] - Memoizing a parser.
  * [[Objects|parse#objects]] - Objects used in the API.
  * [[Parser Creation|parse#parser-creation]] - Helpers for defining parsers.
  * [[Error Objects|parse#errors]] - Error objects returned when parsing fails.

[[lang|lang]] - More complex combinators useful for parsing languages.

  * [[Iterative|lang#iterative]] - Combinators that run a parser a set number of times.
  * [[Order|lang#order]] - Combinators that run parses in order. Includes parsing things like lists.
  * [[Chain|lang#chain]] - Chain combinators.

[[text|text]] - Parsers for text data.

  * [[Text|text#text]] - Standard parsers for strings and characters.
  * [[Built In Character Set Parsers|text#built-in]] - Parsers for standard character sets such as digits or letters.

[[incremental|incremental]] - Running unmodified parsers incrementally.


## Extension
* [[Parser State|parser-state]] - The default parser state object, its interface, and defining custom states. 
* [[User Data|user-data]] - Threading arbitrary data through a parser.
* [[Position|position]] - Position objects and threading arbitrary, position aware user state though a parser.