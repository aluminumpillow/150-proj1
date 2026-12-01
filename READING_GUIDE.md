# How to read this code

Follow one small MiniTS program through parsing, type checking, and execution.
Keep this guide beside the source and search for the function names mentioned
below; the guide uses names instead of line numbers.

Our program is:

```ts
let x = 1 + 2;
```

Start with `run` in [minits.kl](minits.kl). It connects three stages:

| Stage | File | Input | Result for this program |
| --- | --- | --- | --- |
| Parse | [parser.kl](parser.kl) | Source text | A list containing a `LetStmt` with a `BinOpExpr` initializer |
| Check | [checker.kl](checker.kl) | The AST | `Ok unit`; the declaration and initializer have compatible types |
| Execute | [eval.kl](eval.kl) | The AST | An execution where `x` maps to location 0 and location 0 holds `NumberVal 3.0` |

`getGlobal execution "x"` reads that location and returns
`Some (NumberVal 3.0)`. `showGlobals execution` produces `x = 3`.

---

## 0. KLang notation used throughout

MiniTS is the language being interpreted. KLang is the language implementing it.
For example, MiniTS calls a function with `f(1)`, while KLang writes `f 1`.

| Notation | Meaning in the implementation |
| --- | --- |
| `let f x y = body;` | Define a function with parameters `x` and `y` |
| `letrec f x = body;` | Define a function that may call itself |
| `fn x => body` | Create an anonymous function |
| `f (g x)` | Evaluate `g x`, then pass its result to `f` |
| `match value { ... }` | Select a branch by the value's constructor or shape |
| `Ok value` / `Err error` | Success or failure, using `Result` from `syntax.kl` |
| `Some value` / `None` | A present or absent value, using KLang's built-in `Option` |
| `{name = "x", typ = NumberType}` | A record value; its fields are read with `.name` and `.typ` |
| `first :: rest` / `[]` | A list's first element and remaining elements, or an empty list |
| `let value = expression in body` | Give an intermediate result a name within `body` |

Most checking and evaluation functions pass errors upward with the same pattern:

```kl
match checkExpr expr typeEnv {
  Err err => Err err;
  Ok actual =>
    # Continue using the initializer's type.
    Ok actual;
};
```

The `Err` branch stops that computation. The `Ok` branch names a result and
continues. In the evaluator, successful results usually also contain a store
that the next step must use.

## 1. Parsing: turn text into an AST

### The parser's input and output

Read `initialState`, `runParser`, `pureP`, and `errorAt` in `parser.kl`.
The parser state is an ordinary record:

```text
{src: String, index: Int, line: Int, column: Int}
```

There is no declared `Parser` wrapper type. Each parser is a function with the
following conceptual shape:

```text
State -> Result {value: a, state: State} ParseError
```

The source text stays intact. Consuming input moves `index`; `advance` also
updates `line` and `column`. A success returns the recognized value and the next
state. A failure returns an error record containing `index`, `line`, `column`,
and `message`.

For example, `runParser (charP "a") "abc"` returns:

```text
Ok {
  value = "a",
  state = {src = "abc", index = 1, line = 1, column = 2}
}
```

### How the combinators express the grammar

Read the small parsers first: `peekChar`, `advance`, `satisfy`, `charP`, and
`text`. Then follow how the combinators connect them:

| Grammar operation | Function | What it does |
| --- | --- | --- |
| Return a result without reading | `pureP value` | Succeed with `value` and keep the state |
| Read one thing, then use it | `andThen p next` | Run `p`, then choose the following parser using its result |
| Transform a result | `mapP f p` | Run `p` and apply `f` to its value |
| Read `p`, then `q` | `keepRight p q` / `keepLeft p q` | Keep the second or first result |
| Try alternatives | `orElse p q` | Retry `q` from the original state if `p` fails |
| Zero or more / one or more | `many p` / `many1 p` | Collect repeated results |
| Optional syntax | `optional p` | Return `Some value` when it matches, otherwise `None` |
| Separated items | `sepBy p separator` / `sepBy1 p separator` | Collect a possibly empty or nonempty list |
| Read until a terminator | `manyTill p terminator` | Collect items and consume the terminator |
| Left-associative operators | `chainLeft1 operand op` | Fold successive operations from the left |
| Require all input to be used | `endOfInput` | Succeed only at the end of the source |

The helpers return parsers. A parser runs when it receives a state, usually
through `runParser` or another combinator.

### Tokens and whitespace

`lexeme p` runs `p` and then `skipSpace`, keeping the value from `p`.
`skipSpace` handles spaces, tabs, line breaks, and `//` comments. The grammar
therefore does not need to mention the whitespace after every token.

