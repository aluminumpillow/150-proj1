# MiniTS interpreter in KLang (`pure-hm`)

CS 150 Project 1

- FILIO, Ethan C. | 2023-03295
- RODRIGO, Karl Dominic L.
- MATIAS, Gabriel Ian Carl A.
- PERALTA, Juan Marco A. | 2023-15337
- CENIDO, Dominic Miguel D. | 2023-06831

MiniTS is a small imperative language with static types, mutable variables,
functions, records, conditionals, and loops. This interpreter parses its source
text, checks the whole program, and executes it only when both stages succeed.

For a walkthrough of the implementation, start with [READING_GUIDE.md](READING_GUIDE.md).

## Running the tests

1. Use **Python 3.12 or newer** and the **`pure-hm`** dialect, also recorded in
   [dialect.txt](dialect.txt).
2. From the project root, run **`tests.kl`** with the bundled compiler:

   ```sh
   python3 -I tools/klang/klang-browser.py --run -d pure-hm tests.kl
   ```

The compiler needs no third-party packages. It runs locally and avoids the
browser bridge's 1 MiB message limit. `klangb` and the VS Code extension use that
bridge and can reject this project's generated Python before reporting results.
See [tools/klang/README.md](tools/klang/README.md) for the compiler's source,
version, and checksum.

KLang's `pure-hm` dialect executes `main :: IO Unit`. The test runner prints a
result for each case, followed by totals:

```text
PASS  1c factorial loop: n = 1, result = 120
PASS  1c counter closure: counter = 2, a = 1, b = 2
...
336 passed, 0 failed, 336 total
```

A failed check prints `FAIL  <label>`. The runner reports all results and exits
with status 1 if any check fails. All tests and their helpers live in `tests.kl`.

## Files

| File | Contents |
| --- | --- |
| [syntax.kl](syntax.kl) | `Result`, `Type`, `Scope`, operators, expression and statement ASTs, `Block`, and `Program` |
| [common.kl](common.kl) | List helpers and the `showType`, `showUnaryOp`, and `showBinOp` formatters |
| [parser.kl](parser.kl) | Parser state, `ParseError`, combinators, token parsers, grammar, and `parse` |
| [checker.kl](checker.kl) | Scope helpers, type equality and validation, `TypeError`, and the three checking functions |
| [eval.kl](eval.kl) | Values, runtime scopes, the store, closures, `RuntimeError`, evaluation, and value formatting |
| [minits.kl](minits.kl) | The public pipeline: `Error`, `run`, `getGlobal`, `globalScope`, `showError`, and `showGlobals` |
| [tests.kl](tests.kl) | Parser, checker, evaluator, diagnostic, and regression tests, plus `main` |
| [tools/klang](tools/klang/README.md) | The standalone KLang compiler and its provenance |

The includes form this tree; the checker and evaluator rely on declarations
already brought in by `parser.kl`:

```text
tests.kl
  minits.kl
    parser.kl
      common.kl
      syntax.kl
    checker.kl
    eval.kl
```

Include `minits.kl` once in a new entry file, then define that file's `main`.

## Public interface

The checker passes its type environment as `[Scope]`, a list of functions with
type `String -> Option Type`. Runtime environments also use scope functions,
with type `String -> Option Location`. The evaluator returns records containing
the updated store. `Execution` adds a `globalNames: [String]` field for display:

```text
parse            : String -> Result Program ParseError
checkExpr        : Expr -> [Scope] -> Result Type TypeError
checkStmt        : Stmt -> [Scope] -> Result [Scope] TypeError
checkProgram     : Program -> Result Unit TypeError
evalExpr         : Expr -> Env -> Store -> Result {val: Value, store: Store} RuntimeError
execStmt         : Stmt -> Env -> Store -> Result {env: Env, store: Store} RuntimeError
execProgram      : Program -> Result Execution RuntimeError
run              : String -> Result Execution Error
getGlobal        : Execution -> String -> Option Value
globalScope      : Env -> EnvScope
showParseError   : ParseError -> String
showTypeError    : TypeError -> String
showRuntimeError : RuntimeError -> String
showError        : Error -> String
showValue        : Value -> String
showGlobals      : Execution -> String
```

`Error` identifies which stage failed:

```kl
type Error
  = ParseFailure ParseError
  | TypeFailure TypeError
  | RuntimeFailure RuntimeError;
```

### Example

Save an entry file alongside `minits.kl`:

