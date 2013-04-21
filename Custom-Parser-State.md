For most use cases, the default parser state object, 'parse.ParserState' works fine. It supports custom position types as well as user state object that can attach arbitrary data to parser states. However, if a parser needs custom logic for getting tokens or advancing the input stream, a custom parser state can be provided.

## Parser State Object API
All custom parser state functions must be side effect free and referentially transparent. State objects must be immutable.

### customParserState.eq(otherState)
Is this state equal to 'otherState'?

### customParserState.next(tok)
For consumed token 'tok', return the next parserState.

### customParserState.input
Return the current input stream. This must be a valid Nu stream.

### customParserState.position
Return a position object for the current position in the input stream.

### customParserState.userState
Return the userState object associated with this parser state.

### customParserState.setInput(newInput)
Return a new parser state with input 'newInput'.

### customParserState.setPosition(newPosition)
Return a new parser state with position 'newPosition'.

### customParserState.setUserState(newUserState)
Return a new parser state with userState 'newUserState'.
