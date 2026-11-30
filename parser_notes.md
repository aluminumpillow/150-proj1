I'd use **a bottom-up pass to learn the building blocks, then a top-down trace of one program**.

For every function, track three things: **what text it consumes, what value it produces, and where it leaves the cursor**.

1. Start with the parser's contract.

   Read [`initialState` and `runParser`](parser.kl#L22), alongside the AST definitions in [syntax.kl](syntax.kl#L35).

   Conceptually:

   ```text
   State    = { src: String, index: Int }
   Parser a = State -> Result { value: a, state: State } ParseError
   ```

   The file relies on type inference rather than declaring a `Parser` type.

   A successful parser returns two things:

   - `value`: the information it recognized, such as a name or AST node.
   - `state`: the source and the next position to read.

   The source string stays intact; consuming text means advancing `index`.

   Keep the destination in mind: `Program` is a list of statements, and statements contain expression trees. Parsing `1 + 2` builds a `BinOpExpr`; evaluation happens later.

2. Understand the smallest parsers and when they run.

   Read [`peekChar`, `advance`, `satisfy`, and `charP`](parser.kl#L67), followed by [`text`](parser.kl#L161).

   Their jobs are small:

   | Function | Job |
   |---|---|
   | `peekChar st` | Inspect the current character. |
   | `advance st n` | Produce a state with its cursor moved forward. |
   | `satisfy test label` | Build a parser that accepts one character satisfying `test`. |
   | `charP c` | Build a parser accepting exactly `c`. |
   | `text lit` | Build a parser accepting an exact sequence of characters. |

   Distinguish **building a parser** from **running one**:

   ```kl
   charP "a"                   # builds a parser
   runParser (charP "a") "abc" # runs it
   ```

   The second expression produces, conceptually:

   ```text
   Ok {
     value = "a",
     state = { src = "abc", index = 1 }
   }
   ```

   That `fn st => ...` pattern throughout the file means the work waits until a state is supplied.

3. Learn the combinators as a vocabulary.

   Read the helpers starting at [`pureP`](parser.kl#L31). Your monad connection applies directly here.

   | Expression | Read it as |
   |---|---|
   | `pureP x` | Return `x` successfully without consuming input. |
   | `andThen p next` | Parse with `p`, then use its value to choose the next parser. |
   | `mapP f p` | Parse with `p`, then transform its value using `f`. |
   | `keepRight p q` | Parse both; keep `q`'s value. |
   | `keepLeft p q` | Parse both; keep `p`'s value. |
   | `orElse p q` | Try `p`; on failure, try `q` from the original state. |
   | `many p` | Collect matches until `p` fails. |
   | `manyTill p terminator` | Collect matches until the terminator succeeds; consume the terminator. |

   Also read `many1`, `optional`, and [`sepBy`](parser.kl#L367). They express common grammar patterns: repetition, optional syntax, and separated lists.

   Practice translating [`parenthesized`](parser.kl#L400):

   ```kl
   let parenthesized p =
     keepRight (symbol "(") (keepLeft p (symbol ")"));
   ```

   Into English:

   > Parse `(`, then `p`, then `)`. Return the value produced by `p`.

   Once you can read expressions like this comfortably, much of the grammar becomes straightforward.

4. Read the layer that recognizes words, literals, and punctuation.

   Start with [`skipSpace` and `lexeme`](parser.kl#L174).

   ```kl
   let lexeme p =
     keepLeft p skipSpace;
   ```

   It keeps `p`'s result while consuming whitespace and comments afterward. For example, parsing `identifier` against:

   ```text
   x   +
   ```

   returns `"x"` and leaves the cursor at index `4`, pointing to `+`.

   Then read `numberLiteral`, `identifier`, `stringLiteral`, [`keyword`, and `symbol`](parser.kl#L345).

   Pay attention to these distinctions:

   - `text "let"` recognizes those characters.
   - `keyword "let"` additionally checks the identifier boundary.
   - `symbol "+"` recognizes punctuation and skips following whitespace/comments.
   - `symbolExcept "=" ["=", ">"]` prevents assignment from matching the beginning of `===` or `=>`.

   For numbers, first understand how `numberText` combines digits with an optional fractional part. Revisit normalization and the finite-number bound afterward.

5. Trace one declaration before opening every expression parser.

   Read [`letStatement`](parser.kl#L606). Treat its `parseExpr` argument as an already-working expression parser for this pass.

   Trace this source:

   ```ts
   let x = 1 + 2 * 3;
   ```

   The declaration parser proceeds like this:

   | Component | Produced value | Next cursor index |
   |---|---|---:|
   | `keyword "let"` | `"let"` | 4 |
   | `identifier` | `"x"` | 6 |
   | Optional type annotation | `None` | 6 |
   | Assignment `=` | `"="` | 8 |
   | `parseExpr` | Expression AST | 17 |
   | `symbol ";"` | `";"` | 18 |
   | `pureP (LetStmt ...)` | Statement AST | 18 |

   Notice how `andThen` retains `name`, `ann`, and `expr` in nested functions. They remain available when the final constructor runs:

   ```kl
   pureP (LetStmt name ann expr)
   ```

   This is an especially useful example of `bind`: each stage can use values obtained earlier, while the combinator passes the cursor automatically.

6. Open the expression parser and study how trees get grouped.

   Read [`primaryExpression`](parser.kl#L499), then postfix, unary, multiplication, addition, comparison, equality, the logical operators, and assignment.

   Each operator level uses a tighter level to parse its operands. For example:

   ```kl
   let additionExpression parseExpr =
     chainLeft1 (multiplicationExpression parseExpr)
       (orElse (binaryOperator "+" AddOp)
         (binaryOperator "-" SubOp));
   ```

   Each addition operand can already contain multiplication. That is why the expression above becomes:

   ```text
   Add(1, Mul(2, 3))
   ```

   Here `Add` and `Mul` are shorthand for AST constructors.

   Study [`binaryOperator`](parser.kl#L542) together with [`chainLeft1`](parser.kl#L389). The operator parser produces a **function that builds an AST node**. `chainLeft1` collects these functions and their right operands, then folds from the left.

   Consequently:

   ```text
   10 - 3 - 2  →  Sub(Sub(10, 3), 2)
   ```

   Assignment gets its right side from the full expression parser, producing:

   ```text
   a = b = 5  →  Assign(a, Assign(b, 5))
   ```

7. Study recursion, backtracking, and parsers that return functions.

   The parameter named `parseExpr` is itself a parser. Helpers receive it so they can parse a whole expression inside parentheses, arguments, record fields, or arrow bodies.

   [`expressionParser`](parser.kl#L595) connects these pieces by passing itself into those helpers. Its explicit `st` argument delays the recursive work until the parser runs.

   For backtracking, follow `(x)` through [`primaryExpression`](parser.kl#L499). The arrow-function attempt reads a prefix but fails because a typed parameter requires `:`. `orElse` restores the original position, allowing the parenthesized-expression alternative to succeed.

   Then study [`callSuffix`, `fieldSuffix`, and `postfixExpression`](parser.kl#L513). A suffix produces a function that wraps an existing expression:

   ```text
   f         → VarExpr "f"
   f(1)      → AppExpr (VarExpr "f") [NumberExpr 1.0]
   f(1).x    → FieldExpr (AppExpr ...) "x"
   ```

   Finally, read the type parsers and arrow-function parser. Keep these two forms distinct:

   ```ts
   (x: number) => number         // function type
   (x: number): number => x + 1  // function expression
   ```

8. Return to the entry point and connect everything.

   Read [`parse` and `programParser`](parser.kl#L659), then [`statementParser`](parser.kl#L640).

   ```kl
   let programParser =
     keepRight skipSpace
       (manyTill statementParser
         (keepRight skipSpace endOfInput));
   ```

   It skips initial whitespace/comments, collects statements, and finishes when the EOF parser succeeds. Blocks use the same repetition pattern with `}` as their terminator.

   For the declaration you traced, the public result is:

   ```kl
   Ok [
     LetStmt "x" None
       (BinOpExpr AddOp
         (NumberExpr 1.0)
         (BinOpExpr MulOp
           (NumberExpr 2.0)
           (NumberExpr 3.0)))
   ]
   ```

   `parse` removes the internal cursor information and returns the AST.

Use the [primitive tests](test_parser.kl#L75) to practice predicting values and cursor positions, and the [expression tests](test_parser_2bc.kl#L139) to practice predicting AST shapes. Good examples to trace independently are `(x);`, `a = b = 5;`, `f(1).x;`, and `let x = ;`.
