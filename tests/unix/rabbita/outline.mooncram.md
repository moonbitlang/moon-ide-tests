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
162 |#cfg(target="js")
163 |fn reapply_child_sensitive_properties(
164 |  element : @dom.Element,
165 |  tag : String,
166 |  props : Props,
167 |) -> Unit {
    |...
177 |#cfg(target="js")
178 |fn insert_children(
179 |  node : @dom.Node,
180 |  children : Children[VNode],
181 |  scheduler : &Scheduler,
182 |  captured_link_listener : @dom.Listener,
183 |) -> Children[INode] {
    |...
211 |#cfg(target="js")
212 |fn VNode::insert(
213 |  self : Self,
214 |  scheduler : &Scheduler,
215 |  captured_link_listener : @dom.Listener,
216 |  parent : @dom.Node,
217 |  before : @js.Nullable[@dom.Node],
218 |) -> INode {
    |...
274 |#cfg(target="js")
275 |fn INode::to_vnode(self : Self) -> VNode {
    |...
291 |#cfg(target="js")
292 |fn VDom::to_vnode(self : Self) -> VNode {
    |...
297 |#cfg(not(target="js"))
298 |fn VDom::to_vnode(self : Self) -> VNode {
    |...
303 |pub fn VDom::to_string(self : Self) -> String {
    |...
308 |#cfg(target="js")
309 |fn[A] nullable(value : A) -> @js.Nullable[A] {
    |...
314 |#cfg(target="js")
315 |fn[A] null() -> @js.Nullable[A] {
    |...
320 |#cfg(target="js")
321 |pub fn VDom::update(self : Self, root : VNode, scheduler : &Scheduler) -> Unit {
    |...
332 |#cfg(not(target="js"))
333 |pub fn VDom::update(self : Self, vnode : VNode, _ : &Scheduler) -> Unit {
    |...
338 |#cfg(target="js")
339 |pub fn VDom::initialize_with_hydration(
340 |  vnode : VNode,
341 |  scheduler : &Scheduler,
342 |) -> VDom {
    |...
349 |#cfg(target="js")
350 |fn new_captured_link_listener(scheduler : &Scheduler) -> @dom.Listener {
    |...
369 |#cfg(target="js")
370 |pub fn VDom::initialize(
371 |  vnode : VNode,
372 |  scheduler : &Scheduler,
373 |  target_element_id? : String,
374 |) -> VDom {
    |...
450 |#cfg(not(target="js"))
451 |pub fn VDom::initialize(
452 |  vnode : VNode,
453 |  _ : &Scheduler,
454 |  target_element_id? : String,
455 |) -> VDom {
    |...
461 |#cfg(target="js")
462 |fn diff_document(
463 |  old : INode,
464 |  new : VNode,
465 |  scheduler : &Scheduler,
466 |  container? : @dom.Element,
467 |  captured_link_listener~ : @dom.Listener,
468 |) -> INode {
    |...
542 |#cfg(target="js")
543 |fn diff_node(
544 |  old : INode,
545 |  new : VNode,
546 |  scheduler : &Scheduler,
547 |  captured_link_listener : @dom.Listener,
548 |  parent : @dom.Node,
549 |  anchor : @js.Nullable[@dom.Node],
550 |) -> INode {
    |...
608 |#cfg(target="js")
609 |fn diff_props(
610 |  old : IProps,
611 |  new : Props,
612 |  scheduler : &Scheduler,
613 |  parent : @dom.Element,
614 |) -> IProps {
    |...
691 |#cfg(target="js")
692 |fn diff_children(
693 |  old : Children[INode],
694 |  new : Children[VNode],
695 |  scheduler : &Scheduler,
696 |  captured_link_listener : @dom.Listener,
697 |  parent : @dom.Node,
698 |  anchor : @js.Nullable[@dom.Node],
699 |) -> Children[INode] {
    |...
780 |#cfg(target="js")
781 |fn[A, B] Children::map(self : Children[A], f : (A) -> B) -> Children[B] {
    |...
790 |#cfg(target="js")
791 |fn variant_to_js_value(value : @variant.Variant) -> @js.Value {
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
 19 |let dom_events : Ref[Int32] = { val: 0, }
    |...
 26 |pub fn dom_event_count() -> Int32 {
    |...
 31 |pub impl Eq for VNode with fn equal(a, b) {
    |...
 36 |pub extend VNode with Eq::{equal, not_equal}
    |...
 39 |const CAPTURED_LINK_TAG : String = "RABBITA_CAPTURED_LINK"
    |...
 42 |const FRAGMENT_START_MARKER : String = "["
    |...
 45 |const FRAGMENT_END_MARKER : String = "]"
    |...
 48 |fn rendered_tag(tag : String) -> String {
    |...
 57 |#cfg(target="js")
 58 |fn is_captured_link_tag(tag : String) -> Bool {
    |...
 63 |fn is_html_void_element(tag : String) -> Bool {
    |...
 84 |pub fn VNode::thunk(hash : Int32, f : () -> VNode) -> VNode {
    |...
 89 |pub fn VNode::elem(
 90 |  tag : String,
 91 |  props : Props,
 92 |  children : Children[VNode],
 93 |  namespace_uri? : String,
 94 |) -> VNode {
    |...
 99 |pub fn VNode::text(s : String) -> VNode {
    |...
104 |pub fn VNode::link(
105 |  props : Props,
106 |  children : Children[VNode],
107 |  escape~ : Bool = false,
108 |) -> VNode {
    |...
114 |pub fn VNode::fragment(childs : Array[VNode]) -> VNode {
    |...
119 |pub fn VNode::document(props : Props, head : VNode, body : VNode) -> VNode {
    |...
124 |pub(all) enum Children[T] {
    |...
131 |#cfg(target="js")
132 |type Event = @dom.Event
    |...
135 |#cfg(not(target="js"))
136 |type Event = Unit
    |...
139 |pub struct Props {
    |...
147 |pub fn Props::new(
148 |  attrs : Map[String, String],
149 |  props : Map[String, @variant.Variant],
150 |  styles : Map[String, String],
151 |  handlers : Map[String, (Event, &Scheduler) -> Unit],
152 |) -> Props {
    |...
157 |fn[K : Eq + Hash, V] copy_map(src : Map[K, V]) -> Map[K, V] {
    |...
166 |pub fn Props::copy(self : Props) -> Props {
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
12 |pub extend SourcePath with Compare::{compare, ge, gt, le, lt}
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
