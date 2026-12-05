# json find-references Context src\lib\json.mbt:2:13

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' find-references 'Context' --loc 'src\lib\json.mbt:2:13'
Found 33 references for symbol 'Context':
<WORKDIR>/src\lib\json.mbt:26:13-26:20:
   |     Some(decode) => decode
   |     None => ()
   |   }
26 |   let ctx = Context::{
   |             ^^^^^^^
   |     rest: input.to_array()[:],
   |     original: input.to_array(),

<WORKDIR>/src\lib\json.mbt:52:13-52:20:
   |     Some(decode) => decode
   |     None => ()
   |   }
52 |   let ctx = Context::{
   |             ^^^^^^^
   |     rest: input.to_array()[:],
   |     original: input.to_array(),

<WORKDIR>/src\lib\json.mbt:67:13-67:20:
   | ///|
   | pub fn decode_continue(cont : String, state : ContinueValue) -> Value raise {
   |   let input = [..state.rest, ..cont.to_array()]
67 |   let ctx = Context::{
   |             ^^^^^^^
   |     rest: input[:],
   |     original: input,

<WORKDIR>/src\lib\json.mbt:86:16-86:23:
   | }
   | 
   | ///|
86 | fn value(ctx : Context) -> Value raise {
   |                ^^^^^^^
   |   match ctx.rest {
   |     // skip whitespace

<WORKDIR>/src\lib\json.mbt:107:22-107:29:
    | // number {{{
    | 
    | ///|
107 | fn number_zero(ctx : Context, len : Int32) -> Value raise {
    |                      ^^^^^^^
    |   let { original, skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:129:17-129:24:
    | }
    | 
    | ///|
129 | fn number(ctx : Context, len : Int32) -> Value raise {
    |                 ^^^^^^^
    |   let { original, skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:152:22-152:29:
    | }
    | 
    | ///|
152 | fn number_frac(ctx : Context, len : Int32) -> Value raise {
    |                      ^^^^^^^
    |   match ctx.rest {
    |     ['0'..<='9', .. rest] => number_frac_cont({ ..ctx, rest, }, len + 1)

<WORKDIR>/src\lib\json.mbt:160:27-160:34:
    | }
    | 
    | ///|
160 | fn number_frac_cont(ctx : Context, len : Int32) -> Value raise {
    |                           ^^^^^^^
    |   let { original, skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:174:9-174:16:
    | 
    | ///|
    | fn float_decode(
174 |   ctx : Context,
    |         ^^^^^^^
    |   len : Int32,
    |   token : ArrayView[Char],

<WORKDIR>/src\lib\json.mbt:196:21-196:28:
    | }
    | 
    | ///|
196 | fn number_exp(ctx : Context, len : Int32) -> Value raise {
    |                     ^^^^^^^
    |   match ctx.rest {
    |     ['0'..<='9', .. rest] => number_exp_cont({ ..ctx, rest, }, len + 1)

<WORKDIR>/src\lib\json.mbt:205:26-205:33:
    | }
    | 
    | ///|
205 | fn number_exp_sign(ctx : Context, len : Int32) -> Value raise {
    |                          ^^^^^^^
    |   match ctx.rest {
    |     ['0'..<='9', .. rest] => number_exp_cont({ ..ctx, rest, }, len + 1)

<WORKDIR>/src\lib\json.mbt:213:26-213:33:
    | }
    | 
    | ///|
213 | fn number_exp_cont(ctx : Context, len : Int32) -> Value raise {
    |                          ^^^^^^^
    |   let { original, skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:225:23-225:30:
    | }
    | 
    | ///|
225 | fn number_minus(ctx : Context) -> Value raise {
    |                       ^^^^^^^
    |   match ctx.rest {
    |     ['0', .. rest] => number_zero({ ..ctx, rest, }, 2)

<WORKDIR>/src\lib\json.mbt:234:25-234:32:
    | }
    | 
    | ///|
234 | fn integer_decode(ctx : Context, token : ArrayView[Char]) -> Int32 raise {
    |                         ^^^^^^^
    |   try ctx.decode.integer(token) catch {
    |     _ => raise ParseError(UnexpectedSequence(token.to_owned(), ctx.skip))

<WORKDIR>/src\lib\json.mbt:247:16-247:23:
    | // constants {{{
    | 
    | ///|
247 | fn true_(ctx : Context) -> Value raise {
    |                ^^^^^^^
    |   match ctx.rest {
    |     ['r', 'u', 'e', .. rest] =>

<WORKDIR>/src\lib\json.mbt:256:17-256:24:
    | }
    | 
    | ///|
256 | fn false_(ctx : Context) -> Value raise {
    |                 ^^^^^^^
    |   match ctx.rest {
    |     ['a', 'l', 's', 'e', .. rest] =>

<WORKDIR>/src\lib\json.mbt:265:15-265:22:
    | }
    | 
    | ///|
265 | fn null(ctx : Context) -> Value raise {
    |               ^^^^^^^
    |   match ctx.rest {
    |     ['u', 'l', 'l', .. rest] =>

<WORKDIR>/src\lib\json.mbt:278:17-278:24:
    | // string {{{
    | 
    | ///|
278 | fn string(ctx : Context, len : Int32) -> Value raise {
    |                 ^^^^^^^
    |   let builder = StringBuilder(capacity=len)
    |   string_scan(ctx, len, builder)

<WORKDIR>/src\lib\json.mbt:285:9-285:16:
    | 
    | ///|
    | fn string_scan(
285 |   ctx : Context,
    |         ^^^^^^^
    |   len : Int32,
    |   builder : StringBuilder,

<WORKDIR>/src\lib\json.mbt:310:9-310:16:
    | 
    | ///|
    | fn string_escape(
310 |   ctx : Context,
    |         ^^^^^^^
    |   len : Int32,
    |   builder : StringBuilder,

<WORKDIR>/src\lib\json.mbt:361:9-361:16:
    | 
    | ///|
    | fn string_unicode(
361 |   ctx : Context,
    |         ^^^^^^^
    |   len : Int32,
    |   code_unit : Int32,

<WORKDIR>/src\lib\json.mbt:407:9-407:16:
    | 
    | ///|
    | fn unicode_escape_value(
407 |   ctx : Context,
    |         ^^^^^^^
    |   len : Int32,
    |   a : Char,

<WORKDIR>/src\lib\json.mbt:422:20-422:27:
    | }
    | 
    | ///|
422 | fn hex_value(ctx : Context, index : Int32, c : Char) -> Int32 raise {
    |                    ^^^^^^^
    |   match c {
    |     '0'..<='9' => c.to_int() - '0'.to_int()

<WORKDIR>/src\lib\json.mbt:433:9-433:16:
    | 
    | ///|
    | fn write_codepoint(
433 |   ctx : Context,
    |         ^^^^^^^
    |   index : Int32,
    |   codepoint : Int32,

<WORKDIR>/src\lib\json.mbt:449:22-449:29:
    | // array {{{
    | 
    | ///|
449 | fn array_start(ctx : Context, len : Int32) -> Value raise {
    |                      ^^^^^^^
    |   let { decode, skip, arr_acc, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:474:21-474:28:
    | }
    | 
    | ///|
474 | fn array_push(ctx : Context, value0 : Json) -> Value raise {
    |                     ^^^^^^^
    |   let { skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:501:23-501:30:
    | // object {{{
    | 
    | ///|
501 | fn object_start(ctx : Context, len : Int32) -> Value raise {
    |                       ^^^^^^^
    |   let { obj_acc, skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:533:23-533:30:
    | }
    | 
    | ///|
533 | fn object_value(ctx : Context, key : String) -> Value raise {
    |                       ^^^^^^^
    |   let { skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:547:22-547:29:
    | }
    | 
    | ///|
547 | fn object_push(ctx : Context, value0 : Json, key : String) -> Value raise {
    |                      ^^^^^^^
    |   let { skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:570:21-570:28:
    | }
    | 
    | ///|
570 | fn object_key(ctx : Context) -> Value raise {
    |                     ^^^^^^^
    |   let { skip, .. } = ctx
    |   match ctx.rest {

<WORKDIR>/src\lib\json.mbt:583:20-583:27:
    | // }}}
    | 
    | ///|
583 | fn continue_(ctx : Context, value : Json) -> Value raise {
    |                    ^^^^^^^
    |   match ctx.stack.last() {
    |     None => terminate(ctx, value)

<WORKDIR>/src\lib\json.mbt:599:20-599:27:
    | }
    | 
    | ///|
599 | fn terminate(ctx : Context, value : Json) -> Value raise {
    |                    ^^^^^^^
    |   let { rest, original, skip, arr_acc, obj_acc, .. } = ctx
    |   match rest {

<WORKDIR>/src\lib\json.mbt:614:9-614:16:
    | 
    | ///|
    | fn unexpected(
614 |   ctx : Context,
    |         ^^^^^^^
    |   pos : Int32,
    |   len : Int32,
"" (escaped)
```
