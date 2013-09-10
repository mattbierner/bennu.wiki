# parse/parse

## Objects

### parse.Position
Default object used to track the parser's position in the input stream.
'parse.Position' simply keeps track of the index in the stream.

### parse.InputState
Default state object. Keeps track of the stream and position.


## Parser Creation

### parse.rec(def)
Creates a function using a factory function 'def' to allow self references.

'def' is a function that is passed a reference to the object to be created and
returns the object to be created.

For example, using a traditional definition the self reference to 'b'
evaluates to undefined:

    var b = parse.either(parse_text.character('b'), b)
    
    // Really this is equivalent to:
    var b = parse.either(parse_text.character('b'), undefined)

Using rec, we fix this.

    var b = rec(self ->
        parse.either(parse_text.character('b'), self));

and now 'b' correctly references itself.


### parse.Parser(name, impl)
Create a parser with display name 'name' and implementation 'impl'.

Display names help with debugging.

Also attaches a unique id for memoization. Any parser to be memoized must be
created using 'parse.Parser' or supply an unique id.


### parse.RecParser(name, def)
Create a recursivly defined named parser.

Just shorthand for:

    parse.Parser(name, ref(def));


## Errors

### ParserError(msg)
Error for an error with a parser.


### ParseError(pos, msg)
Base parse.js error for an error during parsing. An error for parse position 'pos' with message
'msg'.


### MultipleError(...errors)
Merges one or more 'ParserError' into a single error.

Position is the position of the first error. Message is combined messages from
'errors'.

### UnknownError(pos)
ParseError at position 'pos' when the cause is unknown.


### UnexpectError(pos, unexpected)
ParseError when an unexpected token 'unexpected' is encountered at position 'pos'.


### ExpectedError(pos, expected, [found])
ParseError when an unexpected token 'found' is encountered at position 'pos' when 
'expected was expected'.


## Running
Running parsers.

Default return continuation returns value. Default break continuation throws value.


### parse.run(p, input)
Run parser 'p' against array like object 'input'. Supplies default state and
default return and error continuations.


### parse.runStream(p, s)
Run parser 'p' against Nu style stream 's'. Supplies default state and default
return and error continuations.


### parse.runState(p, state)
Run parser 'p' against state 'state'. Supplies default return and error continuations.


### parse.runMany(p, input)
Lazily run parser 'p' zero or more times against array like object 'input'.
Supplies default state and default return and error continuations.

Returns a lazy Nu stream of results.


### parse.runManyStream(p, s)
Lazily run parser 'p' zero or more times against Nu style stream 's'.
Supplies default state and default return and error continuations.

Returns a lazy Nu stream of results.


### parse.runState(p, state)
Lazily run parser 'p' zero or more times against state 'state'.
Supplies default return and error continuations.

Returns a lazy Nu stream of results.


### parse.test(p, input)
Run parser 'p' against array like object 'input'. Supplies default state and
default return and error continuations.

Return boolean indicating if the parser succeeded or failed.


### parse.testStream(p, s)
Run parser 'p' against Nu style stream 's'. Supplies default state and default
return and error continuations.

Return boolean indicating if the parser succeeded or failed.


### parse.testState(p, state)
Run parser 'p' against state 'state'. Supplies default return and error continuations.

Return boolean indicating if the parser succeeded or failed.


### parse.exec(p, state, m, cok, cerr, eok, eerr)
Run parser 'p' against state 'state' with memoization table 'm' and continuations
'cok', 'cerr', 'eok', 'eerr'.

Returns extracted result.

## Parsers

### parse.always(x)
Parser that always succeeds with 'x'.

    var p = parse.always('3');
    parse.run(p, ''); // 3
    parse.run(p, 'abc'); // 3

### parse.never(x)
Parser that always fails with x.

    parse.run(parse.never(5), 'abc'); // throws 5
    parse.run(parse.never('Error'), 'abc'); // throws 'Error'

### parse.bind(p, f)
Parser that parses 'p', passing the result to function 'f' which returns a parser to continue the computation.

'f' is passed three arguments: the value from 'p', the state from 'p' and the memotable from 'p'

    var p = parse.bind(parse.always(1), \x -> parse.always(x + 1));
    parse.run(p, ''); // 2
    
    var err = parse.bind(parse.never(), \x -> parse.always(x + 1));
    parse.run(p, ''); // throws UnknownError, 'f' never called.


