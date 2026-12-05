# rabbita outline

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' outline 'e2e/apps/rui/fixture/fixture.mbt'
 2 |using @rabbita {type Html, type Val}
   |...
 5 |pub fn section(id : String, title : String, body : Array[Html]) -> Html {
   |...
24 |pub fn mount(name : String, app : () -> Val[Html]) -> Unit {
   |...
"" (escaped)
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' outline 'e2e/apps/rui/message-scroller/message_scroller.mbt'
 2 |fn fixture_scroll_items(prefix : String) -> Array[Html] {
   |...
17 |fn message_scroller_fixture() -> Val[Html] {
   |...
"" (escaped)
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' outline 'e2e/apps/rui/toast/main.mbt'
2 |using @rabbita {type Html, type Val}
  |...
5 |using @html {div}
  |...
8 |fn main {
  |...
"" (escaped)
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' outline 'rabbita/clipboard/clipboard.mbt'
 2 |pub(all) enum Item {
   |...
13 |pub fn copy(item : Item, copied? : Cmd, failed? : (String) -> Cmd) -> Cmd {
   |...
23 |pub fn paste(pasted~ : (Item) -> Cmd, failed? : (String) -> Cmd) -> Cmd {
   |...
"" (escaped)
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' outline 'rabbita/dom/gpu_canvas_context.mbt'
2 |#cfg(target="js")
3 |#external
4 |type GPUCanvasContext
  |...
"" (escaped)
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' outline 'rabbita/internal/runtime/host_ssr_wbtest.mbt'
2 |#cfg(not(target="js"))
  |...
"" (escaped)
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' outline 'rabbita/internal/vdom/diff.mbt'
  2 |#cfg(target="js")
  3 |struct VDom {
    |...
 10 |#cfg(not(target="js"))
 11 |pub struct VDom {
    |...
 16 |#cfg(target="js")
 17 |priv struct IProps {
    |...
 23 |#cfg(target="js")
 24 |priv enum INode {
    |...
 32 |#cfg(target="js")
 33 |fn INode::start(self : Self) -> @dom.Node {
    |...
 43 |#cfg(target="js")
 44 |fn INode::end(self : Self) -> @dom.Node {
    |...
 54 |#cfg(target="js")
 55 |fn INode::needs_relocation(
 56 |  self : Self,
 57 |  anchor : @js.Nullable[@dom.Node],
 58 |) -> Bool {
    |...
 67 |#cfg(target="js")
 68 |fn INode::remove(self : Self, parent : @dom.Node) -> Unit {
    |...
 87 |#cfg(target="js")
 88 |fn INode::relocate(
 89 |  self : Self,
 90 |  parent : @dom.Node,
 91 |  before : @js.Nullable[@dom.Node],
 92 |) -> Unit {
    |...
121 |#cfg(target="js")
122 |fn insert_props(
123 |  element : @dom.Element,
124 |  tag : String,
125 |  props : Props,
126 |  scheduler : &Scheduler,
127 |  captured_link_listener : @dom.Listener,
128 |) -> IProps {
    |...
159 |#cfg(target="js")
160 |fn reapply_child_sensitive_properties(
161 |  element : @dom.Element,
162 |  tag : String,
163 |  props : Props,
164 |) -> Unit {
    |...
174 |#cfg(target="js")
175 |fn insert_children(
176 |  node : @dom.Node,
177 |  children : Children[VNode],
178 |  scheduler : &Scheduler,
179 |  captured_link_listener : @dom.Listener,
180 |) -> Children[INode] {
    |...
208 |#cfg(target="js")
209 |fn VNode::insert(
210 |  self : Self,
211 |  scheduler : &Scheduler,
212 |  captured_link_listener : @dom.Listener,
213 |  parent : @dom.Node,
214 |  before : @js.Nullable[@dom.Node],
215 |) -> INode {
    |...
271 |#cfg(target="js")
272 |fn INode::to_vnode(self : Self) -> VNode {
    |...
288 |#cfg(target="js")
289 |fn VDom::to_vnode(self : Self) -> VNode {
    |...
294 |#cfg(not(target="js"))
295 |fn VDom::to_vnode(self : Self) -> VNode {
    |...
300 |pub fn VDom::to_string(self : Self) -> String {
    |...
305 |#cfg(target="js")
306 |fn[A] nullable(value : A) -> @js.Nullable[A] {
    |...
311 |#cfg(target="js")
312 |fn[A] null() -> @js.Nullable[A] {
    |...
317 |#cfg(target="js")
318 |pub fn VDom::update(self : Self, root : VNode, scheduler : &Scheduler) -> Unit {
    |...
329 |#cfg(not(target="js"))
330 |pub fn VDom::update(self : Self, vnode : VNode, _ : &Scheduler) -> Unit {
    |...
335 |#cfg(target="js")
336 |pub fn VDom::initialize_with_hydration(
337 |  vnode : VNode,
338 |  scheduler : &Scheduler,
339 |) -> VDom {
    |...
346 |#cfg(target="js")
347 |fn new_captured_link_listener(scheduler : &Scheduler) -> @dom.Listener {
    |...
365 |#cfg(target="js")
366 |pub fn VDom::initialize(
367 |  vnode : VNode,
368 |  scheduler : &Scheduler,
369 |  target_element_id? : String,
370 |) -> VDom {
    |...
446 |#cfg(not(target="js"))
447 |pub fn VDom::initialize(
448 |  vnode : VNode,
449 |  _ : &Scheduler,
450 |  target_element_id? : String,
451 |) -> VDom {
    |...
457 |#cfg(target="js")
458 |fn diff_document(
459 |  old : INode,
460 |  new : VNode,
461 |  scheduler : &Scheduler,
462 |  container? : @dom.Element,
463 |  captured_link_listener~ : @dom.Listener,
464 |) -> INode {
    |...
538 |#cfg(target="js")
539 |fn diff_node(
540 |  old : INode,
541 |  new : VNode,
542 |  scheduler : &Scheduler,
543 |  captured_link_listener : @dom.Listener,
544 |  parent : @dom.Node,
545 |  anchor : @js.Nullable[@dom.Node],
546 |) -> INode {
    |...
604 |#cfg(target="js")
605 |fn diff_props(
606 |  old : IProps,
607 |  new : Props,
608 |  scheduler : &Scheduler,
609 |  parent : @dom.Element,
610 |) -> IProps {
    |...
684 |#cfg(target="js")
685 |fn diff_children(
686 |  old : Children[INode],
687 |  new : Children[VNode],
688 |  scheduler : &Scheduler,
689 |  captured_link_listener : @dom.Listener,
690 |  parent : @dom.Node,
691 |  anchor : @js.Nullable[@dom.Node],
692 |) -> Children[INode] {
    |...
773 |#cfg(target="js")
774 |fn[A, B] Children::map(self : Children[A], f : (A) -> B) -> Children[B] {
    |...
783 |#cfg(target="js")
784 |fn variant_to_js_value(value : @variant.Variant) -> @js.Value {
    |...
"" (escaped)
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' outline 'rabbita/internal/vdom/vdom.mbt'
  2 |using @cmd {trait Scheduler}
    |...
  5 |#warnings("-unused_constructor")
  6 |pub enum VNode {
    |...
 14 |pub impl Eq for VNode with fn equal(a, b) {
    |...
 19 |pub extend VNode with Eq::{equal, not_equal}
    |...
 22 |const CAPTURED_LINK_TAG : String = "RABBITA_CAPTURED_LINK"
    |...
 25 |const FRAGMENT_START_MARKER : String = "["
    |...
 28 |const FRAGMENT_END_MARKER : String = "]"
    |...
 31 |fn rendered_tag(tag : String) -> String {
    |...
 40 |#cfg(target="js")
 41 |fn is_captured_link_tag(tag : String) -> Bool {
    |...
 46 |fn is_html_void_element(tag : String) -> Bool {
    |...
 67 |pub fn VNode::thunk(hash : Int32, f : () -> VNode) -> VNode {
    |...
 72 |pub fn VNode::elem(
 73 |  tag : String,
 74 |  props : Props,
 75 |  children : Children[VNode],
 76 |  namespace_uri? : String,
 77 |) -> VNode {
    |...
 82 |pub fn VNode::text(s : String) -> VNode {
    |...
 87 |pub fn VNode::link(
 88 |  props : Props,
 89 |  children : Children[VNode],
 90 |  escape~ : Bool = false,
 91 |) -> VNode {
    |...
 97 |pub fn VNode::fragment(childs : Array[VNode]) -> VNode {
    |...
102 |pub fn VNode::document(props : Props, head : VNode, body : VNode) -> VNode {
    |...
107 |pub(all) enum Children[T] {
    |...
114 |#cfg(target="js")
115 |type Event = @dom.Event
    |...
118 |#cfg(not(target="js"))
119 |type Event = Unit
    |...
122 |pub struct Props {
    |...
130 |pub fn Props::new(
131 |  attrs : Map[String, String],
132 |  props : Map[String, @variant.Variant],
133 |  styles : Map[String, String],
134 |  handlers : Map[String, (Event, &Scheduler) -> Unit],
135 |) -> Props {
    |...
140 |fn[K : Eq + Hash, V] copy_map(src : Map[K, V]) -> Map[K, V] {
    |...
149 |pub fn Props::copy(self : Props) -> Props {
    |...
"" (escaped)
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' outline 'rui/sheet.mbt'
  3 |#derive(Debug, Eq)
  4 |pub(all) enum SheetSide {
    |...
 12 |pub extend SheetSide with Debug::{to_repr}
    |...
 15 |pub extend SheetSide with Eq::{equal, not_equal}
    |...
 18 |const SheetStyle : String = "min-width:0;min-height:0;max-height:100dvh;margin:0;border:0;border-radius:0;box-shadow:0 16px 48px rgb(0 0 0 / 0.2)"
    |...
 21 |fn sheet_side_value(side : SheetSide) -> String {
    |...
 31 |fn sheet_side_style(side : SheetSide) -> String {
    |...
 45 |fn sheet_closed_transform(side : SheetSide) -> String {
    |...
 59 |pub fn[C : @html.IsChildren] sheet(
 60 |  id? : String,
 61 |  class? : String,
 62 |  title? : String,
 63 |  hidden? : Bool,
 64 |  side~ : SheetSide = SheetRight,
 65 |  open? : Bool,
 66 |  closedby~ : String = "any",
 67 |  show_close~ : Bool = true,
 68 |  close_label~ : String = "Close",
 69 |  on_close? : @cmd.Emit[String],
 70 |  on_cancel? : @cmd.Cmd,
 71 |  attrs? : @html.Attrs,
 72 |  style~ : Array[String] = [],
 73 |  children : C,
 74 |) -> @html.Html {
    |...
128 |pub fn[C : @html.IsChildren] sheet_header(
129 |  id? : String,
130 |  class? : String,
131 |  title? : String,
132 |  attrs? : @html.Attrs,
133 |  style~ : Array[String] = [],
134 |  children : C,
135 |) -> @html.Html {
    |...
150 |pub fn[C : @html.IsChildren] sheet_footer(
151 |  id? : String,
152 |  class? : String,
153 |  title? : String,
154 |  attrs? : @html.Attrs,
155 |  style~ : Array[String] = [],
156 |  children : C,
157 |) -> @html.Html {
    |...
175 |pub fn[C : @html.IsChildren] sheet_title(
176 |  id? : String,
177 |  class? : String,
178 |  title? : String,
179 |  attrs? : @html.Attrs,
180 |  style~ : Array[String] = [],
181 |  children : C,
182 |) -> @html.Html {
    |...
194 |pub fn[C : @html.IsChildren] sheet_description(
195 |  id? : String,
196 |  class? : String,
197 |  title? : String,
198 |  attrs? : @html.Attrs,
199 |  style~ : Array[String] = [],
200 |  children : C,
201 |) -> @html.Html {
    |...
"" (escaped)
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' outline 'warren/path/sourcetree_path.mbt'
 2 |pub type Path = @p.Path
   |...
 5 |#derive(Eq, Compare, Hash)
 6 |struct SourcePath(String)
   |...
 9 |pub extend SourcePath with Eq::{equal, not_equal}
   |...
12 |pub extend SourcePath with Compare::{compare, op_ge, op_gt, op_le, op_lt}
   |...
15 |pub extend SourcePath with Hash::{hash, hash_combine}
   |...
18 |pub impl Debug for SourcePath with fn to_repr(self) {
   |...
23 |pub extend SourcePath with Debug::{to_repr}
   |...
26 |pub fn SourcePath::new(s : String) -> Self {
   |...
31 |pub impl Show for SourcePath with fn output(self, buf) {
   |...
36 |pub extend SourcePath with Show::{output, to_string}
   |...
39 |pub fn SourcePath::join(a : Self, b : String) -> Self {
   |...
44 |pub fn SourcePath::relative(a : Self, base : SourcePath) -> String {
   |...
"" (escaped)
```
