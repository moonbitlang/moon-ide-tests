# core rename Test test/types.mbt:17:8

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' rename 'Test' 'TestRenamed' --loc 'test/types.mbt:17:8'
*** Begin Patch
*** Update File: <WORKDIR>/diff/diff_html_test.mbt
@@
 }
 
 ///|
-test "real-world HTML diff page" (t : @test.Test) {
+test "real-world HTML diff page" (t : @test.TestRenamed) {
   // Example 0: verbatim git history — diff/extends.mbt across the API
   // redesign (commit 25334bf6 -> current main), fetched with `git show`.
   let extends_old =
*** Update File: <WORKDIR>/diff/diff_test.mbt
@@
 }
 
 ///|
-test "third-party HTML renderer over the public Hunk API" (t : @test.Test) {
+test "third-party HTML renderer over the public Hunk API" (t : @test.TestRenamed) {
   // File-based snapshot: the result is a real page at
   // diff/__snapshot__/hunk.html - open it in a browser.
   let old = ["let x = 1", "if a < b {", "  go()", "}"][:]
*** Update File: <WORKDIR>/diff/diff_word_test.mbt
@@
 }
 
 ///|
-test "intraline word diff as a styled HTML page" (t : @test.Test) {
+test "intraline word diff as a styled HTML page" (t : @test.TestRenamed) {
   // File-based snapshot: open diff/__snapshot__/word_diff.html in a browser.
   let old = [
       "fn total(items : Array[Item]) -> Int {", "  let mut sum = 0", "  for item in items {",
*** Update File: <WORKDIR>/test/README.mbt.md
@@
 ```mbt check
 ///|
 test "test output" {
-  let t = @test.Test("Example Test")
+  let t = @test.TestRenamed("Example Test")
 
   // Write output to test buffer
   t.write("Testing basic functionality: ")
@@
 ```mbt check
 ///|
 test "snapshot testing" {
-  let t = @test.Test("Snapshot Test")
+  let t = @test.TestRenamed("Snapshot Test")
 
   // Generate some output
   t.writeln("Current timestamp: 2024-01-01")
*** Update File: <WORKDIR>/test/extends.mbt
@@
 ///|
 #deprecated("Use `Debug::to_repr` instead", skip_current_package=true)
 #doc(hidden)
-pub extend Test with @debug.Debug::{to_repr}
+pub extend TestRenamed with @debug.Debug::{to_repr}
*** Update File: <WORKDIR>/test/test.mbt
@@
 /// Write data to snapshot buffer, use `snapshot` to output.
 /// 
 /// See also `@test.Test::writeln`
-pub fn Test::write(self : Test, obj : &Show) -> Unit {
+pub fn TestRenamed::write(self : TestRenamed, obj : &Show) -> Unit {
   self.buffer <+ "\{obj}"
 }
 
@@
 /// Write data to snapshot buffer and newline, use `snapshot` to output.
 /// 
 /// See also `@test.Test::write`
-pub fn Test::writeln(self : Test, obj : &Show) -> Unit {
+pub fn TestRenamed::writeln(self : TestRenamed, obj : &Show) -> Unit {
   self.write(obj)
   self.buffer.write_char('\n')
 }
@@
 /// 
 /// ```mbt check
 /// test {
-///   let t = @test.Test("test.txt")
+///   let t = @test.TestRenamed("test.txt")
 ///   t.writeln("hello")
 ///   t.snapshot(filename="test.txt") // actual test block end
 /// }
@@
 ///
 /// Currently it can only be used once and should be used as the last step.
 #callsite(autofill(args_loc, loc))
-pub fn Test::snapshot(
+pub fn TestRenamed::snapshot(
-  self : Test,
+  self : TestRenamed,
   filename~ : String,
   loc~ : SourceLoc,
   args_loc~ : ArgsLoc,
@@
 
 ///|
 /// Return the name of the test.
-pub fn Test::name(self : Self) -> String {
+pub fn TestRenamed::name(self : Self) -> String {
   self.name
 }
*** Update File: <WORKDIR>/test/test_test.mbt
@@
 
 ///|
 test "Test name" {
-  let t = @test.Test("sample")
+  let t = @test.TestRenamed("sample")
   inspect(t.name(), content="sample")
 }
 
@@
 
 ///|
 fn capture_snapshot_json(
-  t : @test.Test,
+  t : @test.TestRenamed,
   filename : String,
 ) -> (String, String, String) raise {
   let SnapshotError(msg) = @test.expect_error(() => t.snapshot(filename~))
@@
 
 ///|
 test "Test::snapshot emits valid RFC 8259 JSON for control chars, escapes, and unicode" {
-  let t = @test.Test("snapshot_json_test")
+  let t = @test.TestRenamed("snapshot_json_test")
   let ansi_and_specials = "\u{1b}[31mred\u{1b}[0m \u{00} \b \f \r \t \" \\ ' / \u{7f} \u{2028}\u{2029} 中文 🚀"
   t.writeln(ansi_and_specials)
   let filename = "dir/\u{1b}file\u{00}\f\"\\'中文🎉.snap"
@@
   let all_controls = String::from_array(
     Array::makei(32, fn(i) { i.unsafe_to_char() }),
   )
-  let t = @test.Test("all_controls")
+  let t = @test.TestRenamed("all_controls")
   t.writeln(all_controls)
   let (expect, actual, raw_msg) = capture_snapshot_json(t, all_controls)
   @test.assert_eq(expect, all_controls)
@@
 
 ///|
 test "Test::snapshot handles empty strings, plain strings, and escapes next to surrogate pairs" {
-  let t_empty = @test.Test("empty")
+  let t_empty = @test.TestRenamed("empty")
   let (empty_expect, empty_actual, _) = capture_snapshot_json(t_empty, "")
   @test.assert_eq(empty_expect, "")
   @test.assert_eq(empty_actual, "")
 
-  let t_surrogate = @test.Test("surrogate_boundary")
+  let t_surrogate = @test.TestRenamed("surrogate_boundary")
   let body = "🚀\u{1b}🎉\"中文\\'\b\f\n\r\t🤣"
   t_surrogate.write(body)
   let filename = "🎉\u{00}\"'\\🚀.txt"
@@
   @test.assert_eq(surr_expect, filename)
   @test.assert_eq(surr_actual, body)
 
-  let t_plain = @test.Test("plain")
+  let t_plain = @test.TestRenamed("plain")
   t_plain.write("plain ASCII and 中文 🚀 ' / ~")
   let (plain_expect, plain_actual, _) = capture_snapshot_json(
     t_plain, "plain.txt",
*** Update File: <WORKDIR>/test/types.mbt
@@
 
 ///|
 #derive(@debug.Debug)
-struct Test {
+struct TestRenamed {
   name : String
   buffer : StringBuilder
 }
@@
 #alias(new, deprecated="Use `Test()` instead")
 #as_free_fn
 #as_free_fn(new, deprecated="Use `Test()` instead")
-pub fn Test::Test(name : String) -> Test {
+pub fn TestRenamed::TestRenamed(name : String) -> TestRenamed {
   { name, buffer: StringBuilder(), }
 }
*** End Patch
"" (escaped)
```
