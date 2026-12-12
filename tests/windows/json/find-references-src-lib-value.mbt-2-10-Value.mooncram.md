# json find-references Value src\lib\value.mbt:2:10

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' find-references 'Value' --loc 'src\lib\value.mbt:2:10'
Found 32 references for symbol 'Value':
<WORKDIR>/src\lib\json.mbt:47:59-47:64:
   | }
   | 
   | ///|
47 | pub fn decode_start(input : String, decode? : &Decode) -> Value raise {
   |                                                           ^^^^^
   |   let decode : &Decode = match decode {
   |     Some(decode) => decode

<WORKDIR>/src\lib\json.mbt:65:65-65:70:
   | }
   | 
   | ///|
65 | pub fn decode_continue(cont : String, state : ContinueValue) -> Value raise {
   |                                                                 ^^^^^
   |   let input = [..state.rest, ..cont.to_array()]
   |   let ctx = Context::{

<WORKDIR>/src\lib\json.mbt:86:28-86:33:
   | }
   | 
   | ///|
86 | fn value(ctx : Context) -> Value raise {
   |                            ^^^^^
   |   match ctx.rest {
   |     // skip whitespace

<WORKDIR>/src\lib\json.mbt:107:47-107:52:
    | // number {{{
    | 
    | ///|
107 | fn number_zero(ctx : Context, len : Int32) -> Value raise {
    |                                               ^^^^^
    |   let { original, skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:129:42-129:47:
    | }
    | 
    | ///|
129 | fn number(ctx : Context, len : Int32) -> Value raise {
    |                                          ^^^^^
    |   let { original, skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:152:47-152:52:
    | }
    | 
    | ///|
152 | fn number_frac(ctx : Context, len : Int32) -> Value raise {
    |                                               ^^^^^
    |   match ctx.rest {
    |     ['0'..<='9', .. rest] => number_frac_cont({ ..ctx, rest, }, len + 1)

<WORKDIR>/src\lib\json.mbt:160:52-160:57:
    | }
    | 
    | ///|
160 | fn number_frac_cont(ctx : Context, len : Int32) -> Value raise {
    |                                                    ^^^^^
    |   let { original, skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:177:6-177:11:
    |   ctx : Context,
    |   len : Int32,
    |   token : ArrayView[Char],
177 | ) -> Value raise {
    |      ^^^^^
    |   let { skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:196:46-196:51:
    | }
    | 
    | ///|
196 | fn number_exp(ctx : Context, len : Int32) -> Value raise {
    |                                              ^^^^^
    |   match ctx.rest {
    |     ['0'..<='9', .. rest] => number_exp_cont({ ..ctx, rest, }, len + 1)

<WORKDIR>/src\lib\json.mbt:205:51-205:56:
    | }
    | 
    | ///|
205 | fn number_exp_sign(ctx : Context, len : Int32) -> Value raise {
    |                                                   ^^^^^
    |   match ctx.rest {
    |     ['0'..<='9', .. rest] => number_exp_cont({ ..ctx, rest, }, len + 1)

<WORKDIR>/src\lib\json.mbt:213:51-213:56:
    | }
    | 
    | ///|
213 | fn number_exp_cont(ctx : Context, len : Int32) -> Value raise {
    |                                                   ^^^^^
    |   let { original, skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:225:35-225:40:
    | }
    | 
    | ///|
225 | fn number_minus(ctx : Context) -> Value raise {
    |                                   ^^^^^
    |   match ctx.rest {
    |     ['0', .. rest] => number_zero({ ..ctx, rest, }, 2)

<WORKDIR>/src\lib\json.mbt:247:28-247:33:
    | // constants {{{
    | 
    | ///|
247 | fn true_(ctx : Context) -> Value raise {
    |                            ^^^^^
    |   match ctx.rest {
    |     ['r', 'u', 'e', .. rest] =>

<WORKDIR>/src\lib\json.mbt:256:29-256:34:
    | }
    | 
    | ///|
256 | fn false_(ctx : Context) -> Value raise {
    |                             ^^^^^
    |   match ctx.rest {
    |     ['a', 'l', 's', 'e', .. rest] =>

<WORKDIR>/src\lib\json.mbt:265:27-265:32:
    | }
    | 
    | ///|
265 | fn null(ctx : Context) -> Value raise {
    |                           ^^^^^
    |   match ctx.rest {
    |     ['u', 'l', 'l', .. rest] =>

<WORKDIR>/src\lib\json.mbt:278:42-278:47:
    | // string {{{
    | 
    | ///|
278 | fn string(ctx : Context, len : Int32) -> Value raise {
    |                                          ^^^^^
    |   let builder = StringBuilder(capacity=len)
    |   string_scan(ctx, len, builder)

<WORKDIR>/src\lib\json.mbt:288:6-288:11:
    |   ctx : Context,
    |   len : Int32,
    |   builder : StringBuilder,
288 | ) -> Value raise {
    |      ^^^^^
    |   let { skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:313:6-313:11:
    |   ctx : Context,
    |   len : Int32,
    |   builder : StringBuilder,
313 | ) -> Value raise {
    |      ^^^^^
    |   match ctx.rest {
    |     ['"', .. rest] => {

<WORKDIR>/src\lib\json.mbt:366:6-366:11:
    |   code_unit : Int32,
    |   rest : ArrayView[Char],
    |   builder : StringBuilder,
366 | ) -> Value raise {
    |      ^^^^^
    |   if code_unit.is_leading_surrogate() {
    |     match rest {

<WORKDIR>/src\lib\json.mbt:449:47-449:52:
    | // array {{{
    | 
    | ///|
449 | fn array_start(ctx : Context, len : Int32) -> Value raise {
    |                                               ^^^^^
    |   let { decode, skip, arr_acc, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:474:48-474:53:
    | }
    | 
    | ///|
474 | fn array_push(ctx : Context, value0 : Json) -> Value raise {
    |                                                ^^^^^
    |   let { skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:501:48-501:53:
    | // object {{{
    | 
    | ///|
501 | fn object_start(ctx : Context, len : Int32) -> Value raise {
    |                                                ^^^^^
    |   let { obj_acc, skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:533:49-533:54:
    | }
    | 
    | ///|
533 | fn object_value(ctx : Context, key : String) -> Value raise {
    |                                                 ^^^^^
    |   let { skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:547:63-547:68:
    | }
    | 
    | ///|
547 | fn object_push(ctx : Context, value0 : Json, key : String) -> Value raise {
    |                                                               ^^^^^
    |   let { skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:570:33-570:38:
    | }
    | 
    | ///|
570 | fn object_key(ctx : Context) -> Value raise {
    |                                 ^^^^^
    |   let { skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:583:46-583:51:
    | // }}}
    | 
    | ///|
583 | fn continue_(ctx : Context, value : Json) -> Value raise {
    |                                              ^^^^^
    |   match ctx.stack.last() {
    |     None => terminate(ctx, value)

<WORKDIR>/src\lib\json.mbt:599:46-599:51:
    | }
    | 
    | ///|
599 | fn terminate(ctx : Context, value : Json) -> Value raise {
    |                                              ^^^^^
    |   let { rest, original, skip, arr_acc, obj_acc, .. } = ctx
    |   match rest {

<WORKDIR>/src\lib\json.mbt:604:11-604:16:
    |   match rest {
    |     // skip whitespace
    |     [' ' | '\n' | '\r' | '\t', .. rest] => terminate({ ..ctx, rest, }, value)
604 |     [] => Value::Finish({ value, arr_acc, obj_acc, rest: [][:], })
    |           ^^^^^
    |     _ => {
    |       let rest = original[skip:]

<WORKDIR>/src\lib\json.mbt:607:7-607:12:
    |     [] => Value::Finish({ value, arr_acc, obj_acc, rest: [][:], })
    |     _ => {
    |       let rest = original[skip:]
607 |       Value::Finish({ value, arr_acc, obj_acc, rest, })
    |       ^^^^^
    |     }
    |   }

<WORKDIR>/src\lib\json.mbt:618:6-618:11:
    |   pos : Int32,
    |   len : Int32,
    |   func_data : Checkpoint,
618 | ) -> Value raise {
    |      ^^^^^
    |   let { original, arr_acc, obj_acc, skip, stack, decode, .. } = ctx
    |   let required_size = skip + pos + len

<WORKDIR>/src\lib\json.mbt:624:5-624:10:
    |   let original_size = original.length()
    |   if original_size <= required_size {
    |     let rest = original[skip:]
624 |     Value::Continue(ContinueValue::{
    |     ^^^^^
    |       rest,
    |       arr_acc,

<WORKDIR>/src\top.mbt:7:8-7:13:
  |   decode,
  |   decode_start,
  |   decode_continue,
7 |   type Value,
  |        ^^^^^
  |   type ContinueValue,
  |   type FinishValue,
"" (escaped)
```
