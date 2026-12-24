# rabbita find-references VNode rabbita/internal/vdom/vdom.mbt:6:10

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' find-references 'VNode' --loc 'rabbita/internal/vdom/vdom.mbt:6:10'
Found 70 references for symbol 'VNode':
<WORKDIR>/rabbita/html/html.mbt:2:34-2:39:
  | ///|
2 | using @vdom {type Children, type VNode}
  |                                  ^^^^^
  | 
  | ///|

<WORKDIR>/rabbita/html/html.mbt:11:28-11:33:
   | /// An HTML value produced by the constructors in this package.
   | #derive(Eq)
   | #alias(T)
11 | pub(all) struct Html(@vdom.VNode)
   |                            ^^^^^
   | 
   | ///|

<WORKDIR>/rabbita/html/html.mbt:17:51-17:56:
   | pub extend Html with Eq::{equal, not_equal}
   | 
   | ///|
17 | pub fn Html::to_virtual_dom(self : Html) -> @vdom.VNode {
   |                                                   ^^^^^
   |   self.0
   | }

<WORKDIR>/rabbita/html/html.mbt:22:38-22:43:
   | }
   | 
   | ///|
22 | pub fn Html::from_vnode(vdom : @vdom.VNode) -> Html {
   |                                      ^^^^^
   |   Html(vdom)
   | }

<WORKDIR>/rabbita/html/html.mbt:62:9-62:14:
   | 
   | ///|
   | pub fn fragment(children : Array[Html]) -> Html {
62 |   @vdom.VNode::fragment(children.map(x => x.0))
   |         ^^^^^
   | }
   | 

<WORKDIR>/rabbita/html/html.mbt:882:9-882:14:
    |   push_style(style, attrs)
    |   push_class(class, attrs)
    |   push_id(id, attrs)
882 |   @vdom.VNode::link(attrs.to_props(), children, escape~)
    |         ^^^^^
    | }
    | 

<WORKDIR>/rabbita/internal/runtime/ambient.mbt:2:50-2:55:
  | ///|
2 | pub using @vdom {type Children, type Props, type VNode, type VDom}
  |                                                  ^^^^^
  | 
  | ///|

<WORKDIR>/rabbita/internal/runtime/ambient.mbt:14:46-14:51:
   | const RABBITA_TRANSCRIPT_ID = "__rabbita_transcript"
   | 
   | ///|
14 | type GraphBuilder = () -> @duplix.Node[@vdom.VNode]
   |                                              ^^^^^
   | 
   | ///|

