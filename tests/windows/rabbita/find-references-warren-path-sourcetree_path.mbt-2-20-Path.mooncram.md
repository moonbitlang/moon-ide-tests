# rabbita find-references Path warren\path\sourcetree_path.mbt:2:20

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' find-references 'Path' --loc 'warren\path\sourcetree_path.mbt:2:20'
Found 7 references for symbol 'Path':
<WORKDIR>/.mooncakes\moonbit-community\bundle\write.mbt:11:29-11:33:
   | // Enumerate before creating the output, which may itself lie under root.
   | async fn directory_source(root : String) -> Source {
   |   let files = []
11 |   async fn walk(dir : @path.Path, prefix : String) -> Unit {
   |                             ^^^^
   |     for name in @fs.readdir(dir.to_string(), include_hidden=true) {
   |       let path = dir.join(@path.Path(name))

<WORKDIR>/.mooncakes\moonbit-community\bundle\write.mbt:13:33-13:37:
   |   let files = []
   |   async fn walk(dir : @path.Path, prefix : String) -> Unit {
   |     for name in @fs.readdir(dir.to_string(), include_hidden=true) {
13 |       let path = dir.join(@path.Path(name))
   |                                 ^^^^
   |       let key = prefix + name
   |       match @fs.kind(path.to_string(), follow_symlink=false) {

<WORKDIR>/.mooncakes\moonbit-community\bundle\write.mbt:24:32-24:36:
   |   }
   |   // A trailing separator or /. forces POSIX to follow the final link even
   |   // with lstat. Keep internal .. components intact until the OS resolves them.
24 |   let input = for path = @path.Path(root) {
   |                                ^^^^
   |     let name = path.basename()
   |     let raw = path.to_string()

<WORKDIR>/.mooncakes\moonbit-community\bundle\write.mbt:41:14-41:18:
   |   guard @fs.kind(input, follow_symlink=false) is Directory else {
   |     fail("Expected a directory: \{root}")
   |   }
41 |   walk(@path.Path(@fs.realpath(input)), "")
   |              ^^^^
   |   files.sort_by((a, b) => a.0.lexical_compare(b.0))
   |   Files(files)

<WORKDIR>/rabbita\server\server.mbt:33:17-33:21:
   | pub async fn Server::Server(
   |   api~ : @moonback.Module,
   |   port~ : UInt16,
33 |   dist? : @path.Path,
   |                 ^^^^
   |   assets? : async (String) -> Bytes?,
   |   component? : () -> Val[Html],

<WORKDIR>/rabbita\server\server.mbt:184:26-184:30:
    |     )
    |     return
    |   }
184 |   let index_path = @path.Path(dir).join("index.html")
    |                          ^^^^
    |   let index_path = "\{index_path}"
    |   guard @fs.exists(index_path) else {

<WORKDIR>/warren\path\sourcetree_path.mbt:2:20-2:24:
  | ///|
2 | pub type Path = @p.Path
  |                    ^^^^
  | 
  | ///|
"" (escaped)
```