```kl
include "minits.kl";

let source = "let n = 5; let result = 1; while (n > 1) { result = result * n; n = n - 1; }";

let main: IO Unit =
  match run source {
    Err e => outputLnIO (showError e);
    Ok execution => outputLnIO (showGlobals execution);
  };
```

Output:

```text
n = 1, result = 120
```

For this execution, `getGlobal execution "result"` returns
`Some (NumberVal 120.0)`. An absent name or a block-local name gives `None`.

`showGlobals` lists globals in declaration order and reads their current values
from the store. `execProgram` collects top-level declaration names into
`execution.globalNames`, and `showGlobals` looks up each name with `getGlobal`.
`showValue` prints numbers without an unnecessary `.0`, quotes and escapes
strings, and displays closures as `<function>`.

## Design notes

### Parser (`parser.kl`)

- There is no separate tokenizer. A parser is a function over a state record
  containing `src`, `index`, `line`, and `column`.
- `orElse` retries the second parser from the original state. If both fail,
  `fartherError` selects the error with the greater index, choosing the second
  error on a tie. Successful replies contain a value and state only.
- `lexeme` consumes trailing whitespace and `//` comments. `programParser`
  skips them at the start and requires end of input after the last statement.
- `many` stops when a parser consumes nothing. `manyTill` rejects that case and
  preserves statement errors while looking for `}` or end of input.
- `chainLeft1` makes binary levels left-associative. Assignment uses the full
  expression parser on its right, and postfix operations fold in source order.
- Keywords require an identifier boundary. `symbolExcept` keeps short operators
  such as `=` and `<` from consuming the beginning of a longer operator.
- Parse errors retain a zero-based index and 1-based line and column. CRLF counts
  as one line break; LF and CR also work individually.

### Type checker (`checker.kl`)

- The environment is a persistent list of scope functions, innermost first.
  A block adds an empty scope and returns the original environment after checking
  its statements. Declarations are visible only after their initializers.
- The parser produces `Type` values directly. Function parameter names stay in
  those values. `validateType` checks nested annotations for duplicate parameter
  and field names.
- `typeEquals` ignores function parameter names, compares parameter types in
  order and return types exactly, and compares record fields without regard to
  order. Record types must have exactly the same fields and field types.
- `checkProgram` checks every statement, including unselected branches and loop
  bodies. It returns `Ok unit` on success rather than the final environment.
- Structured errors retain the failed requirement and its details, such as
  `AnnotationMismatch name expected actual` or `ArgumentMismatch position expected actual`.

### Evaluator (`eval.kl`)

- `Env` is a stack of scope functions mapping names to integer locations.
  `emptyEnvScope` returns `None`; `extendEnvScope` builds a function that handles
  the new name and delegates other queries to the previous scope. `Store` is a
  record with `nextLoc` and a `mem` lookup function. Allocation increments
  `nextLoc`; updates return a new store with the changed location.
- `Execution` contains `env`, `store`, and `globalNames`. The names are collected
  from the program's outermost statement list in source order, keeping global
  display separate from scope lookup. Block, branch, and loop locals are excluded.
- Closures capture parameter names, a body, and an environment. Calls use the
  current store and allocate fresh parameter locations. A captured variable's
  location therefore continues to reflect assignments.
- Blocks restore the incoming environment while keeping the resulting store.
  MiniTS's `&&` and `||` short-circuit; other binary operands, call arguments,
  and record fields evaluate from left to right.
- Defensive checks report `DivisionByZero` or `InvalidRuntimeOperation message`.
  The evaluator checks an assignment target before its right side, a callee's
  shape and arity before arguments, and a duplicate declaration before its initializer.

## Language conventions

- KLang supplies `Option`; this project defines `Result` in `syntax.kl`. Related
  results and named fields use records throughout the implementation.
- MiniTS numbers are KLang `Float` values. Evaluation uses `+.` / `-.` / `*.` /
  `/.` and Float comparisons. `numberLiteral` normalizes its text before calling
  `string_to_float` and rejects literals beyond its finite-number bound.
- Arrow parameters and return types are required; a `let` annotation is optional.
  Function bodies are expressions. A returned record literal needs parentheses:
  `(): { x: number; } => ({ x: 1 })`.
- Record literals separate fields with commas; record types use semicolons.
  A leading `{` in statement position starts a block, so a record expression
  statement needs parentheses: `({ x: 1 });`.
- Type and runtime errors have dedicated formatters. `showError` adds the stage
  prefix, producing messages such as:

  ```text
  Parse error at 2:10: expected ';'
  Type error: cannot assign a value of type string to 'x' of type number
  Runtime error: division by zero
  ```