| Token parser | Role |
| --- | --- |
| `keyword "let"` | Read a whole keyword; reject the `let` prefix of `letter` |
| `identifier` | Read a valid name and reject entries in `reservedWords` |
| `symbol ";"` | Read punctuation or operator text, then skip whitespace |
| `symbolExcept "=" ["=", ">"]` | Read assignment without consuming the start of `===` or `=>` |
| `numberLiteral` | Normalize and convert a finite numeric literal to `Float` |
| `stringLiteral` | Decode the supported escapes and reject malformed strings |

`programParser` handles whitespace before the first token. It uses `manyTill`
with `endOfInput`, so a valid prefix followed by malformed text still fails.

### Trace the declaration

Read `letStatement`. Its `parseExpr` argument is the parser used for the
initializer:

```kl
let letStatement parseExpr =
  keepRight (keyword "let")
    (andThen identifier (fn name =>
      andThen (optional (keepRight (symbol ":") typeParser))
        (fn ann =>
          keepRight (symbolExcept "=" ["=", ">"])
            (andThen parseExpr (fn expr =>
              keepRight (symbol ";")
                (pureP (LetStmt name ann expr)))))));
```

For `let x = 1 + 2;`, the steps are:

| Step | Value kept | Text left to read |
| --- | --- | --- |
| `keyword "let"` | Ignored | `x = 1 + 2;` |
| `identifier` | `name = "x"` | `= 1 + 2;` |
| Optional annotation | `ann = None` | `= 1 + 2;` |
| Assignment symbol | Ignored | `1 + 2;` |
| `parseExpr` | `BinOpExpr AddOp (NumberExpr 1.0) (NumberExpr 2.0)` | `;` |
| `symbol ";"` | Ignored | Empty |
| `pureP` | The completed `LetStmt` | Empty |

Nested `andThen` calls keep `name`, `ann`, and `expr` available to the final
constructor. They also pass each new state to the next parser automatically.
`statementParser` selects the statement form, and `parse` removes the final
cursor information. Its public result is:

```kl
Ok [
  LetStmt "x" None
    (BinOpExpr AddOp (NumberExpr 1.0) (NumberExpr 2.0))
]
```

`Program` is a list of statements. This implementation does not wrap that list
in a separate `Program` constructor.

### Read the expression levels from loose to tight

`expressionParser` tries assignment first and otherwise uses the logical-or
level. The levels beneath it are:

```text
assignmentExpression       x = e                  loosest; right-associative
logicalOrExpression        ||
logicalAndExpression       &&
equalityExpression         === !==
comparisonExpression       < <= > >=
additionExpression         + -
multiplicationExpression   * /
unaryExpression            - !
postfixExpression          f(args)  expr.field
primaryExpression          literals, names, groups, arrows, records
```

Each binary level delegates its operands to a tighter level. Thus `1 + 2 * 3`
becomes an addition whose right operand is a multiplication. `chainLeft1` makes
`10 - 3 - 2` group as `(10 - 3) - 2`. Assignment gets a full expression on the
right, so `a = b = 5` groups as `a = (b = 5)`.

`callSuffix` and `fieldSuffix` produce functions that wrap an expression.
`postfixExpression` applies those functions in source order:

```text
f       -> VarExpr "f"
f(1)    -> AppExpr (VarExpr "f") [NumberExpr 1.0]
f(1).x  -> FieldExpr (AppExpr (VarExpr "f") [NumberExpr 1.0]) "x"
```

### Backtracking and errors

An arrow function and a parenthesized expression can both begin with `(`.
`primaryExpression` tries `arrowFunction` first. If that attempt fails on `(x)`,
`orElse` retries the alternatives from the original state, allowing the grouped
variable expression to succeed. `expressionParser` handles the shared prefix
between assignment and other expressions in the same way.

When both alternatives fail, `fartherError` compares their indices. The later
position wins; ties choose the second error. Successful parser replies do not
retain earlier failed alternatives. `manyTill` also compares a terminator's
failure with an item's failure when neither can be read.

Read `showParseError` for the final `line:column: message` formatting. Positions
start at line 1, column 1, and CRLF counts as a single line break. For example,
`let a = 1;\nlet b = 2` fails at `2:10` because the final semicolon is missing.

## 2. Checking: determine whether the AST is well-typed

Read `Type` in `syntax.kl`, then `emptyScope`, `extendScope`, `lookup`, and
`initialTypeEnv` in `checker.kl`.

A checker scope is a function from a name to `Option Type`. The checker passes
a list of these functions, innermost first. Initially it uses `[emptyScope]`.
These are ordinary scope functions; there is no list of runtime locations yet.

For our declaration, `checkStmt` proceeds as follows:

1. Check the initializer with `checkExpr`.
2. Each `NumberExpr` has `NumberType`. The `BinOpExpr AddOp` case accepts two
   number operands and returns `Ok NumberType`.