### parse.binds(p, f)
Same operation as bind, but 'p' succeeds with a Nu stream and 'f' is called with stream values as arguments.

    var seq = parse.enumeration(parse.always(1), parse.always(2));
    var p = parse.binds(seq, \(x, y) -> parse.always(x + y));
    parse.run(p, ''); // 3
    
    var err = parse.binds(parse.never(), \(x, y) -> parse.always(x + y));
    parse.run(p, ''); // throws UnknownError, 'f' never called.

### parse.fail([msg])
Parser that always fails with an error.

If 'msg' is not specified, fails with 'UnknownError'. Otherwise, fails with 'ParseError' with message 'msg'

    parse.run(parse.never(), 'abc'); // throws UnknownError
    parse.run(parse.never('Error'), 'abc'); // throws ParserError with error message "Error"

### parse.eof
Parser that matches the end of input. Fails if end of input is not found.

    parse.run(parse.eof, ''); // succeeds
    parse.run(parse.eof, 'abc'); // fails, throwing 'ExpectError'

### parse.getParserState
Succeeds with parse state 

### parse.setParserState(s)
Sets the parser state to s. Succeeds with s.

### parse.modifyParserState(f)
Modify the state using function f, succeeding the result and setting the state to be the result.

### parse.extract(f)
Parser that extracts a value from the parser state by calling function 'f' called with state.

### parse.getState
Succeeds with user state 

### parse.setState(s)
Sets the user state to s. Succeeds with s.

### parse.modifyState(f)
Modify the users state using function f, succeeding the result and setting the state to be the result.

### parse.getPosition
Get the current position.

### parse.setPosition(pos)
Set the current position.

### parse.getInput
Get the current input.

### parse.setInput(input)
Set the current input.

### parse.next(p, q)
Parser that consumes 'p' then 'q'. Returns result from 'q'

    var p = parse.next(parse_text.character('a'), parse_text.character('b'));
    parse.run(p, 'ab'); // b 
    parse.run(p, 'abc'); // b
    parse.run(p, 'a'); // Error!
    parse.run(p, 'aab'); // Error!
    parse.run(p, 'ba'); // Error!

### parse.sequencea(parsers)
Parser that consumes each element of `parsers` in order, returning the last result. 

    var p = parse.sequence(
        parse_text.character('a'),
        parse_text.character('b'),
        parse_text.character('c'));
    parse.run(p, 'a'); // Error, expected b
    parse.run(p, 'ab'); // Error expected c
    parse.run(p, 'c'); // c

### parse.sequencea(...parsers)
Same as `parse.sequencea` but gets parsers from arguments array.


### parse.either(p, q)
Parser that succeeds with either 'p' or 'q'. Attempts 'p' first and if 'p' fails attempts 'q'

If both fail, fails with a MultipleError with errors from 'p' and 'q'. 

    var p = parse.either(
        parse_text.character('a'),
        parse_text.character('b'));
    parse.run(p, 'a'); // a 
    parse.run(p, 'b'); // b
    parse.run(p, 'c'); // Error! MultipleError
    
    // Either does not automatically backtrack, use 'parse.attempt'
    var p = parse.either(
        parse.next(
            parse_text.character('a'),
            parse_text.character('b')),
        parse.next(
            parse_text.character('a'),
            parse_text.character('c')));
    parse.run(p, 'ab'); // b
    parse.run(p, 'ac'); // Error! First parser succeeded on 'a' then failed on 'c'.
    // Returned error is the error from the first parser


### parse.attempt(p)
Parser that attempts to parse 'p' and can backtrack if needed. 

Useful with either parsers

    // Modified example from 'parse.either'
    var p = parse.either(
        parse.attempt(parse.next(
            parse_text.character('a'),
            parse_text.character('b'))),
        parse.next(
            parse_text.character('a'),
            parse_text.character('c')));
    parse.run(p, 'ab'); // b
    parse.run(p, 'ac'); // c
    parse.run(p, 'z'); // Error! MultipleError 

### parse.choicea(choices)
Parser that attempts a variable number of parser in order until one succeeds or all fail.

When all fails, returns a MultipleError with all errors from 'choices'.

    var p = parse.choice(
        parse_text.character('a'),
        parse_text.character('b'),
        parse_text.character('c')); 
    parse.run(p, 'a'); // a
    parse.run(p, 'b'); // b
    parse.run(p, 'c'); // c
    parse.run(p, 'z'); // Error! MultipleError

### parse.choice(...choices)
Same as `parse.choicea` but gets parsers from arguments.

