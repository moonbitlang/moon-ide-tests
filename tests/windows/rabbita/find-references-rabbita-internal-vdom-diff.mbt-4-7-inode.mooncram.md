# rabbita find-references inode rabbita\internal\vdom\diff.mbt:4:7

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' find-references 'inode' --loc 'rabbita\internal\vdom\diff.mbt:4:7'
Found 6 references for symbol 'inode':
<WORKDIR>/rabbita\internal\vdom\diff.mbt:293:8-293:13:
    | ///|
    | #cfg(target="js")
    | fn VDom::to_vnode(self : Self) -> VNode {
293 |   self.inode.to_vnode()
    |        ^^^^^
    | }
    | 

<WORKDIR>/rabbita\internal\vdom\diff.mbt:322:8-322:13:
    | ///|
    | #cfg(target="js")
    | pub fn VDom::update(self : Self, root : VNode, scheduler : &Scheduler) -> Unit {
322 |   self.inode = diff_document(
    |        ^^^^^
    |     self.inode,
    |     root,

<WORKDIR>/rabbita\internal\vdom\diff.mbt:323:10-323:15:
    | #cfg(target="js")
    | pub fn VDom::update(self : Self, root : VNode, scheduler : &Scheduler) -> Unit {
    |   self.inode = diff_document(
323 |     self.inode,
    |          ^^^^^
    |     root,
    |     scheduler,

<WORKDIR>/rabbita\internal\vdom\diff.mbt:345:5-345:10:
    | ) -> VDom {
    |   let captured_link_listener = new_captured_link_listener(scheduler)
    |   let inode = hydrate_root(vnode, scheduler, captured_link_listener)
345 |   { inode, captured_link_listener, target_element: None, }
    |     ^^^^^
    | }
    | 

<WORKDIR>/rabbita\internal\vdom\diff.mbt:387:48-387:53:
    |         container.as_node(),
    |         null(),
    |       )
387 |       VDom::{ target_element: Some(container), inode, captured_link_listener, }
    |                                                ^^^^^
    |     }
    |     (

<WORKDIR>/rabbita\internal\vdom\diff.mbt:441:37-441:42:
    |         html,
    |         namespace_uri=None,
    |       )
441 |       VDom::{ target_element: None, inode, captured_link_listener, }
    |                                     ^^^^^
    |     }
    |     // VDom root invariant: the root must be either a `(Some(id), _)` or a 
"" (escaped)
```
