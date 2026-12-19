# uri find-references Uri uri_test_new_features.mbt:5:17

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' find-references 'Uri' --loc 'uri_test_new_features.mbt:5:17'
Found 105 references for symbol 'Uri':
<WORKDIR>/uri.mbt:66:12-66:15:
   | ///|
   | /// Keep `uri.to_json()` available in dot form for existing users of this
   | /// published package (the implicit promotion of `impl ToJson` is deprecated).
66 | pub extend Uri with ToJson::{to_json}
   |            ^^^
   | 
   | ///|

<WORKDIR>/uri.mbt:113:19-113:22:
    | /// # Returns
    | ///
    | /// A new `Uri` with all components set to their default values.
113 | pub fn empty() -> Uri {
    |                   ^^^
    |   { scheme: None, authority: None, path: "", query: None, fragment: None, }
    | }

<WORKDIR>/uri.mbt:143:35-143:38:
    | /// - `UriError::InvalidScheme` if the scheme is malformed
    | /// - `UriError::InvalidAuthority` if the authority is malformed
    | /// - Other `UriError` variants for various parsing failures
143 | pub fn parse(uri_str : String) -> Uri raise UriError {
    |                                   ^^^
    |   if uri_str.length() == 0 {
    |     raise EmptyUri

<WORKDIR>/uri.mbt:176:57-176:60:
    | 
    | ///|
    | /// Parse URI with known scheme
176 | fn parse_with_scheme(scheme : String, rest : String) -> Uri raise UriError {
    |                                                         ^^^
    |   let mut uri = empty()
    |   uri = { ..uri, scheme: Some(scheme), }

<WORKDIR>/uri.mbt:247:8-247:11:
    | 
    | ///|
    | /// Convert a Uri structure back to a string representation
247 | pub fn Uri::to_string(self : Uri) -> String {
    |        ^^^
    |   let mut result = ""
    | 

<WORKDIR>/uri.mbt:247:30-247:33:
    | 
    | ///|
    | /// Convert a Uri structure back to a string representation
247 | pub fn Uri::to_string(self : Uri) -> String {
    |                              ^^^
    |   let mut result = ""
    | 

<WORKDIR>/uri.mbt:298:19-298:22:
    | 
    | ///|
    | /// Implement Show trait for Uri to provide standard string representation
298 | pub impl Show for Uri with fn output(self, logger) {
    |                   ^^^
    |   // Use our existing to_string method for the Show implementation
    |   logger.write_string(self.to_string())

<WORKDIR>/uri.mbt:305:12-305:15:
    | 
    | ///|
    | /// Keep `uri.output(logger)` available in dot form for existing users.
305 | pub extend Uri with Show::{output}
    |            ^^^
    | 
    | ///|

<WORKDIR>/uri.mbt:332:8-332:11:
    | /// # Returns
    | ///
    | /// The scheme as `Some(String)` if present, `None` for relative URIs.
332 | pub fn Uri::scheme(self : Uri) -> String? {
    |        ^^^
    |   self.scheme
    | }

<WORKDIR>/uri.mbt:332:27-332:30:
    | /// # Returns
    | ///
    | /// The scheme as `Some(String)` if present, `None` for relative URIs.
332 | pub fn Uri::scheme(self : Uri) -> String? {
    |                           ^^^
    |   self.scheme
    | }

<WORKDIR>/uri.mbt:365:8-365:11:
    | /// # Returns
    | ///
    | /// The host as `Some(String)` if present, `None` for relative URIs or URIs without authority.
365 | pub fn Uri::host(self : Uri) -> String? {
    |        ^^^
    |   match self.authority {
    |     Some(auth) => Some(auth.host)

<WORKDIR>/uri.mbt:365:25-365:28:
    | /// # Returns
    | ///
    | /// The host as `Some(String)` if present, `None` for relative URIs or URIs without authority.
365 | pub fn Uri::host(self : Uri) -> String? {
    |                         ^^^
    |   match self.authority {
    |     Some(auth) => Some(auth.host)

<WORKDIR>/uri.mbt:405:8-405:11:
    | /// # See Also
    | ///
    | /// - `effective_port()` - Get the effective port including scheme defaults
405 | pub fn Uri::port(self : Uri) -> Int32? {
    |        ^^^
    |   match self.authority {
    |     Some(auth) => auth.port

<WORKDIR>/uri.mbt:405:25-405:28:
    | /// # See Also
    | ///
    | /// - `effective_port()` - Get the effective port including scheme defaults
405 | pub fn Uri::port(self : Uri) -> Int32? {
    |                         ^^^
    |   match self.authority {
    |     Some(auth) => auth.port

<WORKDIR>/uri.mbt:450:8-450:11:
    | ///
    | /// - `path_segments()` - Get path as array of segments
    | /// - `with_path()` - Create new URI with different path
450 | pub fn Uri::path(self : Uri) -> String {
    |        ^^^
    |   self.path
    | }

<WORKDIR>/uri.mbt:450:25-450:28:
    | ///
    | /// - `path_segments()` - Get path as array of segments
    | /// - `with_path()` - Create new URI with different path
450 | pub fn Uri::path(self : Uri) -> String {
    |                         ^^^
    |   self.path
    | }

<WORKDIR>/uri.mbt:492:8-492:11:
    | ///
    | /// - `get_query_param()` - Get specific query parameter value
    | /// - `parse_query()` - Parse query string into key-value pairs
492 | pub fn Uri::query(self : Uri) -> String? {
    |        ^^^
    |   self.query
    | }

<WORKDIR>/uri.mbt:492:26-492:29:
    | ///
    | /// - `get_query_param()` - Get specific query parameter value
    | /// - `parse_query()` - Parse query string into key-value pairs
492 | pub fn Uri::query(self : Uri) -> String? {
    |                          ^^^
    |   self.query
    | }

<WORKDIR>/uri.mbt:529:8-529:11:
    | /// # See Also
    | ///
    | /// - `with_fragment()` - Create new URI with different fragment
529 | pub fn Uri::fragment(self : Uri) -> String? {
    |        ^^^
    |   self.fragment
    | }

<WORKDIR>/uri.mbt:529:29-529:32:
    | /// # See Also
    | ///
    | /// - `with_fragment()` - Create new URI with different fragment
529 | pub fn Uri::fragment(self : Uri) -> String? {
    |                             ^^^
    |   self.fragment
    | }

<WORKDIR>/uri.mbt:719:8-719:11:
    | /// # Returns
    | ///
    | /// A new `Uri` with the specified scheme
719 | pub fn Uri::with_scheme(self : Uri, new_scheme : String?) -> Uri {
    |        ^^^
    |   { ..self, scheme: new_scheme, }
    | }

<WORKDIR>/uri.mbt:719:32-719:35:
    | /// # Returns
    | ///
    | /// A new `Uri` with the specified scheme
719 | pub fn Uri::with_scheme(self : Uri, new_scheme : String?) -> Uri {
    |                                ^^^
    |   { ..self, scheme: new_scheme, }
    | }

<WORKDIR>/uri.mbt:719:62-719:65:
    | /// # Returns
    | ///
    | /// A new `Uri` with the specified scheme
719 | pub fn Uri::with_scheme(self : Uri, new_scheme : String?) -> Uri {
    |                                                              ^^^
    |   { ..self, scheme: new_scheme, }
    | }

<WORKDIR>/uri.mbt:756:8-756:11:
    | /// # Returns
    | ///
    | /// A new `Uri` with the specified host
756 | pub fn Uri::with_host(self : Uri, new_host : String?) -> Uri {
    |        ^^^
    |   match new_host {
    |     Some(host) => {

<WORKDIR>/uri.mbt:756:30-756:33:
    | /// # Returns
    | ///
    | /// A new `Uri` with the specified host
756 | pub fn Uri::with_host(self : Uri, new_host : String?) -> Uri {
    |                              ^^^
    |   match new_host {
    |     Some(host) => {

<WORKDIR>/uri.mbt:756:58-756:61:
    | /// # Returns
    | ///
    | /// A new `Uri` with the specified host
756 | pub fn Uri::with_host(self : Uri, new_host : String?) -> Uri {
    |                                                          ^^^
    |   match new_host {
    |     Some(host) => {

<WORKDIR>/uri.mbt:771:8-771:11:
    | 
    | ///|
    | /// Create a new URI with the specified port
771 | pub fn Uri::with_port(self : Uri, new_port : Int32?) -> Uri {
    |        ^^^
    |   match self.authority {
    |     Some(auth) => {

<WORKDIR>/uri.mbt:771:30-771:33:
    | 
    | ///|
    | /// Create a new URI with the specified port
771 | pub fn Uri::with_port(self : Uri, new_port : Int32?) -> Uri {
    |                              ^^^
    |   match self.authority {
    |     Some(auth) => {

<WORKDIR>/uri.mbt:771:57-771:60:
    | 
    | ///|
    | /// Create a new URI with the specified port
771 | pub fn Uri::with_port(self : Uri, new_port : Int32?) -> Uri {
    |                                                         ^^^
    |   match self.authority {
    |     Some(auth) => {

<WORKDIR>/uri.mbt:794:8-794:11:
    | 
    | ///|
    | /// Create a new URI with the specified path
794 | pub fn Uri::with_path(self : Uri, new_path : String) -> Uri {
    |        ^^^
    |   { ..self, path: new_path, }
    | }

<WORKDIR>/uri.mbt:794:30-794:33:
    | 
    | ///|
    | /// Create a new URI with the specified path
794 | pub fn Uri::with_path(self : Uri, new_path : String) -> Uri {
    |                              ^^^
    |   { ..self, path: new_path, }
    | }

<WORKDIR>/uri.mbt:794:57-794:60:
    | 
    | ///|
    | /// Create a new URI with the specified path
794 | pub fn Uri::with_path(self : Uri, new_path : String) -> Uri {
    |                                                         ^^^
    |   { ..self, path: new_path, }
    | }

<WORKDIR>/uri.mbt:800:8-800:11:
    | 
    | ///|
    | /// Create a new URI with the specified query
800 | pub fn Uri::with_query(self : Uri, new_query : String?) -> Uri {
    |        ^^^
    |   { ..self, query: new_query, }
    | }

<WORKDIR>/uri.mbt:800:31-800:34:
    | 
    | ///|
    | /// Create a new URI with the specified query
800 | pub fn Uri::with_query(self : Uri, new_query : String?) -> Uri {
    |                               ^^^
    |   { ..self, query: new_query, }
    | }

<WORKDIR>/uri.mbt:800:60-800:63:
    | 
    | ///|
    | /// Create a new URI with the specified query
800 | pub fn Uri::with_query(self : Uri, new_query : String?) -> Uri {
    |                                                            ^^^
    |   { ..self, query: new_query, }
    | }

<WORKDIR>/uri.mbt:806:8-806:11:
    | 
    | ///|
    | /// Create a new URI with the specified fragment
806 | pub fn Uri::with_fragment(self : Uri, new_fragment : String?) -> Uri {
    |        ^^^
    |   { ..self, fragment: new_fragment, }
    | }

<WORKDIR>/uri.mbt:806:34-806:37:
    | 
    | ///|
    | /// Create a new URI with the specified fragment
806 | pub fn Uri::with_fragment(self : Uri, new_fragment : String?) -> Uri {
    |                                  ^^^
    |   { ..self, fragment: new_fragment, }
    | }

<WORKDIR>/uri.mbt:806:66-806:69:
    | 
    | ///|
    | /// Create a new URI with the specified fragment
806 | pub fn Uri::with_fragment(self : Uri, new_fragment : String?) -> Uri {
    |                                                                  ^^^
    |   { ..self, fragment: new_fragment, }
    | }

<WORKDIR>/uri.mbt:812:8-812:11:
    | 
    | ///|
    | /// Check if the URI is absolute (has a scheme)
812 | pub fn Uri::is_absolute(self : Uri) -> Bool {
    |        ^^^
    |   match self.scheme {
    |     Some(_) => true

<WORKDIR>/uri.mbt:812:32-812:35:
    | 
    | ///|
    | /// Check if the URI is absolute (has a scheme)
812 | pub fn Uri::is_absolute(self : Uri) -> Bool {
    |                                ^^^
    |   match self.scheme {
    |     Some(_) => true

<WORKDIR>/uri.mbt:821:8-821:11:
    | 
    | ///|
    | /// Check if the URI is relative (no scheme)
821 | pub fn Uri::is_relative(self : Uri) -> Bool {
    |        ^^^
    |   !self.is_absolute()
    | }

<WORKDIR>/uri.mbt:821:32-821:35:
    | 
    | ///|
    | /// Check if the URI is relative (no scheme)
821 | pub fn Uri::is_relative(self : Uri) -> Bool {
    |                                ^^^
    |   !self.is_absolute()
    | }

<WORKDIR>/uri.mbt:847:8-847:11:
    | 
    | ///|
    | /// Get the effective port (explicit port or default port for scheme)
847 | pub fn Uri::effective_port(self : Uri) -> Int32? {
    |        ^^^
    |   match self.authority {
    |     Some(auth) =>

<WORKDIR>/uri.mbt:847:35-847:38:
    | 
    | ///|
    | /// Get the effective port (explicit port or default port for scheme)
847 | pub fn Uri::effective_port(self : Uri) -> Int32? {
    |                                   ^^^
    |   match self.authority {
    |     Some(auth) =>

<WORKDIR>/uri.mbt:864:8-864:11:
    | 
    | ///|
    | /// Normalize a URI (remove default ports, normalize path, etc.)
864 | pub fn Uri::normalize(self : Uri) -> Uri {
    |        ^^^
    |   let mut normalized = self
    | 

<WORKDIR>/uri.mbt:864:30-864:33:
    | 
    | ///|
    | /// Normalize a URI (remove default ports, normalize path, etc.)
864 | pub fn Uri::normalize(self : Uri) -> Uri {
    |                              ^^^
    |   let mut normalized = self
    | 

<WORKDIR>/uri.mbt:864:38-864:41:
    | 
    | ///|
    | /// Normalize a URI (remove default ports, normalize path, etc.)
864 | pub fn Uri::normalize(self : Uri) -> Uri {
    |                                      ^^^
    |   let mut normalized = self
    | 

<WORKDIR>/uri.mbt:975:23-975:26:
    | /// # See Also
    | ///
    | /// - RFC3986 Section 5.2 - Reference Resolution
975 | pub fn resolve(base : Uri, relative : Uri) -> Uri raise UriError {
    |                       ^^^
    |   // If relative URI is absolute, return it as-is
    |   if relative.is_absolute() {

<WORKDIR>/uri.mbt:975:39-975:42:
    | /// # See Also
    | ///
    | /// - RFC3986 Section 5.2 - Reference Resolution
975 | pub fn resolve(base : Uri, relative : Uri) -> Uri raise UriError {
    |                                       ^^^
    |   // If relative URI is absolute, return it as-is
    |   if relative.is_absolute() {

<WORKDIR>/uri.mbt:975:47-975:50:
    | /// # See Also
    | ///
    | /// - RFC3986 Section 5.2 - Reference Resolution
975 | pub fn resolve(base : Uri, relative : Uri) -> Uri raise UriError {
    |                                               ^^^
    |   // If relative URI is absolute, return it as-is
    |   if relative.is_absolute() {

<WORKDIR>/uri.mbt:1107:8-1107:11:
     | 
     | ///|
     | /// Get a specific query parameter value
1107 | pub fn Uri::get_query_param(self : Uri, param_name : String) -> String? {
     |        ^^^
     |   match self.query {
     |     Some(query_str) => {

<WORKDIR>/uri.mbt:1107:36-1107:39:
     | 
     | ///|
     | /// Get a specific query parameter value
1107 | pub fn Uri::get_query_param(self : Uri, param_name : String) -> String? {
     |                                    ^^^
     |   match self.query {
     |     Some(query_str) => {

<WORKDIR>/uri.mbt:1125:8-1125:11:
     | 
     | ///|
     | /// Add or update a query parameter
1125 | pub fn Uri::with_query_param(
     |        ^^^
     |   self : Uri,
     |   param_name : String,

<WORKDIR>/uri.mbt:1126:10-1126:13:
     | ///|
     | /// Add or update a query parameter
     | pub fn Uri::with_query_param(
1126 |   self : Uri,
     |          ^^^
     |   param_name : String,
     |   param_value : String,

<WORKDIR>/uri.mbt:1129:6-1129:9:
     |   self : Uri,
     |   param_name : String,
     |   param_value : String,
1129 | ) -> Uri {
     |      ^^^
     |   let current_params = match self.query {
     |     Some(query_str) => parse_query(query_str)

<WORKDIR>/uri.mbt:1165:8-1165:11:
     | 
     | ///|
     | /// Remove a query parameter
1165 | pub fn Uri::remove_query_param(self : Uri, param_name : String) -> Uri {
     |        ^^^
     |   match self.query {
     |     Some(query_str) => {

<WORKDIR>/uri.mbt:1165:39-1165:42:
     | 
     | ///|
     | /// Remove a query parameter
1165 | pub fn Uri::remove_query_param(self : Uri, param_name : String) -> Uri {
     |                                       ^^^
     |   match self.query {
     |     Some(query_str) => {

<WORKDIR>/uri.mbt:1165:68-1165:71:
     | 
     | ///|
     | /// Remove a query parameter
1165 | pub fn Uri::remove_query_param(self : Uri, param_name : String) -> Uri {
     |                                                                    ^^^
     |   match self.query {
     |     Some(query_str) => {

<WORKDIR>/uri.mbt:1229:8-1229:11:
     | /// # See Also
     | ///
     | /// - `decode()` - Decode percent-encoded strings
1229 | pub fn Uri::encode(input : String) -> String {
     |        ^^^
     |   let mut result = ""
     | 

<WORKDIR>/uri.mbt:1289:8-1289:11:
     | /// # See Also
     | ///
     | /// - `encode()` - Encode strings for safe URI usage
1289 | pub fn Uri::decode(input : String) -> String {
     |        ^^^
     |   let mut result = ""
     |   let mut i = 0

<WORKDIR>/uri.mbt:1344:8-1344:11:
     | /// # Returns
     | ///
     | /// Array of key-value pairs
1344 | pub fn Uri::parse_query(query_string : String) -> Array[(String, String)] {
     |        ^^^
     |   if query_string.length() == 0 {
     |     return []

<WORKDIR>/uri.mbt:1357:19-1357:22:
     |     if pair_str.contains("=") {
     |       let parts = pair_str.split("=").collect()
     |       if parts.length() >= 2 {
1357 |         let key = Uri::decode(parts[0].to_owned())
     |                   ^^^
     |         let value = Uri::decode(parts[1].to_owned())
     |         result.push((key, value))

<WORKDIR>/uri.mbt:1358:21-1358:24:
     |       let parts = pair_str.split("=").collect()
     |       if parts.length() >= 2 {
     |         let key = Uri::decode(parts[0].to_owned())
1358 |         let value = Uri::decode(parts[1].to_owned())
     |                     ^^^
     |         result.push((key, value))
     |       } else {

<WORKDIR>/uri.mbt:1362:22-1362:25:
     |         result.push((key, value))
     |       } else {
     |         // No equals sign, treat as key with empty value
1362 |         result.push((Uri::decode(pair_str), ""))
     |                      ^^^
     |       }
     |     } else {

<WORKDIR>/uri.mbt:1366:20-1366:23:
     |       }
     |     } else {
     |       // No equals sign, treat as key with empty value
1366 |       result.push((Uri::decode(pair_str), ""))
     |                    ^^^
     |     }
     |   }

<WORKDIR>/uri.mbt:1390:8-1390:11:
     | /// # Returns
     | ///
     | /// Encoded query string
1390 | pub fn Uri::build_query(pairs : Array[(String, String)]) -> String {
     |        ^^^
     |   let parts : Array[String] = []
     | 

<WORKDIR>/uri.mbt:1395:23-1395:26:
     | 
     |   for i = 0; i < pairs.length(); i = i + 1 {
     |     let (key, value) = pairs[i]
1395 |     let encoded_key = Uri::encode(key)
     |                       ^^^
     |     if value.length() == 0 {
     |       parts.push(encoded_key)

<WORKDIR>/uri.mbt:1399:27-1399:30:
     |     if value.length() == 0 {
     |       parts.push(encoded_key)
     |     } else {
1399 |       let encoded_value = Uri::encode(value)
     |                           ^^^
     |       parts.push(encoded_key + "=" + encoded_value)
     |     }

<WORKDIR>/uri.mbt:1422:8-1422:11:
     | /// # Returns
     | ///
     | /// Array of path segments (excluding empty segments from leading/trailing slashes)
1422 | pub fn Uri::path_segments(self : Uri) -> Array[String] {
     |        ^^^
     |   if self.path.length() == 0 {
     |     return []

<WORKDIR>/uri.mbt:1422:34-1422:37:
     | /// # Returns
     | ///
     | /// Array of path segments (excluding empty segments from leading/trailing slashes)
1422 | pub fn Uri::path_segments(self : Uri) -> Array[String] {
     |                                  ^^^
     |   if self.path.length() == 0 {
     |     return []

<WORKDIR>/uri.mbt:1433:19-1433:22:
     |   for segment in segments {
     |     let seg_str = segment.to_owned()
     |     if seg_str.length() > 0 {
1433 |       result.push(Uri::decode(seg_str))
     |                   ^^^
     |     }
     |   }

<WORKDIR>/uri.mbt:1457:8-1457:11:
     | /// # Returns
     | ///
     | /// New URI with the specified path segments
1457 | pub fn Uri::with_path_segments(self : Uri, segments : Array[String]) -> Uri {
     |        ^^^
     |   if segments.length() == 0 {
     |     return { ..self, path: "", }

<WORKDIR>/uri.mbt:1457:39-1457:42:
     | /// # Returns
     | ///
     | /// New URI with the specified path segments
1457 | pub fn Uri::with_path_segments(self : Uri, segments : Array[String]) -> Uri {
     |                                       ^^^
     |   if segments.length() == 0 {
     |     return { ..self, path: "", }

<WORKDIR>/uri.mbt:1457:73-1457:76:
     | /// # Returns
     | ///
     | /// New URI with the specified path segments
1457 | pub fn Uri::with_path_segments(self : Uri, segments : Array[String]) -> Uri {
     |                                                                         ^^^
     |   if segments.length() == 0 {
     |     return { ..self, path: "", }

<WORKDIR>/uri.mbt:1464:27-1464:30:
     | 
     |   let encoded_segments : Array[String] = []
     |   for segment in segments {
1464 |     encoded_segments.push(Uri::encode(segment.to_string()))
     |                           ^^^
     |   }
     | 

<WORKDIR>/uri.mbt:1490:8-1490:11:
     | /// # Returns
     | ///
     | /// Optional tuple of (username, optional password)
1490 | pub fn Uri::userinfo_components(self : Uri) -> (String, String?)? {
     |        ^^^
     |   match self.authority {
     |     Some(auth) =>

<WORKDIR>/uri.mbt:1490:40-1490:43:
     | /// # Returns
     | ///
     | /// Optional tuple of (username, optional password)
1490 | pub fn Uri::userinfo_components(self : Uri) -> (String, String?)? {
     |                                        ^^^
     |   match self.authority {
     |     Some(auth) =>

<WORKDIR>/uri.mbt:1498:30-1498:33:
     |           if userinfo.contains(":") {
     |             let parts = userinfo.split(":").collect()
     |             if parts.length() >= 2 {
1498 |               let username = Uri::decode(parts[0].to_owned())
     |                              ^^^
     |               let password = Uri::decode(parts[1].to_owned())
     |               Some((username, Some(password)))

<WORKDIR>/uri.mbt:1499:30-1499:33:
     |             let parts = userinfo.split(":").collect()
     |             if parts.length() >= 2 {
     |               let username = Uri::decode(parts[0].to_owned())
1499 |               let password = Uri::decode(parts[1].to_owned())
     |                              ^^^
     |               Some((username, Some(password)))
     |             } else {

<WORKDIR>/uri.mbt:1502:30-1502:33:
     |               let password = Uri::decode(parts[1].to_owned())
     |               Some((username, Some(password)))
     |             } else {
1502 |               let username = Uri::decode(userinfo)
     |                              ^^^
     |               Some((username, None))
     |             }

<WORKDIR>/uri.mbt:1506:28-1506:31:
     |               Some((username, None))
     |             }
     |           } else {
1506 |             let username = Uri::decode(userinfo)
     |                            ^^^
     |             Some((username, None))
     |           }

<WORKDIR>/uri.mbt:1535:8-1535:11:
     | /// # Returns
     | ///
     | /// New URI with the specified userinfo
1535 | pub fn Uri::with_userinfo(
     |        ^^^
     |   self : Uri,
     |   username : String?,

<WORKDIR>/uri.mbt:1536:10-1536:13:
     | ///
     | /// New URI with the specified userinfo
     | pub fn Uri::with_userinfo(
1536 |   self : Uri,
     |          ^^^
     |   username : String?,
     |   password : String?,

<WORKDIR>/uri.mbt:1539:6-1539:9:
     |   self : Uri,
     |   username : String?,
     |   password : String?,
1539 | ) -> Uri {
     |      ^^^
     |   match username {
     |     Some(user) => {

<WORKDIR>/uri.mbt:1543:23-1543:26:
     |   match username {
     |     Some(user) => {
     |       let userinfo = match password {
1543 |         Some(pass) => Uri::encode(user) + ":" + Uri::encode(pass)
     |                       ^^^
     |         None => Uri::encode(user)
     |       }

<WORKDIR>/uri.mbt:1543:49-1543:52:
     |   match username {
     |     Some(user) => {
     |       let userinfo = match password {
1543 |         Some(pass) => Uri::encode(user) + ":" + Uri::encode(pass)
     |                                                 ^^^
     |         None => Uri::encode(user)
     |       }

<WORKDIR>/uri.mbt:1544:17-1544:20:
     |     Some(user) => {
     |       let userinfo = match password {
     |         Some(pass) => Uri::encode(user) + ":" + Uri::encode(pass)
1544 |         None => Uri::encode(user)
     |                 ^^^
     |       }
     | 

<WORKDIR>/uri_test_new_features.mbt:5:17-5:20:
  | /// Test URL encoding functionality
  | test "url_encoding" {
  |   // Test basic encoding
5 |   let encoded = Uri::encode("hello world!")
  |                 ^^^
  |   json_inspect(encoded, content="hello%20world%21")
  | 

<WORKDIR>/uri_test_new_features.mbt:10:28-10:31:
   | 
   |   // Test unreserved characters (should not be encoded)
   |   let unreserved = "hello-world_123.test~"
10 |   let encoded_unreserved = Uri::encode(unreserved)
   |                            ^^^
   |   json_inspect(encoded_unreserved, content="hello-world_123.test~")
   | 

<WORKDIR>/uri_test_new_features.mbt:15:25-15:28:
   | 
   |   // Test special characters
   |   let special = "user@domain.com:password"
15 |   let encoded_special = Uri::encode(special)
   |                         ^^^
   |   json_inspect(encoded_special, content="user%40domain.com%3Apassword")
   | }

<WORKDIR>/uri_test_new_features.mbt:23:17-23:20:
   | /// Test URL decoding functionality
   | test "url_decoding" {
   |   // Test basic decoding
23 |   let decoded = Uri::decode("hello%20world%21")
   |                 ^^^
   |   json_inspect(decoded, content="hello world!")
   | 

<WORKDIR>/uri_test_new_features.mbt:27:21-27:24:
   |   json_inspect(decoded, content="hello world!")
   | 
   |   // Test invalid hex sequences (should be left as-is)
27 |   let invalid_hex = Uri::decode("hello%ZZ")
   |                     ^^^
   |   json_inspect(invalid_hex, content="hello%ZZ")
   | 

<WORKDIR>/uri_test_new_features.mbt:31:20-31:23:
   |   json_inspect(invalid_hex, content="hello%ZZ")
   | 
   |   // Test incomplete percent encoding
31 |   let incomplete = Uri::decode("hello%2")
   |                    ^^^
   |   json_inspect(incomplete, content="hello%2")
   | 

<WORKDIR>/uri_test_new_features.mbt:35:15-35:18:
   |   json_inspect(incomplete, content="hello%2")
   | 
   |   // Test mixed content
35 |   let mixed = Uri::decode("user%40domain.com%3Apass%20word")
   |               ^^^
   |   json_inspect(mixed, content="user@domain.com:pass word")
   | }

<WORKDIR>/uri_test_new_features.mbt:43:17-43:20:
   | /// Test URL encoding/decoding round trip
   | test "url_encoding_round_trip" {
   |   let original = "Hello World! @#$%^&*()"
43 |   let encoded = Uri::encode(original)
   |                 ^^^
   |   let decoded = Uri::decode(encoded)
   |   json_inspect(decoded, content="Hello World! @#$%^&*()")

<WORKDIR>/uri_test_new_features.mbt:44:17-44:20:
   | test "url_encoding_round_trip" {
   |   let original = "Hello World! @#$%^&*()"
   |   let encoded = Uri::encode(original)
44 |   let decoded = Uri::decode(encoded)
   |                 ^^^
   |   json_inspect(decoded, content="Hello World! @#$%^&*()")
   | 

<WORKDIR>/uri_test_new_features.mbt:49:25-49:28:
   | 
   |   // Test with Unicode-like content
   |   let unicode_like = "café naïve résumé"
49 |   let encoded_unicode = Uri::encode(unicode_like)
   |                         ^^^
   |   let decoded_unicode = Uri::decode(encoded_unicode)
   |   json_inspect(decoded_unicode, content="café naïve résumé")

<WORKDIR>/uri_test_new_features.mbt:50:25-50:28:
   |   // Test with Unicode-like content
   |   let unicode_like = "café naïve résumé"
   |   let encoded_unicode = Uri::encode(unicode_like)
50 |   let decoded_unicode = Uri::decode(encoded_unicode)
   |                         ^^^
   |   json_inspect(decoded_unicode, content="café naïve résumé")
   | }

<WORKDIR>/uri_test_new_features.mbt:59:16-59:19:
   | test "query_string_parsing" {
   |   // Test basic query parsing
   |   let query = "name=John&age=30&city=New%20York"
59 |   let params = Uri::parse_query(query)
   |                ^^^
   |   json_inspect(params, content=[
   |     ["name", "John"],

<WORKDIR>/uri_test_new_features.mbt:67:22-67:25:
   |   ])
   | 
   |   // Test empty query
67 |   let empty_params = Uri::parse_query("")
   |                      ^^^
   |   json_inspect(empty_params.length(), content=0)
   | 

<WORKDIR>/uri_test_new_features.mbt:72:28-72:31:
   | 
   |   // Test query with empty values
   |   let empty_value_query = "key1=&key2=value2&key3"
72 |   let empty_value_params = Uri::parse_query(empty_value_query)
   |                            ^^^
   |   json_inspect(empty_value_params, content=[
   |     ["key1", ""],

<WORKDIR>/uri_test_new_features.mbt:85:15-85:18:
   | test "query_string_building" {
   |   // Test basic query building
   |   let params = [("name", "John Doe"), ("age", "30"), ("active", "")]
85 |   let query = Uri::build_query(params)
   |               ^^^
   |   json_inspect(query, content="name=John%20Doe&age=30&active")
   | 

<WORKDIR>/uri_test_new_features.mbt:89:21-89:24:
   |   json_inspect(query, content="name=John%20Doe&age=30&active")
   | 
   |   // Test empty params
89 |   let empty_query = Uri::build_query([])
   |                     ^^^
   |   json_inspect(empty_query, content="")
   | 

<WORKDIR>/uri_test_new_features.mbt:97:23-97:26:
   |     ("user@email", "test+value"),
   |     ("key with spaces", "value&more"),
   |   ]
97 |   let special_query = Uri::build_query(special_params)
   |                       ^^^
   |   json_inspect(
   |     special_query,

<WORKDIR>/uri_test_new_features.mbt:298:22-298:25:
    |   )
    | 
    |   // Query should be parsed correctly
298 |   let query_params = Uri::parse_query(uri.query().unwrap_or(""))
    |                      ^^^
    |   json_inspect(query_params, content=[
    |     ["query", "value=with&special"],
"" (escaped)
```
