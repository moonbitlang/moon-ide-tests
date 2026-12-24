# rabbita find-references Scheduler rabbita\internal\vdom\vdom.mbt:2:19

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' find-references 'Scheduler' --loc 'rabbita\internal\vdom\vdom.mbt:2:19'
Found 21 references for symbol 'Scheduler':
<WORKDIR>/rabbita\internal\vdom\diff.mbt:19:41-19:50:
   | #cfg(target="js")
   | priv struct IProps {
   |   props : Props
19 |   slots : Map[String, Ref[(@dom.Event, &Scheduler) -> Unit]]
   |                                         ^^^^^^^^^
   | }
   | 

<WORKDIR>/rabbita\internal\vdom\diff.mbt:126:16-126:25:
    |   element : @dom.Element,
    |   tag : String,
    |   props : Props,
126 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    |   captured_link_listener : @dom.Listener,
    | ) -> IProps {

<WORKDIR>/rabbita\internal\vdom\diff.mbt:130:45-130:54:
    |   captured_link_listener : @dom.Listener,
    | ) -> IProps {
    |   let { handlers, attrs, props: properties, styles, } = props
130 |   let slots : Map[String, Ref[(@dom.Event, &Scheduler) -> Unit]] = Map([])
    |                                             ^^^^^^^^^
    |   for event, handler in handlers {
    |     let slot = Ref(handler)

<WORKDIR>/rabbita\internal\vdom\diff.mbt:181:16-181:25:
    | fn insert_children(
    |   node : @dom.Node,
    |   children : Children[VNode],
181 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    |   captured_link_listener : @dom.Listener,
    | ) -> Children[INode] {

<WORKDIR>/rabbita\internal\vdom\diff.mbt:214:16-214:25:
    | #cfg(target="js")
    | fn VNode::insert(
    |   self : Self,
214 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    |   captured_link_listener : @dom.Listener,
    |   parent : @dom.Node,

<WORKDIR>/rabbita\internal\vdom\diff.mbt:321:61-321:70:
    | 
    | ///|
    | #cfg(target="js")
321 | pub fn VDom::update(self : Self, root : VNode, scheduler : &Scheduler) -> Unit {
    |                                                             ^^^^^^^^^
    |   self.inode = diff_document(
    |     self.inode,

<WORKDIR>/rabbita\internal\vdom\diff.mbt:341:16-341:25:
    | #cfg(target="js")
    | pub fn VDom::initialize_with_hydration(
    |   vnode : VNode,
341 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    | ) -> VDom {
    |   let captured_link_listener = new_captured_link_listener(scheduler)

<WORKDIR>/rabbita\internal\vdom\diff.mbt:350:44-350:53:
    | 
    | ///|
    | #cfg(target="js")
350 | fn new_captured_link_listener(scheduler : &Scheduler) -> @dom.Listener {
    |                                            ^^^^^^^^^
    |   event => {
    |     dom_events.val += 1

<WORKDIR>/rabbita\internal\vdom\diff.mbt:372:16-372:25:
    | #cfg(target="js")
    | pub fn VDom::initialize(
    |   vnode : VNode,
372 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    |   target_element_id? : String,
    | ) -> VDom {

<WORKDIR>/rabbita\internal\vdom\diff.mbt:465:16-465:25:
    | fn diff_document(
    |   old : INode,
    |   new : VNode,
465 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    |   container? : @dom.Element,
    |   captured_link_listener~ : @dom.Listener,

<WORKDIR>/rabbita\internal\vdom\diff.mbt:546:16-546:25:
    | fn diff_node(
    |   old : INode,
    |   new : VNode,
546 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    |   captured_link_listener : @dom.Listener,
    |   parent : @dom.Node,

<WORKDIR>/rabbita\internal\vdom\diff.mbt:612:16-612:25:
    | fn diff_props(
    |   old : IProps,
    |   new : Props,
612 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    |   parent : @dom.Element,
    | ) -> IProps {

<WORKDIR>/rabbita\internal\vdom\diff.mbt:695:16-695:25:
    | fn diff_children(
    |   old : Children[INode],
    |   new : Children[VNode],
695 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    |   captured_link_listener : @dom.Listener,
    |   parent : @dom.Node,

<WORKDIR>/rabbita\internal\vdom\hydrate.mbt:102:16-102:25:
    | #cfg(target="js")
    | fn recover_mismatch(
    |   vnode : VNode,
102 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    |   captured_link_listener : @dom.Listener,
    |   parent : @dom.Node,

<WORKDIR>/rabbita\internal\vdom\hydrate.mbt:146:16-146:25:
    |   children : Children[VNode],
    |   namespace_uri : String?,
    |   element : @dom.Element,
146 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    |   captured_link_listener : @dom.Listener,
    |   allow_skip_children~ : Bool,

<WORKDIR>/rabbita\internal\vdom\hydrate.mbt:180:16-180:25:
    | #cfg(target="js")
    | fn hydrate_fragment(
    |   children : Array[VNode],
180 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    |   captured_link_listener : @dom.Listener,
    |   parent : @dom.Node,

<WORKDIR>/rabbita\internal\vdom\hydrate.mbt:262:16-262:25:
    | #cfg(target="js")
    | fn hydrate_node(
    |   vnode : VNode,
262 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    |   captured_link_listener : @dom.Listener,
    |   parent : @dom.Node,

<WORKDIR>/rabbita\internal\vdom\hydrate.mbt:333:16-333:25:
    | fn hydrate_children(
    |   children : Children[VNode],
    |   current : @dom.Node?,
333 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    |   captured_link_listener : @dom.Listener,
    |   parent : @dom.Node,

<WORKDIR>/rabbita\internal\vdom\hydrate.mbt:386:16-386:25:
    | #cfg(target="js")
    | fn hydrate_root(
    |   vnode : VNode,
386 |   scheduler : &Scheduler,
    |                ^^^^^^^^^
    |   captured_link_listener : @dom.Listener,
    | ) -> INode {

<WORKDIR>/rabbita\internal\vdom\vdom.mbt:140:35-140:44:
    | 
    | ///|
    | pub struct Props {
140 |   handlers : Map[String, (Event, &Scheduler) -> Unit]
    |                                   ^^^^^^^^^
    |   attrs : Map[String, String]
    |   props : Map[String, @variant.Variant]

<WORKDIR>/rabbita\internal\vdom\vdom.mbt:151:35-151:44:
    |   attrs : Map[String, String],
    |   props : Map[String, @variant.Variant],
    |   styles : Map[String, String],
151 |   handlers : Map[String, (Event, &Scheduler) -> Unit],
    |                                   ^^^^^^^^^
    | ) -> Props {
    |   { handlers, attrs, styles, props, }
"" (escaped)
```