<WORKDIR>/rabbita/internal/vdom/diff.mbt:180:23-180:28:
    | #cfg(target="js")
    | fn insert_children(
    |   node : @dom.Node,
180 |   children : Children[VNode],
    |                       ^^^^^
    |   scheduler : &Scheduler,
    |   captured_link_listener : @dom.Listener,

<WORKDIR>/rabbita/internal/vdom/diff.mbt:212:4-212:9:
    | 
    | ///|
    | #cfg(target="js")
212 | fn VNode::insert(
    |    ^^^^^
    |   self : Self,
    |   scheduler : &Scheduler,

<WORKDIR>/rabbita/internal/vdom/diff.mbt:275:36-275:41:
    | 
    | ///|
    | #cfg(target="js")
275 | fn INode::to_vnode(self : Self) -> VNode {
    |                                    ^^^^^
    |   match self {
    |     Elem(tag, mounted_props, children, namespace_uri~, _) =>

<WORKDIR>/rabbita/internal/vdom/diff.mbt:292:35-292:40:
    | 
    | ///|
    | #cfg(target="js")
292 | fn VDom::to_vnode(self : Self) -> VNode {
    |                                   ^^^^^
    |   self.inode.to_vnode()
    | }

<WORKDIR>/rabbita/internal/vdom/diff.mbt:321:41-321:46:
    | 
    | ///|
    | #cfg(target="js")
321 | pub fn VDom::update(self : Self, root : VNode, scheduler : &Scheduler) -> Unit {
    |                                         ^^^^^
    |   self.inode = diff_document(
    |     self.inode,

<WORKDIR>/rabbita/internal/vdom/diff.mbt:340:11-340:16:
    | ///|
    | #cfg(target="js")
    | pub fn VDom::initialize_with_hydration(
340 |   vnode : VNode,
    |           ^^^^^
    |   scheduler : &Scheduler,
    | ) -> VDom {

<WORKDIR>/rabbita/internal/vdom/diff.mbt:371:11-371:16:
    | ///|
    | #cfg(target="js")
    | pub fn VDom::initialize(
371 |   vnode : VNode,
    |           ^^^^^
    |   scheduler : &Scheduler,
    |   target_element_id? : String,

<WORKDIR>/rabbita/internal/vdom/diff.mbt:464:9-464:14:
    | #cfg(target="js")
    | fn diff_document(
    |   old : INode,
464 |   new : VNode,
    |         ^^^^^
    |   scheduler : &Scheduler,
    |   container? : @dom.Element,

<WORKDIR>/rabbita/internal/vdom/diff.mbt:545:9-545:14:
    | #cfg(target="js")
    | fn diff_node(
    |   old : INode,
545 |   new : VNode,
    |         ^^^^^
    |   scheduler : &Scheduler,
    |   captured_link_listener : @dom.Listener,

<WORKDIR>/rabbita/internal/vdom/diff.mbt:694:18-694:23:
    | #cfg(target="js")
    | fn diff_children(
    |   old : Children[INode],
694 |   new : Children[VNode],
    |                  ^^^^^
    |   scheduler : &Scheduler,
    |   captured_link_listener : @dom.Listener,

<WORKDIR>/rabbita/internal/vdom/hydrate.mbt:9:25-9:30:
  | /// identity-bearing attributes of `meta`, `link`, and `script` are also checked to
  | /// avoid claiming the wrong same-tag sibling while skipping externally injected nodes.
  | #cfg(target="js")
9 | fn node_matches(vnode : VNode, node : @dom.Node) -> Bool {
  |                         ^^^^^
  |   fn element_identity_matches(
  |     element : @dom.Element,

<WORKDIR>/rabbita/internal/vdom/hydrate.mbt:77:11-77:16:
   | /// Finds a DOM node that `vnode` can claim without crossing `boundary`.
   | #cfg(target="js")
   | fn find_hydratable(
77 |   vnode : VNode,
   |           ^^^^^
   |   current : @dom.Node?,
   |   boundary : @dom.Node?,

<WORKDIR>/rabbita/internal/vdom/hydrate.mbt:101:11-101:16:
    | ///|
    | #cfg(target="js")
    | fn recover_mismatch(
101 |   vnode : VNode,
    |           ^^^^^
    |   scheduler : &Scheduler,
    |   captured_link_listener : @dom.Listener,

<WORKDIR>/rabbita/internal/vdom/hydrate.mbt:143:23-143:28:
    | fn hydrate_existing_element(
    |   tag : String,
    |   props : Props,
143 |   children : Children[VNode],
    |                       ^^^^^
    |   namespace_uri : String?,
    |   element : @dom.Element,

<WORKDIR>/rabbita/internal/vdom/hydrate.mbt:179:20-179:25:
    | ///|
    | #cfg(target="js")
    | fn hydrate_fragment(
179 |   children : Array[VNode],
    |                    ^^^^^
    |   scheduler : &Scheduler,
    |   captured_link_listener : @dom.Listener,

<WORKDIR>/rabbita/internal/vdom/hydrate.mbt:261:11-261:16:
    | ///|
    | #cfg(target="js")
    | fn hydrate_node(
261 |   vnode : VNode,
    |           ^^^^^
    |   scheduler : &Scheduler,
    |   captured_link_listener : @dom.Listener,

<WORKDIR>/rabbita/internal/vdom/hydrate.mbt:331:23-331:28:
    | ///|
    | #cfg(target="js")
    | fn hydrate_children(
331 |   children : Children[VNode],
    |                       ^^^^^
    |   current : @dom.Node?,
    |   scheduler : &Scheduler,

<WORKDIR>/rabbita/internal/vdom/hydrate.mbt:385:11-385:16:
    | ///|
    | #cfg(target="js")
    | fn hydrate_root(
385 |   vnode : VNode,
    |           ^^^^^
    |   scheduler : &Scheduler,
    |   captured_link_listener : @dom.Listener,

<WORKDIR>/rabbita/internal/vdom/ssr.mbt:136:11-136:16:
    | ///|
    | fn vnode_to_string(
    |   buf : StringBuilder,
136 |   vnode : VNode,
    |           ^^^^^
    |   in_raw_text_element : Bool,
    | ) -> Unit {

<WORKDIR>/rabbita/internal/vdom/ssr.mbt:209:23-209:28:
    | ///|
    | fn children_to_string(
    |   buf : StringBuilder,
209 |   children : Children[VNode],
    |                       ^^^^^
    |   in_raw_text_element : Bool,
    | ) -> Unit {

<WORKDIR>/rabbita/internal/vdom/ssr.mbt:227:18-227:23:
    | 
    | ///|
    | pub fn server_side_render(
227 |   render : () -> VNode,
    |                  ^^^^^
    |   include_doctype~ : Bool = true,
    | ) -> String {

<WORKDIR>/rabbita/internal/vdom/ssr_wbtest.mbt:4:16-4:21:
  | ///|
  | test "SSR applies raw-text rules inside script and style elements" {
  |   let props = Props::new({}, {}, {}, {})
4 |   let script = VNode::elem(
  |                ^^^^^
  |     "script",
  |     props,

<WORKDIR>/rabbita/internal/vdom/ssr_wbtest.mbt:8:7-8:12:
  |     "script",
  |     props,
  |     Array([
8 |       VNode::text("const comparison = 'a < b && b > c';"),
  |       ^^^^^
  |       VNode::fragment([]),
  |     ]),

<WORKDIR>/rabbita/internal/vdom/ssr_wbtest.mbt:9:7-9:12:
  |     props,
  |     Array([
  |       VNode::text("const comparison = 'a < b && b > c';"),
9 |       VNode::fragment([]),
  |       ^^^^^
  |     ]),
  |   )

<WORKDIR>/rabbita/internal/vdom/ssr_wbtest.mbt:19:15-19:20:
   |     ),
   |   )
   | 
19 |   let style = VNode::elem(
   |               ^^^^^
   |     "style",
   |     props,

<WORKDIR>/rabbita/internal/vdom/ssr_wbtest.mbt:22:12-22:17:
   |   let style = VNode::elem(
   |     "style",
   |     props,
22 |     Array([VNode::text("a > b { content: '<&>'; }")]),
   |            ^^^^^
   |   )
   |   inspect(

<WORKDIR>/rabbita/internal/vdom/ssr_wbtest.mbt:34:13-34:18:
   | 
   | ///|
   | test "SSR keeps escaping text in normal elements" {
34 |   let div = VNode::elem(
   |             ^^^^^
   |     "div",
   |     Props::new({}, {}, {}, {}),

<WORKDIR>/rabbita/internal/vdom/ssr_wbtest.mbt:37:12-37:17:
   |   let div = VNode::elem(
   |     "div",
   |     Props::new({}, {}, {}, {}),
37 |     Array([VNode::text("a < b && b > c")]),
   |            ^^^^^
   |   )
   |   inspect(

<WORKDIR>/rabbita/internal/vdom/ssr_wbtest.mbt:53:15-53:20:
   |     "readOnly": Boolean(true),
   |     "noValidate": Boolean(false),
   |   }
53 |   let input = VNode::elem("input", Props::new({}, props, {}, {}), Array([]))
   |               ^^^^^
   |   inspect(
   |     server_side_render(() => input),

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:7:32-7:37:
  | ///|
  | #warnings("-unused_constructor")
  | pub enum VNode {
7 |   Elem(String, Props, Children[VNode], namespace_uri~ : String?)
  |                                ^^^^^
  |   Text(String)
  |   Frag(Array[VNode])

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:9:14-9:19:
  | pub enum VNode {
  |   Elem(String, Props, Children[VNode], namespace_uri~ : String?)
  |   Text(String)
9 |   Frag(Array[VNode])
  |              ^^^^^
  |   Thunk(Int32, () -> VNode)
  | }

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:10:22-10:27:
   |   Elem(String, Props, Children[VNode], namespace_uri~ : String?)
   |   Text(String)
   |   Frag(Array[VNode])
10 |   Thunk(Int32, () -> VNode)
   |                      ^^^^^
   | }
   | 

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:31:17-31:22:
   | }
   | 
   | ///|
31 | pub impl Eq for VNode with fn equal(a, b) {
   |                 ^^^^^
   |   physical_equal(a, b)
   | }

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:36:12-36:17:
   | }
   | 
   | ///|
36 | pub extend VNode with Eq::{equal, not_equal}
   |            ^^^^^
   | 
   | ///|

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:84:8-84:13:
   | }
   | 
   | ///|
84 | pub fn VNode::thunk(hash : Int32, f : () -> VNode) -> VNode {
   |        ^^^^^
   |   VNode::Thunk(hash, f)
   | }

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:84:45-84:50:
   | }
   | 
   | ///|
84 | pub fn VNode::thunk(hash : Int32, f : () -> VNode) -> VNode {
   |                                             ^^^^^
   |   VNode::Thunk(hash, f)
   | }

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:84:55-84:60:
   | }
   | 
   | ///|
84 | pub fn VNode::thunk(hash : Int32, f : () -> VNode) -> VNode {
   |                                                       ^^^^^
   |   VNode::Thunk(hash, f)
   | }

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:85:3-85:8:
   | 
   | ///|
   | pub fn VNode::thunk(hash : Int32, f : () -> VNode) -> VNode {
85 |   VNode::Thunk(hash, f)
   |   ^^^^^
   | }
   | 

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:89:8-89:13:
   | }
   | 
   | ///|
89 | pub fn VNode::elem(
   |        ^^^^^
   |   tag : String,
   |   props : Props,

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:92:23-92:28:
   | pub fn VNode::elem(
   |   tag : String,
   |   props : Props,
92 |   children : Children[VNode],
   |                       ^^^^^
   |   namespace_uri? : String,
   | ) -> VNode {

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:94:6-94:11:
   |   props : Props,
   |   children : Children[VNode],
   |   namespace_uri? : String,
94 | ) -> VNode {
   |      ^^^^^
   |   Elem(tag, props, children, namespace_uri~)
   | }

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:99:8-99:13:
   | }
   | 
   | ///|
99 | pub fn VNode::text(s : String) -> VNode {
   |        ^^^^^
   |   Text(s)
   | }

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:99:35-99:40:
   | }
   | 
   | ///|
99 | pub fn VNode::text(s : String) -> VNode {
   |                                   ^^^^^
   |   Text(s)
   | }

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:104:8-104:13:
    | }
    | 
    | ///|
104 | pub fn VNode::link(
    |        ^^^^^
    |   props : Props,
    |   children : Children[VNode],

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:106:23-106:28:
    | ///|
    | pub fn VNode::link(
    |   props : Props,
106 |   children : Children[VNode],
    |                       ^^^^^
    |   escape~ : Bool = false,
    | ) -> VNode {

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:108:6-108:11:
    |   props : Props,
    |   children : Children[VNode],
    |   escape~ : Bool = false,
108 | ) -> VNode {
    |      ^^^^^
    |   let tag = if escape { "a" } else { CAPTURED_LINK_TAG }
    |   VNode::elem(tag, props, children)

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:110:3-110:8:
    |   escape~ : Bool = false,
    | ) -> VNode {
    |   let tag = if escape { "a" } else { CAPTURED_LINK_TAG }
110 |   VNode::elem(tag, props, children)
    |   ^^^^^
    | }
    | 

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:114:8-114:13:
    | }
    | 
    | ///|
114 | pub fn VNode::fragment(childs : Array[VNode]) -> VNode {
    |        ^^^^^
    |   Frag(childs)
    | }

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:114:39-114:44:
    | }
    | 
    | ///|
114 | pub fn VNode::fragment(childs : Array[VNode]) -> VNode {
    |                                       ^^^^^
    |   Frag(childs)
    | }

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:114:50-114:55:
    | }
    | 
    | ///|
114 | pub fn VNode::fragment(childs : Array[VNode]) -> VNode {
    |                                                  ^^^^^
    |   Frag(childs)
    | }

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:119:8-119:13:
    | }
    | 
    | ///|
119 | pub fn VNode::document(props : Props, head : VNode, body : VNode) -> VNode {
    |        ^^^^^
    |   Elem("html", props, Array([head, body]), namespace_uri=None)
    | }

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:119:46-119:51:
    | }
    | 
    | ///|
119 | pub fn VNode::document(props : Props, head : VNode, body : VNode) -> VNode {
    |                                              ^^^^^
    |   Elem("html", props, Array([head, body]), namespace_uri=None)
    | }

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:119:60-119:65:
    | }
    | 
    | ///|
119 | pub fn VNode::document(props : Props, head : VNode, body : VNode) -> VNode {
    |                                                            ^^^^^
    |   Elem("html", props, Array([head, body]), namespace_uri=None)
    | }

<WORKDIR>/rabbita/internal/vdom/vdom.mbt:119:70-119:75:
    | }
    | 
    | ///|
119 | pub fn VNode::document(props : Props, head : VNode, body : VNode) -> VNode {
    |                                                                      ^^^^^
    |   Elem("html", props, Array([head, body]), namespace_uri=None)
    | }

<WORKDIR>/rabbita/internal/vdom/vdom_relocation_wbtest.mbt:96:22-96:27:
   |       ("second", INode::Text("second", second)),
   |     ]),
   |   )
96 |   let new : Children[VNode] = Map(
   |                      ^^^^^
   |     Map::from_array([
   |       ("first", VNode::text("first")),

<WORKDIR>/rabbita/internal/vdom/vdom_relocation_wbtest.mbt:98:17-98:22:
   |   )
   |   let new : Children[VNode] = Map(
   |     Map::from_array([
98 |       ("first", VNode::text("first")),
   |                 ^^^^^
   |       ("second", VNode::text("second")),
   |     ]),

<WORKDIR>/rabbita/internal/vdom/vdom_relocation_wbtest.mbt:99:18-99:23:
   |   let new : Children[VNode] = Map(
   |     Map::from_array([
   |       ("first", VNode::text("first")),
99 |       ("second", VNode::text("second")),
   |                  ^^^^^
   |     ]),
   |   )

<WORKDIR>/rabbita/svg/svg.mbt:3:27-3:32:
  | ///|
  | #alias(T)
3 | pub(all) struct Svg(@vdom.VNode)
  |                           ^^^^^
  | 
  | ///|

<WORKDIR>/rabbita/svg/svg.mbt:6:49-6:54:
  | pub(all) struct Svg(@vdom.VNode)
  | 
  | ///|
6 | pub fn Svg::to_virtual_dom(self : Svg) -> @vdom.VNode {
  |                                                 ^^^^^
  |   self.0
  | }

<WORKDIR>/rabbita/svg/svg.mbt:16:37-16:42:
   | }
   | 
   | ///|
16 | pub fn Svg::from_vnode(vdom : @vdom.VNode) -> Svg {
   |                                     ^^^^^
   |   Svg(vdom)
   | }

<WORKDIR>/rabbita/svg/svg.mbt:27:21-27:26:
   |   children : Array[Svg],
   |   ns~ : String = @dom.namespace_svg,
   | ) -> Svg {
27 |   let vnode = @vdom.VNode::elem(
   |                     ^^^^^
   |     tag,
   |     attrs.to_props(),

<WORKDIR>/rabbita/svg/svg.mbt:46:13-46:18:
   | 
   | ///|
   | pub fn text(value : String) -> Svg {
46 |   Svg(@vdom.VNode::text(value))
   |             ^^^^^
   | }
   | 
"" (escaped)
```
