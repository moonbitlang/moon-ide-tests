# uri find-references scheme uri.mbt:56:3

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' find-references 'scheme' --loc 'uri.mbt:56:3'
Found 14 references for symbol 'scheme':
<WORKDIR>/uri.mbt:114:5-114:11:
    | ///
    | /// A new `Uri` with all components set to their default values.
    | pub fn empty() -> Uri {
114 |   { scheme: None, authority: None, path: "", query: None, fragment: None, }
    |     ^^^^^^
    | }
    | 

<WORKDIR>/uri.mbt:178:18-178:24:
    | /// Parse URI with known scheme
    | fn parse_with_scheme(scheme : String, rest : String) -> Uri raise UriError {
    |   let mut uri = empty()
178 |   uri = { ..uri, scheme: Some(scheme), }
    |                  ^^^^^^
    | 
    |   // Split by fragment first

<WORKDIR>/uri.mbt:251:14-251:20:
    |   let mut result = ""
    | 
    |   // Add scheme
251 |   match self.scheme {
    |              ^^^^^^
    |     Some(scheme) => {
    |       result = result + scheme

<WORKDIR>/uri.mbt:333:8-333:14:
    | ///
    | /// The scheme as `Some(String)` if present, `None` for relative URIs.
    | pub fn Uri::scheme(self : Uri) -> String? {
333 |   self.scheme
    |        ^^^^^^
    | }
    | 

<WORKDIR>/uri.mbt:720:13-720:19:
    | ///
    | /// A new `Uri` with the specified scheme
    | pub fn Uri::with_scheme(self : Uri, new_scheme : String?) -> Uri {
720 |   { ..self, scheme: new_scheme, }
    |             ^^^^^^
    | }
    | 

<WORKDIR>/uri.mbt:813:14-813:20:
    | ///|
    | /// Check if the URI is absolute (has a scheme)
    | pub fn Uri::is_absolute(self : Uri) -> Bool {
813 |   match self.scheme {
    |              ^^^^^^
    |     Some(_) => true
    |     None => false

<WORKDIR>/uri.mbt:853:22-853:28:
    |       match auth.port {
    |         Some(port) => Some(port)
    |         None =>
853 |           match self.scheme {
    |                      ^^^^^^
    |             Some(scheme) => default_port(scheme)
    |             None => None

<WORKDIR>/uri.mbt:870:19-870:25:
    |   // Remove default port if present
    |   match self.authority {
    |     Some(auth) =>
870 |       match (self.scheme, auth.port) {
    |                   ^^^^^^
    |         (Some(scheme), Some(port)) =>
    |           match default_port(scheme) {

<WORKDIR>/uri.mbt:992:9-992:15:
    |   match relative.authority {
    |     Some(_) =>
    |       resolved = {
992 |         scheme: base.scheme,
    |         ^^^^^^
    |         authority: relative.authority,
    |         path: relative.path,

<WORKDIR>/uri.mbt:992:22-992:28:
    |   match relative.authority {
    |     Some(_) =>
    |       resolved = {
992 |         scheme: base.scheme,
    |                      ^^^^^^
    |         authority: relative.authority,
    |         path: relative.path,

<WORKDIR>/uri.mbt:1003:11-1003:17:
     |       if relative.path == "" {
     |         // Empty path, use base path
     |         resolved = {
1003 |           scheme: base.scheme,
     |           ^^^^^^
     |           authority: base.authority,
     |           path: base.path,

<WORKDIR>/uri.mbt:1003:24-1003:30:
     |       if relative.path == "" {
     |         // Empty path, use base path
     |         resolved = {
1003 |           scheme: base.scheme,
     |                        ^^^^^^
     |           authority: base.authority,
     |           path: base.path,

<WORKDIR>/uri.mbt:1023:11-1023:17:
     |         }
     | 
     |         resolved = {
1023 |           scheme: base.scheme,
     |           ^^^^^^
     |           authority: base.authority,
     |           path: resolved_path,

<WORKDIR>/uri.mbt:1023:24-1023:30:
     |         }
     | 
     |         resolved = {
1023 |           scheme: base.scheme,
     |                        ^^^^^^
     |           authority: base.authority,
     |           path: resolved_path,
"" (escaped)
```