3. Ask the current scope whether `x` is already declared. It returns `None`.
4. There is no annotation, so `extendScope` builds a scope that maps `"x"` to
   `Some NumberType` and delegates other queries to the old scope.
5. Return `Ok` with that extended scope at the front of the environment.

The individual statement returns an environment. `checkProgram` threads that
environment through the remaining statements and returns only `Ok unit` when
all of them pass.

| Requirement | Where to follow it |
| --- | --- |
| Initializer has a type | `checkExpr expr typeEnv` inside the `LetStmt` case |
| Name is absent from the current scope | `innerScope name` must return `None` |
| Annotation is valid and matches | `validateType expected`, then `typeEquals actual expected` |
| Declaration is available afterward | `extendScope innerScope name actual` |
| Block-local names stay local | `pushScope` for the block; return the incoming environment afterward |

### Function and record types

The parser builds `Type` values directly. Function parameters are records such
as `{name = "x", typ = NumberType}`. Their names remain in the type and appear
in `showType`, but `typeEquals` ignores names when comparing function types.
Parameter order and return types still matter.

`validateType` recursively rejects duplicate parameter names and record field
names, including inside nested annotations. Record equality requires the same
field names and types while allowing a different field order.

`checkExpr` also checks function bodies against their declared return types,
call arity, and argument types. `checkStmt` checks both branches of an `if` and
the body of a `while`, even when execution would skip them.

### Follow a type error upward

For `let x: boolean = 1;`, the initializer checks as `NumberType`, but the
annotation is `BoolType`. The statement returns:

```kl
Err (AnnotationMismatch "x" BoolType NumberType)
```

`checkProgram` passes that error upward. `run` wraps it in `TypeFailure` and
does not call `execProgram`. `showTypeError` formats the details, and `showError`
adds the stage:

```text
Type error: 'x' is annotated boolean but its initializer has type number
```

## 3. Evaluation: names, locations, and current values

Read `Value`, `EnvScope`, `Env`, `Store`, and `Execution` in `eval.kl`.
The evaluator keeps two separate mappings:

| Structure | Mapping | Question it answers |
| --- | --- | --- |
| Environment | Name to location | Which storage location does this name refer to here? |
| Store | Location to value | What value does that location hold now? |

An `EnvScope` is a function of type `String -> Option Location`. `Env` is a list
of those functions, innermost first. `emptyEnvScope` returns `None` for every
query; `extendEnvScope scope name loc` returns a new function that recognizes
`name` and otherwise calls `scope`. The original scope stays available.
`Store` is a record with `nextLoc` and the lookup function `mem`.

Initially, `initialEnv` is `[emptyEnvScope]` and `emptyStore` has `nextLoc = 0`
and a lookup function that returns `None` for every location.

### Execute our declaration

Follow the `LetStmt` branch of `execStmt`:

1. Calling the current scope with `"x"` returns `None`, so the declaration is allowed.
2. `evalExpr` evaluates the initializer. The two number expressions yield
   `NumberVal 1.0` and `NumberVal 2.0`; `applyBinOp AddOp` produces `NumberVal 3.0`.
3. `alloc` assigns location 0 to that value and returns a store with `nextLoc = 1`.
4. `bindEnvLocal` uses `extendEnvScope` to make the current scope return `Some 0`
   when queried with `"x"`.

The final environment is:

```kl
[extendEnvScope emptyEnvScope "x" 0]
```

The final store has `mem 0 == Some (NumberVal 3.0)`. The result of `execProgram`
is `Ok {env = ..., store = ..., globalNames = ["x"]}`, using the `Execution`
record shape. The local `topLevelNames` helper collects only direct `LetStmt`
names from the program list, preserving declaration order for `showGlobals`.
`execStmt` continues to return just `{env, store}`.

### Threading the store

`evalExpr` returns `Ok {val = value, store = nextStore}`. A later expression
must use `nextStore`, since an earlier expression might have assigned a variable.
For a strict binary operation, the order is:

```text
evaluate left using the incoming store
evaluate right using the left result's store
apply the operator; keep the right result's store
```

`updateStore` constructs a new lookup function that returns the replacement
value at one location and delegates other queries to the previous store. The
implementation stays pure while the MiniTS program observes mutable variables.

Arguments and record fields also evaluate from left to right. MiniTS's `&&`
and `||` use separate branches in `evalExpr` so the right operand is evaluated
only when needed.

### Blocks and closures

A block pushes `emptyEnvScope`, executes its statements, and returns the
incoming environment with the resulting store. Local names disappear from
lookup, while assignments to outer locations remain visible. Allocated
locations are not reused.

Consider:

```ts
let counter = 0;
let next = (): number => (counter = counter + 1);
let a = next();
let b = next();
```

