# json find-references Continue src\lib\value.mbt:3:3

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' find-references 'Continue' --loc 'src\lib\value.mbt:3:3'
Found 9 references for symbol 'Continue':
<WORKDIR>/src\lib\json.mbt:38:5-38:13:
   |   match value(ctx) {
   |     Finish({ value, rest: [], .. }) => value
   |     Finish({ rest, .. }) => raise invalid_byte([..rest], 0)
38 |     Continue({ stack: [], checkpoint: Checkpoint::NumberI(n), .. }) => Json(n)
   |     ^^^^^^^^
   |     Continue({ stack: [], checkpoint: Checkpoint::NumberD(n), .. }) => Json(n)
   |     Continue({ checkpoint: Checkpoint::FloatError(token, skip), .. }) =>

<WORKDIR>/src\lib\json.mbt:39:5-39:13:
   |     Finish({ value, rest: [], .. }) => value
   |     Finish({ rest, .. }) => raise invalid_byte([..rest], 0)
   |     Continue({ stack: [], checkpoint: Checkpoint::NumberI(n), .. }) => Json(n)
39 |     Continue({ stack: [], checkpoint: Checkpoint::NumberD(n), .. }) => Json(n)
   |     ^^^^^^^^
   |     Continue({ checkpoint: Checkpoint::FloatError(token, skip), .. }) =>
   |       raise ParseError(UnexpectedSequence(token.to_owned(), skip))

<WORKDIR>/src\lib\json.mbt:40:5-40:13:
   |     Finish({ rest, .. }) => raise invalid_byte([..rest], 0)
   |     Continue({ stack: [], checkpoint: Checkpoint::NumberI(n), .. }) => Json(n)
   |     Continue({ stack: [], checkpoint: Checkpoint::NumberD(n), .. }) => Json(n)
40 |     Continue({ checkpoint: Checkpoint::FloatError(token, skip), .. }) =>
   |     ^^^^^^^^
   |       raise ParseError(UnexpectedSequence(token.to_owned(), skip))
   |     Continue({ checkpoint: cp, .. }) => raise ParseError(UnexpectedEnd(cp))

<WORKDIR>/src\lib\json.mbt:42:5-42:13:
   |     Continue({ stack: [], checkpoint: Checkpoint::NumberD(n), .. }) => Json(n)
   |     Continue({ checkpoint: Checkpoint::FloatError(token, skip), .. }) =>
   |       raise ParseError(UnexpectedSequence(token.to_owned(), skip))
42 |     Continue({ checkpoint: cp, .. }) => raise ParseError(UnexpectedEnd(cp))
   |     ^^^^^^^^
   |   }
   | }

<WORKDIR>/src\lib\json.mbt:624:12-624:20:
    |   let original_size = original.length()
    |   if original_size <= required_size {
    |     let rest = original[skip:]
624 |     Value::Continue(ContinueValue::{
    |            ^^^^^^^^
    |       rest,
    |       arr_acc,

<WORKDIR>/src\tests\incr.mbt:10:24-10:32:
   | fn continue_chunks(chunks : ArrayView[String], value : Value) -> Value raise {
   |   match (chunks, value) {
   |     ([], value) => value
10 |     ([chunk, .. rest], Continue(state)) =>
   |                        ^^^^^^^^
   |       continue_chunks(rest, decode_continue(chunk, state))
   |     ([_, ..], Finish(_)) =>

<WORKDIR>/src\tests\incr.mbt:41:5-41:13:
   |         ", got " +
   |         String::from_array([..rest]),
   |       )
41 |     Continue(_) => incr_fail("expected chunked JSON to finish: " + name)
   |     ^^^^^^^^
   |   }
   | }

<WORKDIR>/src\tests\incr.mbt:57:5-57:13:
   |         "expected chunked parser rejection, got non-parser error: " + name,
   |       )
   |   } noraise {
57 |     Continue(_) =>
   |     ^^^^^^^^
   |       incr_fail("expected chunked parser rejection, got continuation: " + name)
   |     Finish(_) =>

<WORKDIR>/src\tests\incr.mbt:139:5-139:13:
    |       @debug.assert_eq(value, Json::object({ "a": Json::number(1.0) }))
    |       assert_eq(String::from_array([..rest]), " trailing")
    |     }
139 |     Continue(_) =>
    |     ^^^^^^^^
    |       incr_fail("expected chunked parser to finish with trailing rest")
    |   }
"" (escaped)
```