### parse.optional(default, p)
Parser consumes 'p' zero or one time. Succeeds with 'default' if 'p' fails. 

    var p = parse.next(
        parse_text.character('a'),
        parse.optional('def', parse_text.character('b')));
    parse.run(p, 'ab'); // b
    parse.run(p, 'a'); // 'def'
    parse.run(p, 'az'); // 'def'
    parse.run(p, 'b'); // Error!


### parse.many(p)
Parser that consumes 'p' zero or more times and succeeds with a Nu stream of results.

    var p = parse.many(parse_text.character('a'));
    parse.run(p, ''); // empty stream 
    parse.run(p, 'z'); // empty stream
    parse.run(p, 'a'); // stream of ['a'] 
    parse.run(p, 'aaa'); // stream of ['a', 'a', 'a'] 
    parse.run(p, 'aabaa); // stream of ['a', 'a'] 

### parse.many1(p)
Parser that consumes 'p' one or more times and succeeds with a Nu stream of results.

    var p = parse.many1(parse_text.character('a'));
    parse.run(p, ''); // Error!
    parse.run(p, 'z'); // Error!
    parse.run(p, 'a'); // stream of ['a'] 
    parse.run(p, 'aaa'); // stream of ['a', 'a', 'a'] 
    parse.run(p, 'aabaa); // stream of ['a', 'a'] 

### parse.sequence(...parsers)
Parser that parses parsers in order and succeeds with Nu stream of results.

    var p = parse.sequence(
        parse_text.character('a'),
        parse_text.character('b'),
        parse_text.character('c'));
    parse.run(p, ''); // Error!
    parse.run(p, 'z'); // Error!
    parse.run(p, 'ab'); // Error!
    parse.run(p, 'abc'); // stream of ['a', 'b', 'c'] 
    parse.run(p, 'abcxyz'); // stream of ['a', 'b', 'c'] 

### parse.cons(p, q)
Parser that cons the result of 'p' onto result of 'q'. 'q' must return a Nu stream.

    var p = parse.cons(
       parse_text.character('a'),
       parse.sequence(
          parse_text.character('b'),
          parse_text.character('c'));
    parse.run(p, ''); // Error!
    parse.run(p, 'z'); // Error!
    parse.run(p, 'ab'); // Error!
    parse.run(p, 'abc'); // stream of ['a', 'b', 'c'] 
    parse.run(p, 'abcxyz'); // stream of ['a', 'b', 'c'] 

### parse.append(p, q)
Parser that joins the result of 'p' onto result of 'q'. Both 'p' and 'q' must return a Nu stream.

   var p = parse.append(
       parse.sequence(
          parse_text.character('a'),
          parse_text.character('b'),
       parse.sequence(
          parse_text.character('c'),
          parse_text.character('d'));
    parse.run(p, ''); // Error!
    parse.run(p, 'z'); // Error!
    parse.run(p, 'ab'); // Error!
    parse.run(p, 'abc'); // Error!
    parse.run(p, 'abcd'); // stream of ['a', 'b', 'c', 'd'] 
    parse.run(p, 'abcdefg'); // stream of ['a', 'b', 'c', 'd'] 

### parse.enumerationa(parsers)
Consume array `parsers` in order, building a stream of results.

    var p = parse.enumeration(parse_text.character('a'), parse_text.character('b'))
    parse.run(p, 'ab'); // stream of ['a', 'b'] 
    parse.run(p, 'ax'); // Error, expected b found x. No backtracking

### parse.eager(p)
Parser that flattens results of 'p' to array

    var p = parse.eager(parse.many(parse_text.character('a')));
    parse.run(p, ''); // []
    parse.run(p, 'z'); // []
    parse.run(p, 'a'); //  ['a'] 
    parse.run(p, 'aaa'); //  ['a', 'a', 'a'] 
    parse.run(p, 'aabaa); //  ['a', 'a'] 


### parse.token(consume, [err])
Parser that consumes a single item from the head of input if 'consume' returns true for that item.
Fails to consume input if consume is false or input is empty. 

When consume succeeds, advanced the input

'err' is called to get the error object when 'consume' fails. Defaults to returning an UnexpectError

    var p = parse.token(\x -> x === 'a');
    parse.run(p, ''); // Error!
    parse.run(p, 'b'); // Error!
    parse.run(p, 'a'); // 'a'
    parse.run(p, 'abc'); // 'a'

    var p = parse.next(
        parse.token(\x -> x === 'a'),
        parse.token(\x -> x === 'b'));
    parse.run(p, ''); // Error!
    parse.run(p, 'b'); // Error!
    parse.run(p, 'a'); // Error!
    parse.run(p, 'ab'); // 'b'
    parse.run(p, 'abc'); // 'b'

    var p = parse.token(x -> x === 'a', (pos, found) -> new parse.ExpectError(pos, 'a', found));
    parse.run(p, ''); // Error! ExpectError for expected 'a'
    parse.run(p, 'b'); // Error!  ExpectError for expected 'a'


### parse.anyToken
Parser that consumes any token.

    var p = parse.anyToken;
    parse.run(p, ''); // Error! Unexpected eof
    parse.run(p, 'b'); // 'b'
    parse.run(p, 'a'); // 'a'

# parse/parse_text
Parsers for working specifically with string data. Assume stream input. Provide better error messages and more flexibility vs regular parsers.

## Parsers

### parse_text.character(c)
Parser that consumes character 'c'. Does a string equality compare, converting both 'c' and found value to
strings before comparing them.

    var p = parse_text.character('a');
    parse.run(p, ''); // Error! UnexpectError eof
    parse.run(p, 'b'); // Error! ExpectError expected 'a' found 'b'
    parse.run(p, 'a'); // 'a'
    parse.run(p, 'abc'); // 'a'

    var p = parse_text.character('1');
    parse.run(p, stream.from[1, 2, 3]); // 1


### parse_text.string(str)
Parser that consumes string 'str'. Does a string equality compare, converting characters of 'str' and found value to strings before comparing them.

    var p = parse_text.string('abc');
    parse.run(p, ''); // Error! UnexpectError eof
    parse.run(p, 'ab'); // Error! UnexpectError eof
    parse.run(p, 'azbc'); // Error! ExpectError expected 'b' found 'z'
    parse.run(p, 'abc'); // 'abc'
    parse.run(p, 'abcdef'); // 'abc'

### parse_text.trie(strs)
Parser that constructs a trie parser for an array of strings 'strs'. This has the same behavior as a choice parser of 'strs', but for large arrays with overlaps, will be more efficient.

    var p = parse_text.trie(['ab', 'abc', 'abd']);
    parse.run(p, ''); // Error! UnexpectError eof
    parse.run(p, 'a'); // Error! UnexpectError eof
    parse.run(p, 'ab'); // 'ab'
    parse.run(p, 'abc'); // 'abc'
    parse.run(p, 'abd'); // 'abd'


### parse_text.anyChar
Parser that consumes any character. 

    var p = parse_text.anyChar;
    parse.run(p, ''); // Error! UnexpectError eof
    parse.run(p, 'a'); // 'a'
    parse.run(p, 'z'); // 'z'
    parse.run(p, '!'); // '!'
    parse.run(p, 'abc'); // 'a'
    parse.run(p, ' '); // Error!


### parse_text.anyChar
Parser that consumes any letter. 

    var p = parse_text.anyLetter;
    parse.run(p, ''); // Error! UnexpectError eof
    parse.run(p, 'a'); // 'a'
    parse.run(p, 'z'); // 'z'
    parse.run(p, '!'); // Error!
    parse.run(p, '2'); // Error!
    parse.run(p, ' '); // Error!

### parse_text.space
Parser that consumes any space character. 

    var p = parse_text.space;
    parse.run(p, ''); // Error! UnexpectError eof
    parse.run(p, 'a'); // Error!
    parse.run(p, ' '); // ' '


### parse_text.digit
Parser that consumes any digit character. 

    var p = parse_text.digit;
    parse.run(p, ''); // Error! UnexpectError eof
    parse.run(p, 'a'); // Error!
    parse.run(p, ' '); // Error!
    parse.run(p, '2'); // '2'
    parse.run(p, '7'); // '7'


#parse/parse_lang
Parsers for language elements

## Parsers

### parse_lang.times(n, p)
Parser that consumes 'p' exactly n times and succeeds with a Nu stream of results.

    var p = parse_lang.times(2, parse_text.character('a'));
    parse.run(p, ''); // Error!
    parse.run(p, 'z'); // Error!
    parse.run(p, 'a'); // Error!
    parse.run(p, 'aa'); // stream of ['a', 'a'] 
    parse.run(p, 'aaaa); // stream of ['a', 'a'] 


### parse_lang.betweenTimes(min, max, p)
Parser that consumes 'p' between 'min' and 'max' times and succeeds with a Nu stream of results.

    var p = parse_lang.betweenTimes(2, 4, parse_text.character('a'));
    parse.run(p, ''); // Error!
    parse.run(p, 'z'); // Error!
    parse.run(p, 'a'); // Error!
    parse.run(p, 'aa'); // stream of ['a', 'a'] 
    parse.run(p, 'aaaa); // stream of ['a', 'a', 'a', 'a'] 
    parse.run(p, 'aaaba); // stream of ['a', 'a', 'a'] 
    parse.run(p, 'aaaaaa); // stream of ['a', 'a', 'a', 'a'] 

### parse_lang.then(p, q)
Parser that consumes 'p' then 'q', returning result from 'p'.

    var p = parse_lang.then(parse_text.character('a'), parse_text.character('b'));
    parse.run(p, 'ab'); // 'a'
    parse.run(p, 'abc'); // 'a'
    parse.run(p, 'a'); // Error!
    parse.run(p, 'aab'); // Error!
    parse.run(p, 'ba'); // Error!

### parse_lang.between(open, close, p)
Parser that parses 'open' then 'p' then 'close' and returns result from 'p'.

    var p = parse_lang.between(parse_text.character('['), parse_text.character(']'),
       parse.many(parse_text.character('a')));
    parse.run(p, ''); // Error!
    parse.run(p, '['); // Error!
    parse.run(p, ']'); // Error!
    parse.run(p, '[]'); // stream of []
    parse.run(p, '[a]'); // stream of ['a'] 
    parse.run(p, '[aa'); // Error!
    parse.run(p, '[aaa]'); // stream of ['a', 'a', 'a'] 


### parse_lang.sepBy(sep, p)
Parser that consumes 'p' separated by 'sep' zero or more times. Returns Nu stream of results.

    var p = parse_lang.sepBy(parse_text.character(','),
        parse_text.character('a'));
    parse.run(p, ''); // stream of []
    parse.run(p, 'x'); // stream of []
    parse.run(p, ','); // stream of []
    parse.run(p, 'a'); // stream of ['a']
    parse.run(p, 'abc'); // stream of ['a'] 
    parse.run(p, 'a,a'); // stream of ['a', 'a']
    parse.run(p, 'a,xyz'); // stream of ['a']

### parse_lang.sepBy1(sep, p)
Parser that consumes 'p' separated by 'sep' one or more times. Returns Nu stream of results.

    var p = parse_lang.sepBy1(parse_text.character(','),
        parse_text.character('a'));
    parse.run(p, ''); // Error!
    parse.run(p, 'x'); // Error!
    parse.run(p, ','); // Error!
    parse.run(p, 'a'); // stream of ['a']
    parse.run(p, 'abc'); // stream of ['a'] 
    parse.run(p, 'a,a'); // stream of ['a', 'a']
    parse.run(p, 'a,xyz'); // stream of ['a']

### parse_lang.sepEndBy(sep, p)
Parser that consumes 'p' separated by 'sep' zero or more times and optional ended by end. Returns Nu stream of results from 'p'.

    var p = parse.then(
        parse_lang.sepEndBy(parse_text.character(','),
            parse_text.character('a')),
        parse.eof());
    parse.run(p, ''); // stream of []
    parse.run(p, 'x'); // Error, expected elf
    parse.run(p, ','); // stream of []
    parse.run(p, 'a'); // stream of ['a']
    parse.run(p, 'a,'); // stream of ['a']
    parse.run(p, 'abc'); // Error, expected eof after consuming 'a'
    parse.run(p, 'a,a'); // stream of ['a', 'a']
    parse.run(p, 'a,a,'); // stream of ['a', 'a']
    parse.run(p, 'a,xyz'); // Error, expected eof after consuming 'a,'

### parse.sepBy1(sep, p)
Parser that consumes 'p' separated by 'sep' one or more times. Returns Nu stream of results.

    var p = parse.then(
        parse_lang.sepEndBy1(parse_text.character(','),
            parse_text.character('a')),
        parse.eof());
    parse.run(p, ''); //Error
    parse.run(p, 'x'); // Error
    parse.run(p, ','); // Error
    parse.run(p, 'a'); // stream of ['a']
    parse.run(p, 'a,'); // stream of ['a']
    parse.run(p, 'abc'); // Error, expected eof after consuming 'a'
    parse.run(p, 'a,a'); // stream of ['a', 'a']
    parse.run(p, 'a,a,'); // stream of ['a', 'a']
    parse.run(p, 'a,xyz'); // Error, expected eof after consuming 'a,'


### parse_lang.endBy(sep, p)
Parser that consumes 'p' separated by 'sep' zero or more times and ended by 'sep'. Returns Nu stream of results from 'p'.

    var p = parse.then(
        parse_lang.endBy(parse_text.character(','),
            parse_text.character('a')),
        parse.eof());
    parse.run(p, ''); // Error
    parse.run(p, 'x'); // Error
    parse.run(p, ','); // Stream of []
    parse.run(p, 'a'); // Error, expected ending ',' after consuming 'a'
    parse.run(p, 'a,'); // stream of ['a']
    parse.run(p, 'abc'); // Error, expected ',' after consuming 'a'
    parse.run(p, 'a,a'); //  Error, expected ending ',' after consuming 'a'
    parse.run(p, 'a,a,'); // stream of ['a', 'a']
    parse.run(p, 'a,xyz'); // Error, expected eof after consuming 'a,'


### parse_lang.endBy1(sep, p)
Parser that consumes 'p' separated by 'sep' one or more times and ended by 'sep'. Returns Nu stream of results from 'p'.

    var p = parse.then(
        parse_lang.endBy1(parse_text.character(','),
            parse_text.character('a')),
        parse.eof());
    parse.run(p, ''); //Error
    parse.run(p, 'x'); // Error
    parse.run(p, ','); // Error
    parse.run(p, 'a'); // Error, expected ending ',' after consuming 'a'
    parse.run(p, 'a,'); // stream of ['a']
    parse.run(p, 'abc'); // Error, expected ',' after consuming 'a'
    parse.run(p, 'a,a'); //  Error, expected ending ',' after consuming 'a'
    parse.run(p, 'a,a,'); // stream of ['a', 'a']
    parse.run(p, 'a,xyz'); // Error, expected eof after consuming 'a,'


### parse_lang.chainl(op, def, p)
Parser that consumes 'p' zero or more times separated by 'op' and returns result of left associative application of resulting function from 'op' to 'p' values. Return 'def' if 'p' consumed zero times.

    var p = parse_lang.chainl(
            parse.next(parse_text.character('.'), parse.always((x, y) -> [x, y])),
            [],
            parse_text.digit));
    parse.run(p, ''); // []
    parse.run(p, '4'); // 4
    parse.run(p, 'a'); // []
    parse.run(p, '4.a'); // Error, expected digit found 'a'
    parse.run(p, '4.5.1'); // [[4, 5], ,1]


### parse_lang.chainl1(op, p)
Parser that consumes 'p' one or more times separated by 'op' and returns result of left associative application of resulting function from 'op' to 'p' values.

    var p = parse_lang.chainl1(parse.next(parse_text.character('.'), parse.always((x, y) -> [x, y])),
            parse_text.digit));
    parse.run(p, ''); // Error
    parse.run(p, '4'); // 4
    parse.run(p, 'a'); // Error
    parse.run(p, '4.a'); // Error, expected digit found 'a'
    parse.run(p, '4.5'); // [4, 5]
    parse.run(p, '4.5.1'); // [[4, 5], 1]


### parse_lang.chainr(op, def, p)
Parser that consumes 'p' zero or more times separated by 'op' and returns result of left associative application of resulting function from 'op' to 'p' values. Return 'def' if 'p' consumed zero times.

    var p = parse_lang.chainl(
            parse.next(parse_text.character('.'), parse.always((x, y) -> [x, y])),
            [],
            parse_text.digit));
    parse.run(p, ''); // []
    parse.run(p, '4'); // 4
    parse.run(p, 'a'); // []
    parse.run(p, '4.a'); // Error, expected digit found 'a'
    parse.run(p, '4.5.1'); // [4, [5, ,1]]

### parse_lang.chainr1(op, p)
Parser that consumes 'p' one or more times separated by 'op' and returns result of right associative application of resulting function from 'op' to 'p' values.

    var p = parse_lang.chainr1(parse.next(parse_text.character('.'), parse.always((x, y) -> [x, y])),
            parse_text.digit));
    parse.run(p, ''); // Error
    parse.run(p, '4'); // 4
    parse.run(p, 'a'); // Error
    parse.run(p, '4.a'); // Error, expected digit found 'a'
    parse.run(p, '4.5'); // [4, 5]
    parse.run(p, '4.5.1'); // [4, [5, 1]]