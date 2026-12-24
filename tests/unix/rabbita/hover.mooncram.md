# rabbita hover

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'Html' --loc 'e2e/apps/rui/fixture/fixture.mbt:2:22'
///|
using @rabbita {type Html, type Val}
                     ^^^^
                     ```moonbit
                     #alias(T)
                     #derive(Eq)
                     struct @html.Html(@moonbit-community/rabbita/internal/vdom.VNode)
                     ```
                     ---
                     
                      An HTML value produced by the constructors in this package.

///|
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'Val' --loc 'e2e/apps/rui/fixture/fixture.mbt:2:33'
///|
using @rabbita {type Html, type Val}
                                ^^^
                                ```moonbit
                                type @rabbita.Val[A]
                                ```
                                ---
                                
                                 A lazily evaluated value in Rabbita's incremental graph.
                                
                                 Derived values are recomputed on demand after one of their dependencies
                                 changes.

///|
```

````mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'fixture_scroll_items' --loc 'e2e/apps/rui/message-scroller/message_scroller.mbt:2:4'
///|
fn fixture_scroll_items(prefix : String) -> Array[Html] {
   ^^^^^^^^^^^^^^^^^^^^
   ```moonbit
   fn fixture_scroll_items(prefix : String) -> Array[@html.Html]
   ```
  let items : Array[Html] = []
  for index in 1..<=18 {
````

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'prefix' --loc 'e2e/apps/rui/message-scroller/message_scroller.mbt:2:25'
///|
fn fixture_scroll_items(prefix : String) -> Array[Html] {
                        ^^^^^^
                        ```moonbit
                        String
                        ```
  let items : Array[Html] = []
  for index in 1..<=18 {
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'Html' --loc 'e2e/apps/rui/toast/main.mbt:2:22'
///|
using @rabbita {type Html, type Val}
                     ^^^^
                     ```moonbit
                     #alias(T)
                     #derive(Eq)
                     struct @html.Html(@moonbit-community/rabbita/internal/vdom.VNode)
                     ```
                     ---
                     
                      An HTML value produced by the constructors in this package.

///|
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'Val' --loc 'e2e/apps/rui/toast/main.mbt:2:33'
///|
using @rabbita {type Html, type Val}
                                ^^^
                                ```moonbit
                                type @rabbita.Val[A]
                                ```
                                ---
                                
                                 A lazily evaluated value in Rabbita's incremental graph.
                                
                                 Derived values are recomputed on demand after one of their dependencies
                                 changes.

///|
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'Item' --loc 'rabbita/clipboard/clipboard.mbt:2:15'
///|
pub(all) enum Item {
              ^^^^
              ```moonbit
              enum Item {
                Text(String)
              }
              ```
  Text(String)
}
```

````mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'Text' --loc 'rabbita/clipboard/clipboard.mbt:3:3'
///|
pub(all) enum Item {
  Text(String)
  ^^^^
  ```moonbit
  (String) -> Item
  ```
}
"" (escaped)
````

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'host' --loc 'rabbita/internal/runtime/host_ssr_wbtest.mbt:4:7' --target native
///|
#cfg(not(target="js"))
async test "SSR base URI combines the base and request path without reading base tags" {
  let host = SSRHost(
      ^^^^
      ```moonbit
      SSRHost
      ```
    base_uri="https://example.test/site/",
    path="/uml/index.html?lang=en",
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'SSRHost' --loc 'rabbita/internal/runtime/host_ssr_wbtest.mbt:4:14' --target native
///|
#cfg(not(target="js"))
async test "SSR base URI combines the base and request path without reading base tags" {
  let host = SSRHost(
             ^^^^^^^
             ```moonbit
             async fn SSRHost::SSRHost(base_uri~ : String, path~ : String, builder : () -> @duplix.Node[@vdom.VNode]) -> SSRHost
             ```
    base_uri="https://example.test/site/",
    path="/uml/index.html?lang=en",
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'VDom' --loc 'rabbita/internal/vdom/diff.mbt:3:8'
///|
#cfg(target="js")
struct VDom {
       ^^^^
       ```moonbit
       struct VDom {
         mut inode: INode
         target_element: @dom.Element?
         captured_link_listener: (@dom.Event) -> Unit
       }
       ```
  mut inode : INode
  target_element : @dom.Element?
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'inode' --loc 'rabbita/internal/vdom/diff.mbt:4:7'
///|
#cfg(target="js")
struct VDom {
  mut inode : INode
      ^^^^^
      ```moonbit
      INode
      ```
  target_element : @dom.Element?
  captured_link_listener : @dom.Listener
```

Known IDE limitation: hover on the trait imported by using reports no information; its declaration hover and imported-name peek-def work.

<!-- known-ide-limitation: using-trait-hover -->
```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'Scheduler' --loc 'rabbita/internal/vdom/vdom.mbt:2:19'
///|
using @cmd {trait Scheduler}
                  ^^^^^^^^^
                  ```moonbit
                  trait @cmd.Scheduler : @cmd.Context {
                    fn add(Self, @cmd.Cmd) -> Unit = _
                    #internal(experimental, "This API is unstable and may change in the future.")
                    fn queue_command(Self, @cmd.Cmd) -> Unit
                    #internal(experimental, "This API is unstable and may change in the future.")
                    fn set_url_changed_injector(Self, @cmd.Injector[String]) -> Unit
                    #internal(experimental, "This API is unstable and may change in the future.")
                    fn set_url_request_injector(Self, @cmd.Injector[String]) -> Unit
                  }
                  ```

///|
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'VNode' --loc 'rabbita/internal/vdom/vdom.mbt:6:10'
///|
#warnings("-unused_constructor")
pub enum VNode {
         ^^^^^
         ```moonbit
         #warnings("-unused_constructor")
         enum VNode {
           Elem(String, Props, Children[VNode], namespace_uri~ : String?)
           Text(String)
           Frag(Array[VNode])
           Thunk(Int, () -> VNode)
         }
         ```
  Elem(String, Props, Children[VNode], namespace_uri~ : String?)
  Text(String)
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'SheetSide' --loc 'rui/sheet.mbt:4:15'
///|
/// Edge from which a [`sheet`] enters the viewport.
#derive(Debug, Eq)
pub(all) enum SheetSide {
              ^^^^^^^^^
              ```moonbit
              #derive(@moonbitlang/core/debug.Debug, Eq)
              enum SheetSide {
                SheetTop
                SheetRight
                SheetBottom
                SheetLeft
              }
              ```
              ---
              
               Edge from which a [`sheet`] enters the viewport.
  SheetTop
  SheetRight
```

````mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'SheetTop' --loc 'rui/sheet.mbt:5:3'
/// Edge from which a [`sheet`] enters the viewport.
#derive(Debug, Eq)
pub(all) enum SheetSide {
  SheetTop
  ^^^^^^^^
  ```moonbit
  SheetSide
  ```
  SheetRight
  SheetBottom
````

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'Path' --loc 'warren/path/sourcetree_path.mbt:2:20'
///|
pub type Path = @p.Path
                ^^^^^^^
                ```moonbit
                #derive(Eq, @debug.Debug)
                struct @p.Path(String)
                ```
                ---
                
                 A string wrapper providing path operations.
                
                 Equality compares the underlying strings exactly, including case and
                 separators. It does not normalize paths or determine whether they refer to
                 the same filesystem entry.

///|
```

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' hover 'SourcePath' --loc 'warren/path/sourcetree_path.mbt:6:8'
///|
#derive(Eq, Compare, Hash)
struct SourcePath(String)
       ^^^^^^^^^^
       ```moonbit
       #derive(Eq, Compare, Hash)
       struct SourcePath(String)
       ```

///|
```
