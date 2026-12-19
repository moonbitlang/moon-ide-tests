# json find-references original src/lib/json.mbt:3:3

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' find-references 'original' --loc 'src/lib/json.mbt:3:3'
Found 17 references for symbol 'original':
<WORKDIR>/src/lib/json.mbt:28:5-28:13:
   |   }
   |   let ctx = Context::{
   |     rest: input.to_array()[:],
28 |     original: input.to_array(),
   |     ^^^^^^^^
   |     skip: 0,
   |     arr_acc: [],

<WORKDIR>/src/lib/json.mbt:54:5-54:13:
   |   }
   |   let ctx = Context::{
   |     rest: input.to_array()[:],
54 |     original: input.to_array(),
   |     ^^^^^^^^
   |     skip: 0,
   |     arr_acc: [],

<WORKDIR>/src/lib/json.mbt:69:5-69:13:
   |   let input = [..state.rest, ..cont.to_array()]
   |   let ctx = Context::{
   |     rest: input[:],
69 |     original: input,
   |     ^^^^^^^^
   |     skip: 0,
   |     arr_acc: state.arr_acc,

<WORKDIR>/src/lib/json.mbt:108:9-108:17:
    | 
    | ///|
    | fn number_zero(ctx : Context, len : Int32) -> Value raise {
108 |   let { original, skip, .. } = ctx
    |         ^^^^^^^^
    |   match ctx.rest {
    |     [] => {

<WORKDIR>/src/lib/json.mbt:130:9-130:17:
    | 
    | ///|
    | fn number(ctx : Context, len : Int32) -> Value raise {
130 |   let { original, skip, .. } = ctx
    |         ^^^^^^^^
    |   match ctx.rest {
    |     ['0'..<='9', .. rest] => number({ ..ctx, rest, }, len + 1)

<WORKDIR>/src/lib/json.mbt:161:9-161:17:
    | 
    | ///|
    | fn number_frac_cont(ctx : Context, len : Int32) -> Value raise {
161 |   let { original, skip, .. } = ctx
    |         ^^^^^^^^
    |   match ctx.rest {
    |     ['0'..<='9', .. rest] => number_frac_cont({ ..ctx, rest, }, len + 1)

<WORKDIR>/src/lib/json.mbt:214:9-214:17:
    | 
    | ///|
    | fn number_exp_cont(ctx : Context, len : Int32) -> Value raise {
214 |   let { original, skip, .. } = ctx
    |         ^^^^^^^^
    |   match ctx.rest {
    |     ['0'..<='9', .. rest] => number_exp_cont({ ..ctx, rest, }, len + 1)

<WORKDIR>/src/lib/json.mbt:299:32-299:40:
    |     ['\\', .. rest] => string_escape({ ..ctx, rest, }, len, builder)
    |     [c, .. rest] =>
    |       if c.to_int() < 0x20 {
299 |         raise invalid_byte(ctx.original, skip + len)
    |                                ^^^^^^^^
    |       } else {
    |         builder.write_char(c)

<WORKDIR>/src/lib/json.mbt:353:39-353:47:
    |     }
    |     ['u', ..] =>
    |       unexpected({ ..ctx, skip: ctx.skip - 1, }, len + 6, 0, Checkpoint::Value)
353 |     [_, ..] => raise invalid_byte(ctx.original, ctx.skip + len + 1)
    |                                       ^^^^^^^^
    |     [] =>
    |       unexpected({ ..ctx, skip: ctx.skip - 1, }, len + 2, 0, Checkpoint::Value)

<WORKDIR>/src/lib/json.mbt:378:34-378:42:
    |           write_codepoint(ctx, ctx.skip + len, codepoint, builder)
    |           string_scan({ ..ctx, rest, }, len + 12, builder)
    |         } else {
378 |           raise invalid_byte(ctx.original, ctx.skip + len + 8)
    |                                  ^^^^^^^^
    |         }
    |       }

<WORKDIR>/src/lib/json.mbt:395:35-395:43:
    |           0,
    |           Checkpoint::Value,
    |         )
395 |       _ => raise invalid_byte(ctx.original, ctx.skip + len + 6)
    |                                   ^^^^^^^^
    |     }
    |   } else if code_unit.is_trailing_surrogate() {

<WORKDIR>/src/lib/json.mbt:398:28-398:36:
    |       _ => raise invalid_byte(ctx.original, ctx.skip + len + 6)
    |     }
    |   } else if code_unit.is_trailing_surrogate() {
398 |     raise invalid_byte(ctx.original, ctx.skip + len + 2)
    |                            ^^^^^^^^
    |   } else {
    |     write_codepoint(ctx, ctx.skip + len + 2, code_unit, builder)

<WORKDIR>/src/lib/json.mbt:427:33-427:41:
    |     '0'..<='9' => c.to_int() - '0'.to_int()
    |     'a'..<='f' => c.to_int() - 'a'.to_int() + 10
    |     'A'..<='F' => c.to_int() - 'A'.to_int() + 10
427 |     _ => raise invalid_byte(ctx.original, index)
    |                                 ^^^^^^^^
    |   }
    | }

<WORKDIR>/src/lib/json.mbt:440:36-440:44:
    | ) -> Unit raise {
    |   match codepoint.to_char() {
    |     Some(c) => builder.write_char(c)
440 |     None => raise invalid_byte(ctx.original, index)
    |                                    ^^^^^^^^
    |   }
    | }

<WORKDIR>/src/lib/json.mbt:600:15-600:23:
    | 
    | ///|
    | fn terminate(ctx : Context, value : Json) -> Value raise {
600 |   let { rest, original, skip, arr_acc, obj_acc, .. } = ctx
    |               ^^^^^^^^
    |   match rest {
    |     // skip whitespace

<WORKDIR>/src/lib/json.mbt:619:9-619:17:
    |   len : Int32,
    |   func_data : Checkpoint,
    | ) -> Value raise {
619 |   let { original, arr_acc, obj_acc, skip, stack, decode, .. } = ctx
    |         ^^^^^^^^
    |   let required_size = skip + pos + len
    |   let original_size = original.length()

<WORKDIR>/src/lib/json.mbt:633:28-633:36:
    |       checkpoint: func_data,
    |     })
    |   } else {
633 |     raise invalid_byte(ctx.original, ctx.skip + pos)
    |                            ^^^^^^^^
    |   }
    | }
"" (escaped)
```
