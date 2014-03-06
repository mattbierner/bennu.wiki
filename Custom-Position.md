Position objects track the current position in the input stream.

The default Position type, `parse.Position`, only tracks an index in the input stream. For other cases, custom position types can be used without using a [[custom parser state|Custom-Parser-State]].

A custom position also allows you to define user data that is updated when input is consumed, such as tracking the previously consumed character.

## Custom Position API
All custom position functions must be side effect free and referentially transparent. Positions must be immutable.

### customPosition.increment(tok, restOfInput)
Return the next position having consuming token 'tok', with remaining input `restOfInput`.

### customPosition.compare(otherPos)
Compares this position to 'otherPosition'.
Return a number less than, equal to, or greater than zero if this position is before, at, or ahead of 'otherPos' in the input stream.

### customPosition.toString()
Return a human readable string for this position. Used for error messages.


