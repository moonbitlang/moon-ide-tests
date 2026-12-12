# rabbita find-references Path warren/path/sourcetree_path.mbt:2:20

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' find-references 'Path' --loc 'warren/path/sourcetree_path.mbt:2:20'
Found 3 references for symbol 'Path':
<WORKDIR>/rabbita/server/server.mbt:33:17-33:21:
   | pub async fn Server::Server(
   |   api~ : @moonback.Module,
   |   port~ : UInt16,
33 |   dist? : @path.Path,
   |                 ^^^^
   |   assets? : Map[String, Bytes],
   |   component? : () -> Val[Html],

<WORKDIR>/rabbita/server/server.mbt:184:26-184:30:
    |     )
    |     return
    |   }
184 |   let index_path = @path.Path(dir).join("index.html")
    |                          ^^^^
    |   let index_path = "\{index_path}"
    |   guard @fs.exists(index_path) else {

<WORKDIR>/warren/path/sourcetree_path.mbt:2:20-2:24:
  | ///|
2 | pub type Path = @p.Path
  |                    ^^^^
  | 
  | ///|
"" (escaped)
```