`ClosureVal` stores parameter names, a body, and the environment at definition
time. Here that environment maps `counter` to location 0. Each call reads and
updates location 0 in the current store, so the final values are `counter = 2`,
`a = 1`, and `b = 2`.

To trace a call, follow the `AppExpr` case: evaluate the callee, check that it is
a closure with the right arity, evaluate arguments in the caller's environment,
and use `bindParams` to allocate fresh parameter locations in a new scope over
the captured environment. The body then uses that environment and the latest store.

### Defensive runtime errors

`run` normally prevents ill-typed ASTs from reaching the evaluator. Direct calls
to evaluation functions can still encounter invalid operations, so they return
`InvalidRuntimeOperation message`. Division by zero has its own `DivisionByZero`
constructor.

The order of the checks matters: an assignment resolves its target before
evaluating the right side; calls check shape and arity before evaluating
arguments; declarations reject duplicates before running the initializer.
The `defensiveTests` group exercises these paths directly.

## 4. The public result and the test runner

Return to `run`, `getGlobal`, and `showGlobals` in `minits.kl`.

- `run` wraps failures as `ParseFailure`, `TypeFailure`, or `RuntimeFailure`.
  Only a successful parse and check lead to execution.
- `globalScope` selects the outermost runtime scope. `getGlobal` finds a name
  by calling that scope function, then reads its current store value, returning
  `None` when it is absent.
- `execProgram` records top-level names in `execution.globalNames`. `showGlobals`
  traverses those names in declaration order and uses `getGlobal` and `showValue`
  to display the current values. Local names are excluded from the name list.
- `showError` selects the appropriate stage formatter and adds its prefix.

In `tests.kl`, `Test String (Unit -> Bool)` pairs a label with a delayed check.
`report` calls each check, prints PASS or FAIL, and finishes with totals and the
appropriate exit status. The lambdas keep checks from running while the test
lists are being constructed.

| What to study | Test group or helper |
| --- | --- |
| Grammar, cursor positions, and exact ASTs | `parserTests`, `reads`, `parsesAs`, `exprParsesAs`, `typeParsesAs` |
| Type rules and scope behavior | `checkerTests`, `typeChecks`, `globalTypeIs` |
| Final values, assignments, and closures | `evalTests`, `globalsAre`, `numIs`, `notGlobal` |
| Defensive execution without a checker | `defensiveTests`, `execInvalid`, `execErrorIs` |
| Complete error payloads and displayed messages | `diagnosticTests`, `formattingTests`, `errorIs`, `errorShows` |
| Nested function annotations and earlier fixes | `regressionTests` |

The command and expected suite summary are in [README.md](README.md#running-the-tests).

## 5. Where to look for a change

| Change | Files and functions to follow |
| --- | --- |
| Recognize a keyword | `reservedWords` and `keyword` in `parser.kl`, then the relevant grammar parser |
| Add a statement form | `Stmt` in `syntax.kl`; its parser and `statementParser`; cases in `checkStmt` and `execStmt`; tests |
| Add an expression form | `Expr` in `syntax.kl`; the relevant expression parser; cases in `checkExpr` and `evalExpr`; tests |
| Add a binary operator | `BinOp`; `showBinOp`; its precedence level in `parser.kl`; `checkExpr`; `applyBinOp` or the short-circuit cases in `evalExpr` |
| Change type comparison or annotation validation | `typeEquals`, `validateType`, and `firstDuplicate` in `checker.kl` |
| Add a type error | `TypeError` and `showTypeError` in `checker.kl`; `typeErrorKind` and diagnostic cases in `tests.kl` |
| Change allocation or assignment | `alloc`, `lookupStore`, `updateStore`, and the `AssignExpr` branch in `eval.kl` |
| Change displayed types or values | `showType` in `common.kl`; `showValue` in `eval.kl` |
| Change public error prefixes or global display | `showError`, `globalScope`, `getGlobal`, and `showGlobals` in `minits.kl` |

## 6. Suggested reading order

1. **`syntax.kl`**: learn the AST constructors and the shape of `Type`.
2. **`common.kl`**: read the list helpers and type/operator formatters.
3. **`minits.kl`**: see how `run` connects the stages and how results are exposed.
4. **`parser.kl`**: start with parser state and combinators, trace `letStatement`,
   then follow expression precedence and the type parsers.
5. **`checker.kl`**: read scopes and `typeEquals`, then `validateType`,
   `checkExpr`, `checkStmt`, and `checkProgram`.
6. **`eval.kl`**: read environment/store helpers, then `evalExpr`, `execStmt`,
   and `execProgram`. Trace a closure after the simple declaration makes sense.
7. **`tests.kl`**: use the groups above to check each behavior against an example.

On the first pass, keep the finite-number bound and parser error-selection
details for later. The central questions are what each stage receives, what it
returns, and which environment or store the next step uses.
