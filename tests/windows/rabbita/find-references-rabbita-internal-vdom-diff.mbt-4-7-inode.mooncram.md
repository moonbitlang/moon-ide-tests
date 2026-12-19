# rabbita find-references inode rabbita\internal\vdom\diff.mbt:4:7

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' find-references 'inode' --loc 'rabbita\internal\vdom\diff.mbt:4:7'
Found 6 references for symbol 'inode':
<WORKDIR>/rabbita\internal\vdom\diff.mbt:290:8-290:13:
    | ///|
    | #cfg(target="js")
    | fn VDom::to_vnode(self : Self) -> VNode {
290 |   self.inode.to_vnode()
    |        ^^^^^
    | }
    | 

<WORKDIR>/rabbita\internal\vdom\diff.mbt:319:8-319:13:
    | ///|
    | #cfg(target="js")
    | pub fn VDom::update(self : Self, root : VNode, scheduler : &Scheduler) -> Unit {
319 |   self.inode = diff_document(
    |        ^^^^^
    |     self.inode,
    |     root,

<WORKDIR>/rabbita\internal\vdom\diff.mbt:320:10-320:15:
    | #cfg(target="js")
    | pub fn VDom::update(self : Self, root : VNode, scheduler : &Scheduler) -> Unit {
    |   self.inode = diff_document(
320 |     self.inode,
    |          ^^^^^
    |     root,
    |     scheduler,

<WORKDIR>/rabbita\internal\vdom\diff.mbt:342:5-342:10:
    | ) -> VDom {
    |   let captured_link_listener = new_captured_link_listener(scheduler)
    |   let inode = hydrate_root(vnode, scheduler, captured_link_listener)
342 |   { inode, captured_link_listener, target_element: None, }
    |     ^^^^^
    | }
    | 

<WORKDIR>/rabbita\internal\vdom\diff.mbt:383:48-383:53:
    |         container.as_node(),
    |         null(),
    |       )
383 |       VDom::{ target_element: Some(container), inode, captured_link_listener, }
    |                                                ^^^^^
    |     }
    |     (

<WORKDIR>/rabbita\internal\vdom\diff.mbt:437:37-437:42:
    |         html,
    |         namespace_uri=None,
    |       )
437 |       VDom::{ target_element: None, inode, captured_link_listener, }
    |                                     ^^^^^
    |     }
    |     // VDom root invariant: the root must be either a `(Some(id), _)` or a 
"" (escaped)
```
