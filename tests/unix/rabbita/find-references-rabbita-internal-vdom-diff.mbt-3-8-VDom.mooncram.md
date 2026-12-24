# rabbita find-references VDom rabbita/internal/vdom/diff.mbt:3:8

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' find-references 'VDom' --loc 'rabbita/internal/vdom/diff.mbt:3:8'
Found 13 references for symbol 'VDom':
<WORKDIR>/rabbita/internal/runtime/ambient.mbt:2:62-2:66:
  | ///|
2 | pub using @vdom {type Children, type Props, type VNode, type VDom}
  |                                                              ^^^^
  | 
  | ///|

<WORKDIR>/rabbita/internal/runtime/host_browser.mbt:17:24-17:28:
   |   mut graph_output : @duplix.Node[VNode]?
   |   mut drain_scheduled : Bool
   |   mut paint_scheduled : Bool
17 |   mut document : @vdom.VDom?
   |                        ^^^^
   |   /// The view the document was last diffed against. The graph returns this
   |   /// same value until a store it reads changes; `None` until the first

<WORKDIR>/rabbita/internal/runtime/host_browser.mbt:56:11-56:15:
   |   Scheduler::queue_command(host, cmd)
   |   let root = ambient_host.protect(host, () => output.read())
   |   host.document = Some(
56 |     @vdom.VDom::initialize(root, host, target_element_id?=element_id),
   |           ^^^^
   |   )
   |   host.rendered = Some(root)

<WORKDIR>/rabbita/internal/runtime/host_hydration.mbt:60:20-60:24:
   |     }
   |   }
   | 
60 |   let vdom = @vdom.VDom::initialize_with_hydration(vnode, host)
   |                    ^^^^
   |   host.browser.document = Some(vdom)
   |   host.browser.drain_scheduled = false

<WORKDIR>/rabbita/internal/vdom/diff.mbt:292:4-292:8:
    | 
    | ///|
    | #cfg(target="js")
292 | fn VDom::to_vnode(self : Self) -> VNode {
    |    ^^^^
    |   self.inode.to_vnode()
    | }

<WORKDIR>/rabbita/internal/vdom/diff.mbt:303:8-303:12:
    | }
    | 
    | ///|
303 | pub fn VDom::to_string(self : Self) -> String {
    |        ^^^^
    |   server_side_render(() => self.to_vnode())
    | }

<WORKDIR>/rabbita/internal/vdom/diff.mbt:321:8-321:12:
    | 
    | ///|
    | #cfg(target="js")
321 | pub fn VDom::update(self : Self, root : VNode, scheduler : &Scheduler) -> Unit {
    |        ^^^^
    |   self.inode = diff_document(
    |     self.inode,

<WORKDIR>/rabbita/internal/vdom/diff.mbt:339:8-339:12:
    | 
    | ///|
    | #cfg(target="js")
339 | pub fn VDom::initialize_with_hydration(
    |        ^^^^
    |   vnode : VNode,
    |   scheduler : &Scheduler,

<WORKDIR>/rabbita/internal/vdom/diff.mbt:342:6-342:10:
    | pub fn VDom::initialize_with_hydration(
    |   vnode : VNode,
    |   scheduler : &Scheduler,
342 | ) -> VDom {
    |      ^^^^
    |   let captured_link_listener = new_captured_link_listener(scheduler)
    |   let inode = hydrate_root(vnode, scheduler, captured_link_listener)

<WORKDIR>/rabbita/internal/vdom/diff.mbt:370:8-370:12:
    | 
    | ///|
    | #cfg(target="js")
370 | pub fn VDom::initialize(
    |        ^^^^
    |   vnode : VNode,
    |   scheduler : &Scheduler,

<WORKDIR>/rabbita/internal/vdom/diff.mbt:374:6-374:10:
    |   vnode : VNode,
    |   scheduler : &Scheduler,
    |   target_element_id? : String,
374 | ) -> VDom {
    |      ^^^^
    |   let captured_link_listener = new_captured_link_listener(scheduler)
    |   match (target_element_id, vnode) {

<WORKDIR>/rabbita/internal/vdom/diff.mbt:387:7-387:11:
    |         container.as_node(),
    |         null(),
    |       )
387 |       VDom::{ target_element: Some(container), inode, captured_link_listener, }
    |       ^^^^
    |     }
    |     (

<WORKDIR>/rabbita/internal/vdom/diff.mbt:441:7-441:11:
    |         html,
    |         namespace_uri=None,
    |       )
441 |       VDom::{ target_element: None, inode, captured_link_listener, }
    |       ^^^^
    |     }
    |     // VDom root invariant: the root must be either a `(Some(id), _)` or a 
"" (escaped)
```
