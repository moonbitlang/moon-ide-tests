# async find-references with_task_group src/aqueue/blocking_test.mbt:18:10

```mooncram
$ moonx '../../../scripts/run-moon-ide.mbtx' find-references 'with_task_group' --loc 'src/aqueue/blocking_test.mbt:18:10'
Found 397 references for symbol 'with_task_group':
<WORKDIR>/examples/dead_lock/main.mbt:19:10-19:25:
   | async fn main {
   |   let mutex1 = @async.Mutex()
   |   let mutex2 = @async.Mutex()
19 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     group.spawn_bg() <| () => {
   |       mutex1.acquire()

<WORKDIR>/examples/http_file_server/main.mbt:87:10-87:25:
   |   } else {
   |     path
   |   }
87 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (we_read_from_zip, zip_write_to_us) = @process.read_from_process()
   |     defer we_read_from_zip.close()

<WORKDIR>/examples/http_file_server/server_wbtest.mbt:47:10-47:25:
   |   }
   | 
   |   let client_log = StringBuilder()
47 |   @async.with_task_group <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
   |     let addr = server.addr

<WORKDIR>/examples/idle_timeout/main.mbt:17:10-17:25:
   | 
   | ///|
   | async fn main {
17 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let idle_timer = @async.Timer(5000)
   |     group.spawn_bg(no_wait=true) <| () => {

<WORKDIR>/examples/tcp_ping_pong/main.mbt:76:10-76:25:
   | 
   | ///|
   | pub async fn main_prog(println : Printer) -> Unit {
76 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @socket.TcpServer(@socket.Addr::parse("127.0.0.1:0"))
   |     let addr = server.addr

<WORKDIR>/examples/tcp_ping_pong/main.mbt:81:14-81:29:
   |     let addr = server.addr
   |     root.spawn_bg(() => server_main(server, println))
   |     root.spawn_bg() <| () => {
81 |       @async.with_task_group <| ctx => {
   |              ^^^^^^^^^^^^^^^
   |         for i in 0..<6 {
   |           let msg = if i % 3 == 1 { "pong" } else { "ping" }

<WORKDIR>/examples/tcp_server_benchmark/main.mbt:28:10-28:25:
   | ) -> (Int64, Double) {
   |   let mut throughput_sum : Int64 = 0
   |   let mut latency_sum : UInt64 = 0
28 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let mut remaining = total_conn
   |     for _ in 0..<max_concurrent_conn {

<WORKDIR>/examples/tcp_server_benchmark/main.mbt:38:18-38:33:
   |           @async.sleep(rand.int(limit=conn_duration / 10))
   |           let conn = @socket.Tcp::connect(dst)
   |           defer conn.close()
38 |           @async.with_task_group <| conn_group => {
   |                  ^^^^^^^^^^^^^^^
   |             let mut send_count : Int64 = 0
   |             let mut recv_count : Int64 = 0

<WORKDIR>/examples/udp_echo_server/main.mbt:17:10-17:25:
   | 
   | ///|
   | async fn main {
17 |   @async.with_task_group <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @socket.UdpServer(@socket.Addr::parse("0.0.0.0:4200"))
   |     defer server.close()

<WORKDIR>/examples/udp_ping_pong/main.mbt:25:10-25:25:
   | ///|
   | #warnings("-fragile_catch_all")
   | async fn server_main(server : @socket.UdpServer, println : Printer) -> Unit {
25 |   @async.with_task_group(group => {
   |          ^^^^^^^^^^^^^^^
   |     defer server.close()
   |     let buf = FixedArray::make(1024, b'0')

<WORKDIR>/examples/udp_ping_pong/main.mbt:75:10-75:25:
   | 
   | ///|
   | pub async fn main_prog(println : Printer) -> Unit {
75 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @socket.UdpServer(@socket.Addr::parse("127.0.0.1:0"))
   |     let addr = server.addr

<WORKDIR>/examples/udp_ping_pong/main.mbt:80:14-80:29:
   |     let addr = server.addr
   |     root.spawn_bg(() => server_main(server, println))
   |     root.spawn_bg() <| () => {
80 |       @async.with_task_group <| ctx => {
   |              ^^^^^^^^^^^^^^^
   |         for i in 0..<6 {
   |           let msg = if i % 3 == 1 { "pong" } else { "ping" }

<WORKDIR>/examples/websocket_echo_server/server_wbtest.mbt:17:10-17:25:
   | 
   | ///|
   | async test "test server" {
17 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     group.spawn_bg(no_wait=true, () => start_echo_server(port=49001))
   |     @async.sleep(100) // wait for the server to start

<WORKDIR>/examples/xargs/main.mbt:56:10-56:25:
   |     { "args": args, .. } => args
   |     _ => []
   |   }
56 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     while @stdio.stdin.read_until("\n") is Some(line) {
   |       if max_jobs is Some(limit) {

<WORKDIR>/src/all_any_test.mbt:19:10-19:25:
   | async test "all basic" {
   |   let cond1 = @cond_var.Cond()
   |   let cond2 = @cond_var.Cond()
19 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let mut both_signaled = false
   |     group.spawn_bg() <| () => {

<WORKDIR>/src/all_any_test.mbt:48:10-48:25:
   | async test "all preserves order" {
   |   let log = []
   |   let conds = [ for _ in 0..<3 => @cond_var.Cond() ]
48 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     group.spawn_bg() <| () => {
   |       for i in [2, 1, 0] {

<WORKDIR>/src/all_any_test.mbt:75:10-75:25:
   | async test "all with max_concurrent" {
   |   let log = []
   |   let conds = [ for _ in 0..<3 => @cond_var.Cond() ]
75 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     group.spawn_bg() <| () => {
   |       for i in [1, 2, 0] {

<WORKDIR>/src/all_any_test.mbt:119:10-119:25:
    | async test "all failure propagates" {
    |   let log = []
    |   let conds = [ for _ in 0..<3 => @cond_var.Cond() ]
119 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg() <| () => {
    |       for i in 0..<3 {

<WORKDIR>/src/all_any_test.mbt:178:10-178:25:
    | ///|
    | async test "any basic" {
    |   let conds = [ for _ in 0..<3 => @cond_var.Cond() ]
178 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg(no_wait=true) <| () => {
    |       for i in [1, 0, 2] {

<WORKDIR>/src/all_any_test.mbt:214:10-214:25:
    |     idx + 1
    |   }
    | 
214 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg(no_wait=true) <| () => {
    |       for i in [1, 0, 2] {

<WORKDIR>/src/all_any_test.mbt:264:10-264:25:
    |     Err(Failure("fail")),
    |     Ok(2),
    |   ]
264 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg(no_wait=true) <| () => {
    |       for i in [1, 0, 2] {

<WORKDIR>/src/allow_failure_test.mbt:18:10-18:25:
   | ///|
   | async test "allow_failure ignored" {
   |   let buf = StringBuilder()
18 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg(allow_failure=true, () => raise Err)
   |     @async.sleep(100)

<WORKDIR>/src/allow_failure_test.mbt:36:12-36:27:
   | async test "allow_failure waited" {
   |   let buf = StringBuilder()
   |   let err = @test_util.expect_error_async <| () => {
36 |     @async.with_task_group(root => {
   |            ^^^^^^^^^^^^^^^
   |       let task = root.spawn(allow_failure=true, () => raise Err)
   |       @async.sleep(100)

<WORKDIR>/src/allow_failure_test.mbt:55:10-55:25:
   | ///|
   | async test "allow_failure no error" {
   |   let buf = StringBuilder()
55 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg(allow_failure=true) <| () => {
   |       @async.sleep(1000)

<WORKDIR>/src/aqueue/README.mbt.md:44:10-44:25:
   | ///|
   | async test "quick start" {
   |   let log = []
44 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let q : @aqueue.Queue[Int32] = Queue(kind=Unbounded)
   |     group.spawn_bg() <| () => {

<WORKDIR>/src/aqueue/README.mbt.md:109:10-109:25:
    | ///|
    | async test "blocking creates backpressure" {
    |   let log = []
109 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let q = @aqueue.Queue(kind=Blocking(1))
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/aqueue/README.mbt.md:140:10-140:25:
    | ///|
    | async test "blocking with zero capacity is a rendezvous" {
    |   let log = []
140 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let q = @aqueue.Queue(kind=Blocking(0))
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/aqueue/README.mbt.md:292:10-292:25:
    | ///|
    | async test "close as end-of-stream signal" {
    |   let received = []
292 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     // Capacity 1 forces the producer to suspend between puts,
    |     // so the consumer can drain each item before `close()` runs.

<WORKDIR>/src/aqueue/README.mbt.md:318:10-318:25:
    | ```moonbit check
    | ///|
    | async test "blocked put fails when queue is closed" {
318 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let q = @aqueue.Queue(kind=Blocking(1))
    |     q.put(1) // fills the buffer

<WORKDIR>/src/aqueue/README.mbt.md:392:10-392:25:
    | ///|
    | async test "fan-in merges multiple producers" {
    |   let received = []
392 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let q : @aqueue.Queue[String] = Queue(kind=Unbounded)
    |     // Producer A puts items at time 0, 100, 200 ms.

<WORKDIR>/src/aqueue/README.mbt.md:431:10-431:25:
    | ///|
    | async test "fan-out distributes work to a pool" {
    |   let work_by_worker : Array[Array[Int32]] = [[], [], []]
431 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let q : @aqueue.Queue[Int32] = Queue(kind=Blocking(1))
    |     for w in 0..<3 {

<WORKDIR>/src/aqueue/README.mbt.md:471:10-471:25:
    | ///|
    | async test "readers are woken FIFO" {
    |   let log = []
471 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let q : @aqueue.Queue[Int32] = Queue(kind=Unbounded)
    |     // Reader 1 starts waiting at ~0 ms.

<WORKDIR>/src/aqueue/aqueue_test.mbt:18:10-18:25:
   | ///|
   | async test "aqueue basic" {
   |   let log = StringBuilder()
18 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let queue = @aqueue.Queue(kind=Unbounded)
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/aqueue/aqueue_test.mbt:56:10-56:25:
   | ///|
   | async test "aqueue multi-reader" {
   |   let log = StringBuilder()
56 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let queue = @aqueue.Queue(kind=Unbounded)
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/aqueue/aqueue_test.mbt:107:10-107:25:
    | async test "aqueue cancellation no_swallow" {
    |   // `get` should not swallow the value
    |   let log = StringBuilder()
107 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let q = @aqueue.Queue(kind=Unbounded)
    |     let get_task = group.spawn(() => log.write_string("get() => \{q.get()}\n"))

<WORKDIR>/src/aqueue/aqueue_test.mbt:128:10-128:25:
    | ///|
    | async test "aqueue fairness" {
    |   let log = StringBuilder()
128 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let queue = @aqueue.Queue(kind=Unbounded)
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/aqueue/aqueue_test.mbt:164:10-164:25:
    | ///|
    | async test "aqueue fairness2" {
    |   let log = StringBuilder()
164 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let queue = @aqueue.Queue(kind=Unbounded)
    |     queue.put(1)

<WORKDIR>/src/aqueue/blocking_test.mbt:18:10-18:25:
   | ///|
   | async test "blocking unbuffered" {
   |   let log = []
18 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let q = @async.Queue(kind=Blocking(1))
   |     group.spawn_bg() <| () => {

<WORKDIR>/src/aqueue/blocking_test.mbt:42:10-42:25:
   | ///|
   | async test "blocking buffered" {
   |   let log = []
42 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let q = @async.Queue(kind=Blocking(2))
   |     group.spawn_bg() <| () => {

<WORKDIR>/src/aqueue/blocking_test.mbt:67:10-67:25:
   | ///|
   | async test "blocking fairness" {
   |   let log = []
67 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let q = @async.Queue(kind=Blocking(1))
   |     q.put(0)

<WORKDIR>/src/aqueue/blocking_test.mbt:98:10-98:25:
   | ///|
   | async test "blocking cancellation" {
   |   let log = []
98 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let q = @async.Queue(kind=Blocking(1))
   |     q.put(0)

<WORKDIR>/src/aqueue/blocking_test.mbt:126:10-126:25:
    | ///|
    | async test "blocking fairness2" {
    |   let log = []
126 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let queue = @async.Queue(kind=Blocking(1))
    |     queue.put(0)

<WORKDIR>/src/aqueue/blocking_test.mbt:160:10-160:25:
    | ///|
    | async test "blocking immediate cancellation" {
    |   let log = []
160 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let q = @async.Queue(kind=Blocking(1))
    |     q.put(0)

<WORKDIR>/src/aqueue/blocking_test.mbt:181:10-181:25:
    | ///|
    | async test "blocking zero buffered" {
    |   let log = []
181 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let q = @async.Queue(kind=Blocking(0))
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/aqueue/blocking_test.mbt:235:10-235:25:
    | ///|
    | async test "blocked zero buffered try_get" {
    |   let log = []
235 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let q = @async.Queue(kind=Blocking(0))
    |     @debug.assert_eq(None, q.try_get())

<WORKDIR>/src/aqueue/blocking_test.mbt:259:10-259:25:
    | ///|
    | async test "blocked zero buffered try_put" {
    |   let log = []
259 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let q = @async.Queue(kind=Blocking(0))
    |     assert_eq(false, q.try_put(-1))

<WORKDIR>/src/aqueue/blocking_test.mbt:287:10-287:25:
    | ///|
    | async test "blocked zero buffered discard oldest try_get" {
    |   let log = []
287 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let q = @async.Queue(kind=DiscardOldest(0))
    |     @debug.assert_eq(None, q.try_get())

<WORKDIR>/src/aqueue/blocking_test.mbt:309:10-309:25:
    | ///|
    | async test "blocked zero buffered discard oldest try_put" {
    |   let log = []
309 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let q = @async.Queue(kind=DiscardOldest(0))
    |     @debug.assert_eq(false, q.try_put(-1))

<WORKDIR>/src/aqueue/blocking_test.mbt:337:10-337:25:
    | ///|
    | async test "blocked zero buffered discard latest try_put" {
    |   let log = []
337 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let q = @async.Queue(kind=DiscardLatest(0))
    |     @debug.assert_eq(false, q.try_put(-1))

<WORKDIR>/src/aqueue/close_test.mbt:79:10-79:25:
   | async test "close with blocking put" {
   |   let q = @async.Queue(kind=Blocking(1))
   |   q.put(1)
79 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let start = @async.now()
   |     group.spawn_bg() <| () => {

<WORKDIR>/src/aqueue/close_test.mbt:98:10-98:25:
   | ///|
   | async test "close zero buffered with blocking put" {
   |   let q = @async.Queue(kind=Blocking(0))
98 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let start = @async.now()
   |     group.spawn_bg() <| () => {

<WORKDIR>/src/aqueue/close_test.mbt:117:10-117:25:
    | ///|
    | async test "close with blocking get" {
    |   let q : @aqueue.Queue[Int32] = Queue(kind=Unbounded)
117 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let start = @async.now()
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/aqueue/close_test.mbt:136:10-136:25:
    | ///|
    | async test "close with completed get" {
    |   let q : @aqueue.Queue[Int32] = Queue(kind=Unbounded)
136 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg() <| () => {
    |       debug_inspect(

<WORKDIR>/src/async.mbt:102:3-102:18:
    |   f : async () -> X,
    |   error~ : Error = TimeoutError,
    | ) -> X {
102 |   with_task_group() <| group => {
    |   ^^^^^^^^^^^^^^^
    |     group.spawn_bg(no_wait=true) <| () => {
    |       sleep(time)

<WORKDIR>/src/async.mbt:122:3-122:18:
    | /// - If `f` is still running after `timeout` milliseconds,
    | /// ` with_timeout_opt` will return `None` immediately, and `f` will be cancelled.
    | pub async fn[X] with_timeout_opt(time : Int32, f : async () -> X) -> X? {
122 |   with_task_group() <| group => {
    |   ^^^^^^^^^^^^^^^
    |     group.spawn_bg(no_wait=true) <| () => {
    |       sleep(time)

<WORKDIR>/src/async.mbt:288:3-288:18:
    |     None
    |   }
    |   let results = Array::make(tasks.length(), None)
288 |   with_task_group() <| tg => {
    |   ^^^^^^^^^^^^^^^
    |     for i, task in tasks {
    |       if semaphore is Some(sem) {

<WORKDIR>/src/async.mbt:337:3-337:18:
    |   }
    |   let mut result = None
    |   let mut last_err = None
337 |   with_task_group() <| tg => {
    |   ^^^^^^^^^^^^^^^
    |     for task in tasks {
    |       if semaphore is Some(sem) {

<WORKDIR>/src/cancellation_test.mbt:18:10-18:25:
   | ///|
   | async test "manual cancel" {
   |   let buf = StringBuilder()
18 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     let task = root.spawn(() => {
   |       match @async.handle_cancellation(() => @async.sleep(300)) {

<WORKDIR>/src/cancellation_test.mbt:48:12-48:27:
   | async test "error propagation" {
   |   let buf = StringBuilder()
   |   let err = @test_util.expect_error_async <| () => {
48 |     @async.with_task_group(root => {
   |            ^^^^^^^^^^^^^^^
   |       root.spawn_bg() <| () => {
   |         @async.sleep(300)

<WORKDIR>/src/cancellation_test.mbt:81:10-81:25:
   | ///|
   | async test "multiple scope" {
   |   let buf = StringBuilder()
81 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg() <| () => {
   |       try

<WORKDIR>/src/cancellation_test.mbt:84:16-84:31:
   |   @async.with_task_group() <| root => {
   |     root.spawn_bg() <| () => {
   |       try
84 |         @async.with_task_group() <| fn(ctx) {
   |                ^^^^^^^^^^^^^^^
   |           ctx.spawn_bg() <| () => {
   |             @async.sleep(200)

<WORKDIR>/src/cancellation_test.mbt:108:16-108:31:
    |     }
    |     root.spawn_bg() <| () => {
    |       try
108 |         @async.with_task_group() <| fn(ctx) {
    |                ^^^^^^^^^^^^^^^
    |           ctx.spawn_bg() <| () => {
    |             @async.sleep(500)

<WORKDIR>/src/cancellation_test.mbt:146:10-146:25:
    | ///|
    | async test "recursive cancel" {
    |   let buf = StringBuilder()
146 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     root.spawn_bg() <| () => {
    |       for _ in 0..<2 {

<WORKDIR>/src/cancellation_test.mbt:184:12-184:27:
    | async test "spawn directly error" {
    |   let buf = StringBuilder()
    |   let err = @test_util.expect_error_async <| () => {
184 |     @async.with_task_group(root => {
    |            ^^^^^^^^^^^^^^^
    |       root.spawn_bg() <| () => {
    |         @async.with_task_group() <| group => {

<WORKDIR>/src/cancellation_test.mbt:186:16-186:31:
    |   let err = @test_util.expect_error_async <| () => {
    |     @async.with_task_group(root => {
    |       root.spawn_bg() <| () => {
186 |         @async.with_task_group() <| group => {
    |                ^^^^^^^^^^^^^^^
    |           @async.sleep(1)
    |           group.spawn_bg(() => raise Err)

<WORKDIR>/src/cancellation_test.mbt:211:12-211:27:
    | async test "error in cancellation" {
    |   let log = StringBuilder()
    |   let err = @test_util.expect_error_async <| () => {
211 |     @async.with_task_group(root => {
    |            ^^^^^^^^^^^^^^^
    |       root.spawn_bg(no_wait=true) <| () => {
    |         match @async.handle_cancellation(() => @async.sleep(1000)) {

<WORKDIR>/src/cancellation_test.mbt:237:10-237:25:
    | ///|
    | async test "immediately cancelled" {
    |   let log = StringBuilder()
237 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let task = root.spawn(() => {
    |       defer log.write_string("task terminated\n")

<WORKDIR>/src/cancellation_test.mbt:261:12-261:27:
    | ///|
    | async test "immediate failure" {
    |   let result = @test_util.expect_error_async <| () => {
261 |     @async.with_task_group(group => {
    |            ^^^^^^^^^^^^^^^
    |       group.spawn_bg(() => raise Failure::Failure("failure"))
    |       group.spawn_bg(() => group.spawn_bg(() => @async.sleep(100)))

<WORKDIR>/src/cancellation_test.mbt:279:10-279:25:
    | ///|
    | async test "task group cancel & complete at the same time" {
    |   let log = []
279 |   @async.with_task_group() <| outer => {
    |          ^^^^^^^^^^^^^^^
    |     @async.with_task_group() <| inner => {
    |       outer.spawn_bg(no_wait=true) <| () => {

<WORKDIR>/src/cancellation_test.mbt:280:12-280:27:
    | async test "task group cancel & complete at the same time" {
    |   let log = []
    |   @async.with_task_group() <| outer => {
280 |     @async.with_task_group() <| inner => {
    |            ^^^^^^^^^^^^^^^
    |       outer.spawn_bg(no_wait=true) <| () => {
    |         for i = 1; ; i = i + 1 {

<WORKDIR>/src/cond_var/README.mbt.md:50:10-50:25:
   | async test "broadcast wakes every parked waiter" {
   |   let cond = @cond_var.Cond()
   |   let log = []
50 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     for i in 0..<3 {
   |       group.spawn_bg() <| () => {

<WORKDIR>/src/cond_var/README.mbt.md:107:10-107:25:
    | async test "signal wakes waiters FIFO" {
    |   let cond = @cond_var.Cond()
    |   let log = []
107 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     // Task A parks at ~0 ms.
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/cond_var/cond_var_test.mbt:17:10-17:25:
   | 
   | ///|
   | async test "cond var cancellation" {
17 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let cond = @cond_var.Cond()
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/cond_var/cond_var_test.mbt:35:10-35:25:
   | ///|
   | async test "cond var cancellation no_swallow" {
   |   let log = StringBuilder()
35 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let cond = @cond_var.Cond()
   |     let wait_task = root.spawn(() => {

<WORKDIR>/src/cond_var/cond_var_test.mbt:62:10-62:25:
   | ///|
   | async test "cond var fairness" {
   |   let log = StringBuilder()
62 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let cond = @cond_var.Cond()
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/cond_var/cond_var_test.mbt:100:10-100:25:
    | ///|
    | async test "cond var broadcast" {
    |   let log = StringBuilder()
100 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let cond = @cond_var.Cond()
    |     for i in 0..<3 {

<WORKDIR>/src/cond_var/cond_var_test.mbt:125:10-125:25:
    | ///|
    | async test "cond var broadcast cancellation" {
    |   let log = StringBuilder()
125 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let cond = @cond_var.Cond()
    |     for i in 0..<3 {

<WORKDIR>/src/external_loop_integration/external_loop_test.mbt:21:12-21:27:
   |   let main_loop = @external_loop_test.MainLoop()
   |   @event_loop.with_event_loop <| () => {
   |     @async.set_external_event_loop(main_loop)
21 |     @async.with_task_group <| group => {
   |            ^^^^^^^^^^^^^^^
   |       let start = @async.now()
   |       fn tick() {

<WORKDIR>/src/external_loop_integration/external_loop_test.mbt:68:12-68:27:
   |   let main_loop = @external_loop_test.MainLoop()
   |   @event_loop.with_event_loop <| () => {
   |     @async.set_external_event_loop(main_loop)
68 |     @async.with_task_group <| group => {
   |            ^^^^^^^^^^^^^^^
   |       let start = @async.now()
   |       fn tick() {

<WORKDIR>/src/external_loop_integration/external_loop_test.mbt:92:12-92:27:
   |   let main_loop = @external_loop_test.MainLoop()
   |   @event_loop.with_event_loop <| () => {
   |     @async.set_external_event_loop(main_loop)
92 |     @async.with_task_group <| group => {
   |            ^^^^^^^^^^^^^^^
   |       let (r, w) = @pipe.pipe()
   |       defer r.close()

<WORKDIR>/src/external_loop_integration/external_loop_test.mbt:124:12-124:27:
    |     @async.set_external_event_loop(main_loop)
    |     let (r, w) = @pipe.pipe()
    |     defer r.close()
124 |     @async.with_task_group <| group => {
    |            ^^^^^^^^^^^^^^^
    |       // The following three tasks will start running at the same scheduler slice
    |       group.spawn_bg() <| () => {

<WORKDIR>/src/fs/dir.mbt:614:10-614:25:
    |   let context = "@fs.walk()"
    |   guard! max_concurrency > 0
    |   let sem = @async.Semaphore(max_concurrency)
614 |   @async.with_task_group() <| fn(group) {
    |          ^^^^^^^^^^^^^^^
    |     fn handle_path(path : String) {
    |       guard !exclude(path) else {  }

<WORKDIR>/src/fs/lock_test.mbt:93:10-93:25:
   | ///|
   | async test "flock exclusive vs exclusive" {
   |   let file_name = "_build/flock_ex_ex"
93 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let file = @fs.open(file_name, create_mode=CreateOrTruncate, mode=ReadWrite)
   |     defer file.close()

<WORKDIR>/src/fs/lock_test.mbt:112:10-112:25:
    | ///|
    | async test "flock exclusive vs exclusive blocking" {
    |   let file_name = "_build/flock_ex_ex_blocking"
112 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let file = @fs.open(file_name, create_mode=CreateOrTruncate, mode=ReadWrite)
    |     defer file.close()

<WORKDIR>/src/fs/lock_test.mbt:134:10-134:25:
    | ///|
    | async test "flock shared vs exclusive" {
    |   let file_name = "_build/flock_sh_ex"
134 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let file = @fs.open(file_name, create_mode=CreateOrTruncate, mode=ReadWrite)
    |     defer file.close()

<WORKDIR>/src/fs/lock_test.mbt:153:10-153:25:
    | ///|
    | async test "flock shared vs exclusive blocking" {
    |   let file_name = "_build/flock_sh_ex_blocking"
153 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let file = @fs.open(file_name, create_mode=CreateOrTruncate, mode=ReadWrite)
    |     defer file.close()

<WORKDIR>/src/fs/lock_test.mbt:175:10-175:25:
    | ///|
    | async test "flock exclusive vs shared" {
    |   let file_name = "_build/flock_ex_sh"
175 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let file = @fs.open(file_name, create_mode=CreateOrTruncate, mode=ReadWrite)
    |     defer file.close()

<WORKDIR>/src/fs/lock_test.mbt:194:10-194:25:
    | ///|
    | async test "flock exclusive vs shared blocking" {
    |   let file_name = "_build/flock_ex_sh_blocking"
194 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let file = @fs.open(file_name, create_mode=CreateOrTruncate, mode=ReadWrite)
    |     defer file.close()

<WORKDIR>/src/fs/lock_test.mbt:216:10-216:25:
    | ///|
    | async test "flock shared vs shared" {
    |   let file_name = "_build/flock_sh_sh"
216 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let file = @fs.open(file_name, create_mode=CreateOrTruncate, mode=ReadWrite)
    |     defer file.close()

<WORKDIR>/src/fs/lock_test.mbt:232:10-232:25:
    | ///|
    | async test "flock shared vs shared blocking" {
    |   let file_name = "_build/flock_sh_sh_blocking"
232 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let file = @fs.open(file_name, create_mode=CreateOrTruncate, mode=ReadWrite)
    |     defer file.close()

<WORKDIR>/src/fs/lock_test.mbt:249:10-249:25:
    | ///|
    | async test "flock shared vs shared vs exclusive" {
    |   let file_name = "_build/flock_sh_sh_ex"
249 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let file = @fs.open(file_name, create_mode=CreateOrTruncate, mode=ReadWrite)
    |     defer file.close()

<WORKDIR>/src/fs/lock_test.mbt:275:10-275:25:
    | ///|
    | async test "flock shared vs shared vs exclusive blocking" {
    |   let file_name = "_build/flock_sh_sh_ex_blocking"
275 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let file = @fs.open(file_name, create_mode=CreateOrTruncate, mode=ReadWrite)
    |     defer file.close()

<WORKDIR>/src/fs/lock_test.mbt:307:10-307:25:
    | ///|
    | async test "flock cancelled" {
    |   let file_name = "_build/flock_cancel"
307 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let file = @fs.open(file_name, create_mode=CreateOrTruncate, mode=ReadWrite)
    |     defer file.close()

<WORKDIR>/src/fs/lock_test.mbt:328:10-328:25:
    | ///|
    | async test "flock advisory" {
    |   let file_name = "_build/flock_advisory"
328 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     @fs.write_file(file_name, "abcd")
    |     let file = @fs.open(file_name, mode=ReadWrite)

<WORKDIR>/src/fs/mkdir_test.mbt:67:10-67:25:
   | 
   | ///|
   | async test "mkdir allow_exist" {
67 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let base_path = "_build/mkdir_allow_exist"
   |     let path = "\{base_path}/directory"

<WORKDIR>/src/fs/mkdir_test.mbt:93:10-93:25:
   | 
   | ///|
   | async test "mkdir recursive concurrent with shared parents" {
93 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let base_path = "_build/recursive_mkdir_concurrent"
   |     group.add_defer(() => @fs.rmdir(base_path, recursive=true))

<WORKDIR>/src/fs/mkdir_test.mbt:96:12-96:27:
   |   @async.with_task_group() <| group => {
   |     let base_path = "_build/recursive_mkdir_concurrent"
   |     group.add_defer(() => @fs.rmdir(base_path, recursive=true))
96 |     @async.with_task_group() <| workers => {
   |            ^^^^^^^^^^^^^^^
   |       for i in 0..<8 {
   |         workers.spawn_bg(() => {

<WORKDIR>/src/fs/named_pipe_test.mbt:58:10-58:25:
   | ///|
   | #cfg(not(platform="windows"))
   | async test "named fifo" {
58 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let path = "_build/named_pipe_test"
   |     if mkfifo(@os_string.encode(path), 0o644) < 0 {

<WORKDIR>/src/fs/watch_test.mbt:496:10-496:25:
    | 
    | ///|
    | async test "watch horizontal swap" {
496 |   @async.with_task_group(group => {
    |          ^^^^^^^^^^^^^^^
    |     let path = "_build/watch_swap_test"
    |     let test_dir = Dir({ "file1": File("abcd"), "file2": File("efgh") })

<WORKDIR>/src/fs/watch_test.mbt:533:10-533:25:
    |   report_child_event~ : Bool,
    | ) -> Array[String] {
    |   let log = []
533 |   @async.with_task_group(group => {
    |          ^^^^^^^^^^^^^^^
    |     let test_dir = Dir({
    |       "outer": Dir({

<WORKDIR>/src/fs/watch_test.mbt:805:10-805:25:
    |   defer @fs.rmdir(path, recursive=true)
    | 
    |   let event_queue = @async.Queue(kind=Unbounded)
805 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let watcher = @fs.Watcher(
    |       watched_path,

<WORKDIR>/src/fs/watch_test.mbt:820:12-820:27:
    |     }
    | 
    |     // 1. multiple events happen within debounce interval
820 |     @async.with_task_group <| group => {
    |            ^^^^^^^^^^^^^^^
    |       group.spawn_bg() <| () => {
    |         @fs.rename("\{watched_path}/file", "\{path}/file")

<WORKDIR>/src/fs/watch_test.mbt:851:12-851:27:
    |     )
    | 
    |     // 3. exceed max interval
851 |     @async.with_task_group <| group => {
    |            ^^^^^^^^^^^^^^^
    |       let start = @async.now()
    |       @fs.rename("\{watched_path}/file", "\{path}/file")

<WORKDIR>/src/group_defer_test.mbt:18:10-18:25:
   | ///|
   | async test "group defer basic" {
   |   let log = StringBuilder()
18 |   @async.with_task_group() <| fn(root) {
   |          ^^^^^^^^^^^^^^^
   |     root.add_defer(() => log <+ "first group defer\n")
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/group_defer_test.mbt:59:12-59:27:
   | async test "group defer error" {
   |   let log = StringBuilder()
   |   let err = @test_util.expect_error_async <| () => {
59 |     @async.with_task_group(fn(root) {
   |            ^^^^^^^^^^^^^^^
   |       root.add_defer(() => log <+ "first group defer\n")
   |       root.spawn_bg() <| () => {

<WORKDIR>/src/group_defer_test.mbt:101:10-101:25:
    | ///|
    | async test "group defer cancelled" {
    |   let log = StringBuilder()
101 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     root.spawn_bg() <| () => {
    |       for _ in 0..<4 {

<WORKDIR>/src/group_defer_test.mbt:109:14-109:29:
    |       }
    |     }
    |     @async.with_timeout_opt(500, () => {
109 |       @async.with_task_group(group => {
    |              ^^^^^^^^^^^^^^^
    |         group.add_defer(() => {
    |           @async.protect_from_cancel() <| () => {

<WORKDIR>/src/group_defer_test.mbt:141:12-141:27:
    | ///|
    | async test "group defer itself failed" {
    |   let err = @test_util.expect_error_async(async fn() -> Unit {
141 |     @async.with_task_group() <| group => {
    |            ^^^^^^^^^^^^^^^
    |       group.add_defer(() => raise Failure("group defer failure #1"))
    |       group.add_defer(() => raise Failure("group defer failure #2"))

<WORKDIR>/src/gzip/gzip_test.mbt:18:10-18:25:
   | ///|
   | #cfg(any(target="native", target="wasm"))
   | async fn node_gzip(mode : String, input : Bytes) -> Bytes {
18 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (stdin, we_write) = @process.write_to_process()
   |     let runner = group.spawn(() => {

<WORKDIR>/src/gzip/gzip_test.mbt:38:10-38:25:
   | #cfg(any(target="native", target="wasm"))
   | async fn encode_with_moonbit(input : Bytes) -> Bytes {
   |   let (r, w) = @io.pipe()
38 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     group.spawn_bg() <| () => {
   |       defer w.close()

<WORKDIR>/src/gzip/gzip_test.mbt:52:10-52:25:
   | #cfg(any(target="native", target="wasm"))
   | async fn decode_with_moonbit(input : Bytes) -> Bytes {
   |   let (r, w) = @io.pipe()
52 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     group.spawn_bg() <| () => {
   |       defer w.close()

<WORKDIR>/src/gzip/gzip_test.mbt:74:10-74:25:
   | 
   | ///|
   | async test "encode decode roundtrip" {
74 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let source_chunks = ["hello ", "gzip ", "world"]
   |     let (compressed_r, compressed_w) = @io.pipe()

<WORKDIR>/src/gzip/gzip_test.mbt:99:10-99:25:
   | 
   | ///|
   | async test "encoder uses valid blocks across large writes" {
99 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let payload = Bytes::makei(70000, i => (i % 251).to_byte())
   |     let (compressed_r, compressed_w) = @io.pipe()

<WORKDIR>/src/gzip/gzip_test.mbt:118:10-118:25:
    | ///|
    | async test "encoder emits output when flushed" {
    |   let log : Array[String] = []
118 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/gzip/gzip_test.mbt:152:10-152:25:
    | ///|
    | async test "decoder yields plain chunks lazily across delayed chunks" {
    |   let log : Array[String] = []
152 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (compressed_r, compressed_w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/gzip/gzip_test.mbt:194:10-194:25:
    | 
    | ///|
    | async test "decoder supports reads smaller than writer chunks" {
194 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (compressed_r, compressed_w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/client_test.mbt:50:10-50:25:
   | ///|
   | async test "request streaming" {
   |   let log = StringBuilder()
50 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let port = test_server(group, log)
   |     async fn fetch_response(client : @http.Client) {

<WORKDIR>/src/http/client_test.mbt:188:10-188:25:
    | #cfg(any(target="native", target="wasm"))
    | async test "user agent" {
    |   let log = StringBuilder()
188 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
    |     let port = server.addr.port()

<WORKDIR>/src/http/client_test.mbt:237:10-237:25:
    | #cfg(any(target="native", target="wasm"))
    | async test "1XX response" {
    |   let log = StringBuilder()
237 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let port = test_server(group, log)
    |     let client = @http.Client("http://127.0.0.1:\{port}")

<WORKDIR>/src/http/parser_trailer_wbtest.mbt:17:10-17:25:
   | 
   | ///|
   | async test "trailer chunked" {
17 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_trailer_wbtest.mbt:78:10-78:25:
   | 
   | ///|
   | async test "trailer fixed length" {
78 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_trailer_wbtest.mbt:112:10-112:25:
    | 
    | ///|
    | async test "trailer close delimited" {
112 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:40:10-40:25:
   | ///|
   | async test "read_request basic" {
   |   let log = StringBuilder()
40 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:69:10-69:25:
   | ///|
   | async test "read_request fixed body" {
   |   let log = StringBuilder()
69 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:100:10-100:25:
    | 
    | ///|
    | async test "read_request fixed body early EOF" {
100 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:126:10-126:25:
    | ///|
    | async test "read_request chunked" {
    |   let log = StringBuilder()
126 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:162:10-162:25:
    | ///|
    | async test "read_request stream" {
    |   let log = StringBuilder()
162 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:212:10-212:25:
    | ///|
    | async test "multiple request" {
    |   let log = StringBuilder()
212 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:273:10-273:25:
    | 
    | ///|
    | async test "empty header value" {
273 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:297:10-297:25:
    | ///|
    | async test "read_response basic" {
    |   let log = StringBuilder()
297 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:328:10-328:25:
    | ///|
    | async test "read_response passthrough fallback (no length headers)" {
    |   let log = StringBuilder()
328 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:365:10-365:25:
    | ///|
    | async test "read_response 204 No Content (no body)" {
    |   let log = StringBuilder()
365 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:402:10-402:25:
    | ///|
    | async test "read_response 304 Not Modified (no body)" {
    |   let log = StringBuilder()
402 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:439:10-439:25:
    | ///|
    | async test "read_response 100 Continue (no body)" {
    |   let log = StringBuilder()
439 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:471:10-471:25:
    | ///|
    | async test "read_response CONNECT 200 (no body, tunnel mode)" {
    |   let log = StringBuilder()
471 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:505:10-505:25:
    | ///|
    | async test "read_response HEAD 200 (no body)" {
    |   let log = StringBuilder()
505 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:558:27-558:42:
    | 
    | ///|
    | async test "gzip split between chunks" {
558 |   let compressed = @async.with_task_group(group => {
    |                           ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:568:10-568:25:
    |     r.read_all().binary()
    |   })
    |   let (r, w) = @io.pipe()
568 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg() <| () => {
    |       defer w.close()

<WORKDIR>/src/http/parser_wbtest.mbt:612:10-612:25:
    |      0x00, 0x00, 0x00,
    |   ]
    |   let (r, w) = @io.pipe()
612 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg() <| () => {
    |       defer w.close()

<WORKDIR>/src/http/parser_wbtest.mbt:640:10-640:25:
    | ///|
    | async test "close-delimited gzip" {
    |   let (r, w) = @io.pipe()
640 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg() <| () => {
    |       defer w.close()

<WORKDIR>/src/http/parser_wbtest.mbt:667:10-667:25:
    | 
    | ///|
    | async test "read_response parse cookie" {
667 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:745:10-745:25:
    | 
    | ///|
    | async test "read_response ignores malformed Set-Cookie" {
745 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:774:10-774:25:
    | 
    | ///|
    | async test "chunk extension" {
774 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:804:10-804:25:
    | 
    | ///|
    | async test "fixed length early EOF" {
804 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:829:10-829:25:
    | 
    | ///|
    | async test "chunked early EOF: within chunk" {
829 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/http/parser_wbtest.mbt:854:10-854:25:
    | 
    | ///|
    | async test "chunked early EOF: chunk boundary" {
854 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/http/proxy_test.mbt:18:10-18:25:
   | ///|
   | async test "passthrough mode" {
   |   let log = []
18 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @socket.TcpServer(@socket.Addr::parse("127.0.0.1:0"))
   |     let server_addr = server.addr

<WORKDIR>/src/http/proxy_test.mbt:55:10-55:25:
   | 
   | ///|
   | async test "passthrough mode remaining data" {
55 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @socket.TcpServer(@socket.Addr::parse("127.0.0.1:0"))
   |     let server_addr = server.addr

<WORKDIR>/src/http/proxy_test.mbt:111:10-111:25:
    |   log.push("proxy server: connected to \{request.path} successfully")
    |   conn..send_response(200, "OK").end_response()
    |   conn.enter_passthrough_mode()
111 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg(() => conn.write_reader(client))
    |     group.spawn_bg(() => client.write_reader(conn))

<WORKDIR>/src/http/proxy_test.mbt:120:10-120:25:
    | ///|
    | async test "proxied https request" {
    |   let log = []
120 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
    |     let port = server.addr.port()

<WORKDIR>/src/http/proxy_test.mbt:142:10-142:25:
    | ///|
    | async test "proxied http request" {
    |   let log = []
142 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
    |     let port = server.addr.port()

<WORKDIR>/src/http/proxy_test.mbt:168:10-168:25:
    |   let proxy_server_addr = proxy_server.addr
    |   let server = @socket.TcpServer(@socket.Addr::parse("127.0.0.1:0"))
    |   let port = server.addr.port()
168 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg(no_wait=true) <| () => {
    |       proxy_server.run_forever() <| ((req, body, conn) => {

<WORKDIR>/src/http/proxy_test.mbt:209:10-209:25:
    | async test "proxy error" {
    |   let proxy_server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
    |   let port = proxy_server.addr.port()
209 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg(no_wait=true) <| () => {
    |       proxy_server.run_forever() <| ((_, _, conn) => {

<WORKDIR>/src/http/proxy_test.mbt:237:10-237:25:
    | 
    | ///|
    | async test "proxy at an IPv6 address" {
237 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let proxy = @socket.TcpServer(@socket.Addr::parse("[::1]:0"))
    |     let proxy_port = proxy.addr.port()

<WORKDIR>/src/http/request_test.mbt:29:10-29:25:
   | 
   | ///|
   | async test "request cancel handshake" {
29 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let port = non_responding_tcp_server(group)
   |     let result = @async.with_timeout_opt(250) <| () => {

<WORKDIR>/src/http/request_test.mbt:42:10-42:25:
   | ///|
   | async test "request cancel wait response header" {
   |   let log = StringBuilder()
42 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let port = test_server(group, log)
   |     let result = @async.with_timeout_opt(250) <| () => {

<WORKDIR>/src/http/request_test.mbt:55:10-55:25:
   | ///|
   | async test "request cancel wait response body" {
   |   let log = StringBuilder()
55 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let port = test_server(group, log)
   |     let result = @async.with_timeout_opt(250) <| () => {

<WORKDIR>/src/http/request_test.mbt:70:10-70:25:
   | async test "manual Accept-Encoding" {
   |   let log = []
   |   let test_server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
70 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     group.spawn_bg(no_wait=true) <| () => {
   |       test_server.run_forever() <| ((req, _body, conn) => {

<WORKDIR>/src/http/request_test.mbt:98:10-98:25:
   | ///|
   | #cfg(any(target="native", target="wasm"))
   | async test "request to an IPv6 address" {
98 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @http.Server(@socket.Addr::parse("[::1]:0"))
   |     group.spawn_bg(no_wait=true) <| () => {

<WORKDIR>/src/http/request_test.mbt:116:10-116:25:
    | ///|
    | #cfg(any(target="native", target="wasm"))
    | async test "toplevel helpers support explicit `Content-Length`" {
116 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
    |     let port = server.addr.port()

<WORKDIR>/src/http/send_wbtest.mbt:17:10-17:25:
   | 
   | ///|
   | async test "send_request basic" {
17 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:44:10-44:25:
   | 
   | ///|
   | async test "CONNECT uses request target as Host" {
44 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:71:10-71:25:
   | 
   | ///|
   | async test "send_request stream" {
71 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:309:10-309:25:
    | 
    | ///|
    | async test "send_request stream2" {
309 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:348:10-348:25:
    | 
    | ///|
    | async test "send invalid header" {
348 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:379:10-379:25:
    | 
    | ///|
    | async test "send fixed length" {
379 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:622:10-622:25:
    | 
    | ///|
    | async test "sender fixed length large write" {
622 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     // 16K, larger than the builtin send buffer

<WORKDIR>/src/http/send_wbtest.mbt:653:10-653:25:
    | 
    | ///|
    | async test "sender write incorrect length" {
653 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     group.spawn_bg(no_wait=true) <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:679:10-679:25:
    | 
    | ///|
    | async test "sender write_reader incorrect length" {
679 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     group.spawn_bg(no_wait=true) <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:705:10-705:25:
    | 
    | ///|
    | async test "sender end_body incorrect length" {
705 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     group.spawn_bg(no_wait=true) <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:747:10-747:25:
    |     ),
    |     Cookie("Cookie4", "value four", extensions=["ExtNoArg", "ExtWithArg=xxx"]),
    |   ]
747 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:780:10-780:25:
    | 
    | ///|
    | async test "send_request empty body" {
780 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:819:10-819:25:
    | 
    | ///|
    | async test "send_response empty body" {
819 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:888:10-888:25:
    | 
    | ///|
    | async test "sender persistent header" {
888 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:913:10-913:25:
    | 
    | ///|
    | async test "HEAD response with Content-Length" {
913 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:943:10-943:25:
    | 
    | ///|
    | async test "HEAD response with non-empty body" {
943 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/send_wbtest.mbt:965:10-965:25:
    | 
    | ///|
    | async test "reject header injection" {
965 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/http/server_test.mbt:17:10-17:25:
   | 
   | ///|
   | async test "do not reuse passthrough connection" {
17 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
   |     let port = server.addr.port()

<WORKDIR>/src/internal/coroutine/pause_test.mbt:19:12-19:27:
   | test "coroutine ping-pong" {
   |   let log = StringBuilder()
   |   let coro = @coroutine.spawn(() => {
19 |     @async.with_task_group(group => {
   |            ^^^^^^^^^^^^^^^
   |       group.spawn_bg() <| () => {
   |         log <+ "ping\n"

<WORKDIR>/src/internal/event_loop/starvation_test.mbt:18:10-18:25:
   | ///|
   | async test "starvation" {
   |   let log = []
18 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     group.spawn_bg() <| () => {
   |       @async.sleep(50)

<WORKDIR>/src/io/README.mbt.md:27:10-27:25:
   | ```moonbit check
   | ///|
   | async test "quick start pipeline" {
27 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     // Create a pair of connected endpoints that speak the Reader/Writer protocols.
   |     // Data written to the write end (`writer`) can be read from the read end (`reader`)

<WORKDIR>/src/io/README.mbt.md:66:10-66:25:
   | ```moonbit check
   | ///|
   | async test "data as binary" {
66 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     defer r.close()

<WORKDIR>/src/io/README.mbt.md:82:10-82:25:
   | 
   | ///|
   | async test "data as text" {
82 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     defer r.close()

<WORKDIR>/src/io/README.mbt.md:98:10-98:25:
   | 
   | ///|
   | async test "data as json" {
98 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     defer r.close()

<WORKDIR>/src/io/README.mbt.md:130:10-130:25:
    | ```moonbit check
    | ///|
    | async test "read from reader" {
130 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     // Create connected endpoints. `r` is a Reader, `w` is a Writer.
    |     let (r, w) = @io.pipe()

<WORKDIR>/src/io/README.mbt.md:153:10-153:25:
    | 
    | ///|
    | async test "read_exactly - read exact number of bytes" {
153 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     defer r.close()

<WORKDIR>/src/io/README.mbt.md:171:10-171:25:
    | 
    | ///|
    | async test "read_some - read next chunk of data" {
171 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     defer r.close()

<WORKDIR>/src/io/README.mbt.md:216:10-216:25:
    | 
    | ///|
    | async test "read_all - read entire content" {
216 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     defer r.close()

<WORKDIR>/src/io/README.mbt.md:232:10-232:25:
    | 
    | ///|
    | async test "read_all large data" {
232 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     defer r.close()

<WORKDIR>/src/io/README.mbt.md:246:10-246:25:
    | 
    | ///|
    | async test "drop - advance stream by discarding data" {
246 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     defer r.close()

<WORKDIR>/src/io/README.mbt.md:263:10-263:25:
    | 
    | ///|
    | async test "read_until - read text from stream until a separator is found" {
263 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     defer r.close()

<WORKDIR>/src/io/README.mbt.md:367:10-367:25:
    | ```moonbit check
    | ///|
    | async test "write to writer" {
367 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     defer r.close()

<WORKDIR>/src/io/README.mbt.md:385:10-385:25:
    | 
    | ///|
    | async test "write_once - single write operation" {
385 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     defer r.close()

<WORKDIR>/src/io/README.mbt.md:402:10-402:25:
    | 
    | ///|
    | async test "write large data" {
402 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg(() => {

<WORKDIR>/src/io/README.mbt.md:420:10-420:25:
    | ///|
    | async test "write_reader - copy from reader to writer" {
    |   let log = StringBuilder()
420 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r1, w1) = @io.pipe()
    |     let (r2, w2) = @io.pipe()

<WORKDIR>/src/io/README.mbt.md:465:10-465:25:
    | 
    | ///|
    | async test "write string" {
465 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     defer r.close()

<WORKDIR>/src/io/README.mbt.md:488:10-488:25:
    | ///|
    | async test "BufferedWriter - basic buffering" {
    |   let log = StringBuilder()
488 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     root.spawn_bg(() => {

<WORKDIR>/src/io/README.mbt.md:526:10-526:25:
    | 
    | ///|
    | async test "BufferedWriter::new with custom size" {
526 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     defer r.close()

<WORKDIR>/src/io/README.mbt.md:544:10-544:25:
    | 
    | ///|
    | async test "BufferedWriter::flush - commit buffered data" {
544 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     defer r.close()

<WORKDIR>/src/io/README.mbt.md:564:10-564:25:
    | ///|
    | async test "BufferedWriter::write_reader - buffered copy" {
    |   let log = StringBuilder()
564 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r1, w1) = @io.pipe()
    |     let (r2, w2) = @io.pipe()

<WORKDIR>/src/io/buffered_writer_test.mbt:18:10-18:25:
   | ///|
   | async test "BufferedWriter" {
   |   let log = StringBuilder()
18 |   @async.with_task_group() <| fn(root) {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/io/buffered_writer_test.mbt:56:10-56:25:
   | ///|
   | async test "BufferedWriter::write_reader" {
   |   let log = StringBuilder()
56 |   @async.with_task_group() <| fn(root) {
   |          ^^^^^^^^^^^^^^^
   |     let (r1, w1) = @io.pipe()
   |     let (r2, w2) = @io.pipe()

<WORKDIR>/src/io/pipe_test.mbt:18:10-18:25:
   | ///|
   | async test "PipeRead blocked cancellation safety" {
   |   let (r, w) = @io.pipe()
18 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let reader = group.spawn() <| () => {
   |       defer r.close()

<WORKDIR>/src/io/pipe_test.mbt:40:10-40:25:
   | ///|
   | async test "PipeWrite blocked cancellation safety" {
   |   let (r, w) = @io.pipe()
40 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let writer = group.spawn() <| () => {
   |       defer w.close()

<WORKDIR>/src/io/pipe_test.mbt:67:10-67:25:
   | ///|
   | async test "PipeRead immediate cancellation safety" {
   |   let (r, w) = @io.pipe()
67 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let reader = group.spawn() <| () => {
   |       defer r.close()

<WORKDIR>/src/io/pipe_test.mbt:88:10-88:25:
   | ///|
   | async test "PipeWrite immediate cancellation safety" {
   |   let (r, w) = @io.pipe()
88 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let writer = group.spawn() <| () => {
   |       defer w.close()

<WORKDIR>/src/io/read_all_test.mbt:32:10-32:25:
   | ///|
   | async test "read_all basic" {
   |   let log = StringBuilder()
32 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     defer r.close()

<WORKDIR>/src/io/read_all_test.mbt:42:10-42:25:
   | 
   | ///|
   | async test "read_all large data" {
42 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     defer r.close()

<WORKDIR>/src/io/read_some_test.mbt:18:10-18:25:
   | ///|
   | async test "read_some basic" {
   |   let log = StringBuilder()
18 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     defer r.close()

<WORKDIR>/src/io/read_some_test.mbt:43:10-43:25:
   | ///|
   | async test "read_some length limit 1" {
   |   let log = StringBuilder()
43 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     defer r.close()

<WORKDIR>/src/io/read_some_test.mbt:71:10-71:25:
   | ///|
   | async test "read_some length limit 2" {
   |   let log = StringBuilder()
71 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     defer r.close()

<WORKDIR>/src/io/read_some_test.mbt:98:10-98:25:
   | ///|
   | async test "read_some length limit 3" {
   |   let log = StringBuilder()
98 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     defer r.close()

<WORKDIR>/src/io/read_some_test.mbt:123:10-123:25:
    | 
    | ///|
    | async test "read_some returned chunks remain stable" {
123 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let first_expected = Bytes::make(1024, b'a')
    |     let second_expected = Bytes::make(1024, b'b')

<WORKDIR>/src/io/writer_test.mbt:17:10-17:25:
   | 
   | ///|
   | async test "write large data" {
17 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @io.pipe()
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/io/writer_test.mbt:34:10-34:25:
   | ///|
   | async test "write reader" {
   |   let log = StringBuilder()
34 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r1, w1) = @io.pipe()
   |     let (r2, w2) = @io.pipe()

<WORKDIR>/src/io/writer_test.mbt:111:10-111:25:
    | 
    | ///|
    | async test "write_string" {
111 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @io.pipe()
    |     defer r.close()

<WORKDIR>/src/lazy_init_test.mbt:112:23-112:38:
    |       Some(_) => log.push("lazy init completed at tick \{current_tick()}")
    |     }
    |   })
112 |   let result = @async.with_task_group(group => {
    |                       ^^^^^^^^^^^^^^^
    |     group.spawn_bg() <| () => {
    |       x.wait()

<WORKDIR>/src/lazy_init_test.mbt:140:10-140:25:
    |       Some(_) => log.push("lazy init completed at tick \{current_tick()}")
    |     }
    |   })
140 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg() <| () => {
    |       debug_inspect(

<WORKDIR>/src/mutex_test.mbt:18:10-18:25:
   | ///|
   | async test "mutex basic" {
   |   let log = []
18 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let mutex = @async.Mutex()
   |     for i in 0..<3 {

<WORKDIR>/src/mutex_test.mbt:42:10-42:25:
   | 
   | ///|
   | async test "mutex cancellation" {
42 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let mutex = @async.Mutex()
   |     group.spawn_bg() <| () => {

<WORKDIR>/src/mutex_test.mbt:63:10-63:25:
   | ///|
   | async test "mutex cancellation no_swallow" {
   |   let log = []
63 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let mutex = @async.Mutex()
   |     mutex.acquire()

<WORKDIR>/src/mutex_test.mbt:82:10-82:25:
   | ///|
   | async test "mutex fairness" {
   |   let log = []
82 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let mutex = @async.Mutex()
   |     group.spawn_bg() <| () => {

<WORKDIR>/src/no_wait_test.mbt:18:10-18:25:
   | ///|
   | async test "no_wait cancelled" {
   |   let buf = StringBuilder()
18 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg(no_wait=true) <| () => {
   |       match @async.handle_cancellation(() => @async.sleep(1000)) {

<WORKDIR>/src/no_wait_test.mbt:41:10-41:25:
   | ///|
   | async test "no_wait normal exit" {
   |   let buf = StringBuilder()
41 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg(no_wait=true) <| () => {
   |       match @async.handle_cancellation(() => @async.sleep(100)) {

<WORKDIR>/src/pipe/read_exactly_test.mbt:22:10-22:25:
   |     buf..write_string(msg).write_char('\n')
   |   }
   | 
22 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @pipe.pipe()
   |     // reader

<WORKDIR>/src/pipe/read_exactly_test.mbt:64:11-64:26:
   |     buf..write_string(msg).write_char('\n')
   |   }
   | 
64 |   (@async.with_task_group() <| root => {
   |           ^^^^^^^^^^^^^^^
   |     let (r, w) = @pipe.pipe()
   |     // reader

<WORKDIR>/src/process/README.mbt.md:38:10-38:25:
   | ///|
   | #cfg(all(target="native", not(platform="windows")))
   | async test "spawn command in background" {
38 |   @async.with_task_group(group => {
   |          ^^^^^^^^^^^^^^^
   |     let process = @process.spawn(group, "sh", ["-c", "sleep 0.5; exit 42"])
   |     // do other stuff while the process is running in the background

<WORKDIR>/src/process/README.mbt.md:141:10-141:25:
    | ///|
    | #cfg(all(target="native", not(platform="windows")))
    | async test "read from process with pipe" {
141 |   @async.with_task_group(group => {
    |          ^^^^^^^^^^^^^^^
    |     let (reader, writer) = @process.read_from_process()
    |     defer reader.close()

<WORKDIR>/src/process/README.mbt.md:159:10-159:25:
    | ///|
    | #cfg(all(target="native", not(platform="windows")))
    | async test "write to process with pipe" {
159 |   @async.with_task_group(group => {
    |          ^^^^^^^^^^^^^^^
    |     let (cat_read, we_write) = @process.write_to_process()
    |     let (we_read, cat_write) = @process.read_from_process()

<WORKDIR>/src/process/README.mbt.md:192:10-192:25:
    | ///|
    | #cfg(all(target="native", not(platform="windows")))
    | async test "redirect input from file" {
192 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let input_file = "_build/process_test_input.txt"
    |     @fs.write_file(input_file, "file content")

<WORKDIR>/src/process/README.mbt.md:215:10-215:25:
    | ///|
    | #cfg(all(target="native", not(platform="windows")))
    | async test "redirect output to file" {
215 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let output_file = "_build/process_test_output.txt"
    |     root.add_defer(() => @fs.remove(output_file))

<WORKDIR>/src/process/README.mbt.md:238:10-238:25:
    | ///|
    | #cfg(all(target="native", not(platform="windows")))
    | async test "file to file redirection" {
238 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let input_file = "_build/process_redirect_in.txt"
    |     let output_file = "_build/process_redirect_out.txt"

<WORKDIR>/src/process/README.mbt.md:391:10-391:25:
    | ///|
    | #cfg(all(target="native", not(platform="windows")))
    | async test "merge stdout and stderr" {
391 |   @async.with_task_group(group => {
    |          ^^^^^^^^^^^^^^^
    |     let (reader, writer) = @process.read_from_process()
    |     defer reader.close()

<WORKDIR>/src/process/README.mbt.md:416:10-416:25:
    | ///|
    | #cfg(all(target="native", not(platform="windows")))
    | async test "multiple processes to one pipe" {
416 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     let (reader, writer) = @process.read_from_process(shared=true)
    |     root.spawn_bg(no_wait=true, () => {

<WORKDIR>/src/process/README.mbt.md:424:12-424:27:
    |       inspect(output.contains("first"), content="true")
    |       inspect(output.contains("second"), content="true")
    |     })
424 |     @async.with_task_group(group => {
    |            ^^^^^^^^^^^^^^^
    |       // The write must be manually closed after all children process are spawned
    |       // in the shared case

<WORKDIR>/src/process/basic_test.mbt:18:10-18:25:
   | 
   | ///|
   | async test "basic_ls" {
18 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     defer r.close()

<WORKDIR>/src/process/basic_test.mbt:44:10-44:25:
   | ///|
   | async test "basic_cat" {
   |   let cat = cat.wait()
44 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (cat_read, we_write) = @process.write_to_process()
   |     let (we_read, cat_write) = @process.read_from_process()

<WORKDIR>/src/process/cancel_test.mbt:20:10-20:25:
   | async test "cancel process" {
   |   let test_prog = sleep_prog.wait()
   |   let log = StringBuilder()
20 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     let task = root.spawn(() => {

<WORKDIR>/src/process/cancel_test.mbt:58:10-58:25:
   | ///|
   | async test "cancel process timeout" {
   |   let test_prog = sleep_prog.wait()
58 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     let task = root.spawn(() => {

<WORKDIR>/src/process/cancel_test.mbt:94:10-94:25:
   | ///|
   | async test "cancel process hard" {
   |   let test_prog = sleep_prog.wait()
94 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     let task = root.spawn(() => {

<WORKDIR>/src/process/cancel_test.mbt:123:10-123:25:
    | ///|
    | async test "orphan process" {
    |   let log = StringBuilder()
123 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (r, w) = @process.read_from_process()
    |     let task = root.spawn(() => {

<WORKDIR>/src/process/cwd_test.mbt:18:10-18:25:
   | 
   | ///|
   | async test "set cwd" {
18 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     // FIXME(upstram): missing codelens here
   |     guard! @env.current_dir() is Some(prev_cwd)

<WORKDIR>/src/process/env_test.mbt:18:10-18:25:
   | 
   | ///|
   | async test "set_env" {
18 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     defer r.close()

<WORKDIR>/src/process/env_test.mbt:36:10-36:25:
   | ///|
   | async test "set_env no inherit" {
   |   let test_prog = dump_env_prog.wait()
36 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     defer r.close()

<WORKDIR>/src/process/env_test.mbt:68:10-68:25:
   | ///|
   | async test "set_env empty no inherit" {
   |   let test_prog = dump_env_prog.wait()
68 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     defer r.close()

<WORKDIR>/src/process/helper_test.mbt:60:10-60:25:
   | ///|
   | async test "collect_output blocked" {
   |   let test_prog = cat.wait()
60 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (cat_read, we_write) = @process.write_to_process()
   |     group.spawn_bg() <| () => {

<WORKDIR>/src/process/process.mbt:154:16-154:31:
    |   match @async.handle_cancellation(() => process.wait_pid(context~)) {
    |     None => {
    |       let ret = @async.protect_from_cancel() <| () => {
154 |         @async.with_task_group() <| group => {
    |                ^^^^^^^^^^^^^^^
    |           group.spawn_bg(no_wait=true, () => cancel_handler(pid))
    |           process.wait_pid(context~)

<WORKDIR>/src/process/process.mbt:245:18-245:33:
    |     match @async.handle_cancellation(() => process.wait_pid(context~)) {
    |       None =>
    |         @async.protect_from_cancel() <| () => {
245 |           @async.with_task_group() <| group => {
    |                  ^^^^^^^^^^^^^^^
    |             group.spawn_bg(no_wait=true, () => cancel_handler(pid))
    |             process.wait_pid(context~)

<WORKDIR>/src/process/process.mbt:272:10-272:25:
    |   no_console_window? : Bool,
    | ) -> (Int32, &@io.Data) {
    |   let (r, w) = read_from_process()
272 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     defer r.close()
    |     let exit_code = group.spawn(() => {

<WORKDIR>/src/process/process.mbt:308:10-308:25:
    |   no_console_window? : Bool,
    | ) -> (Int32, &@io.Data) {
    |   let (r, w) = read_from_process()
308 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     defer r.close()
    |     let exit_code = group.spawn(() => {

<WORKDIR>/src/process/process.mbt:345:10-345:25:
    | ) -> (Int32, &@io.Data, &@io.Data) {
    |   let (r_out, w_out) = read_from_process()
    |   let (r_err, w_err) = read_from_process()
345 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let exit_code = group.spawn(() => {
    |       run(

<WORKDIR>/src/process/process.mbt:387:10-387:25:
    |   no_console_window? : Bool,
    | ) -> (Int32, &@io.Data) {
    |   let (r, w) = read_from_process()
387 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     defer r.close()
    |     let exit_code = group.spawn(() => {

<WORKDIR>/src/process/redirect_test.mbt:18:10-18:25:
   | 
   | ///|
   | async test "merge multiple" {
18 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process(shared=true)
   |     root.spawn_bg(no_wait=true) <| () => {

<WORKDIR>/src/process/redirect_test.mbt:24:12-24:27:
   |       defer r.close()
   |       inspect(r.read_all().text(), content="abcdefgh")
   |     }
24 |     @async.with_task_group() <| group => {
   |            ^^^^^^^^^^^^^^^
   |       defer w.close()
   |       @process.spawn(group, shell, ["-c", "\{write_stdout} abcd"], stdout=w, extra_env={

<WORKDIR>/src/process/redirect_test.mbt:45:10-45:25:
   | ///|
   | async test "redirect to file" {
   |   let cat = cat.wait()
45 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let input_file = "_build/process_redirect_test_in.txt"
   |     let output_file = "_build/process_redirect_test_out.txt"

<WORKDIR>/src/process/redirect_test.mbt:63:10-63:25:
   | 
   | ///|
   | async test "merge multiple to file" {
63 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let output_file = "_build/process_redirect_merge_multiple_test_out.txt"
   |     root.add_defer(() => @fs.remove(output_file))

<WORKDIR>/src/process/redirect_test.mbt:67:12-67:27:
   |     let output_file = "_build/process_redirect_merge_multiple_test_out.txt"
   |     root.add_defer(() => @fs.remove(output_file))
   |     let w = @process.redirect_to_file(output_file, shared=true)
67 |     @async.with_task_group <| group => {
   |            ^^^^^^^^^^^^^^^
   |       defer w.close()
   |       let _ = @process.spawn(

<WORKDIR>/src/process/redirect_test.mbt:95:10-95:25:
   | 
   | ///|
   | async test "merge stdout and stderr" {
95 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     defer r.close()

<WORKDIR>/src/process/redirect_test.mbt:111:10-111:25:
    | 
    | ///|
    | async test "merge stdout and stderr to file" {
111 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let output_file = "_build/process_redirect_merge_test_out.txt"
    |     group.add_defer(() => @fs.remove(output_file))

<WORKDIR>/src/process/redirect_test.mbt:132:10-132:25:
    | 
    | ///|
    | async test "pipe" {
132 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let cat = cat.wait()
    |     let (r1, w1) = @process.write_to_process()

<WORKDIR>/src/process/spawn_in_group_test.mbt:18:10-18:25:
   | ///|
   | async test "spawn_in_group wait" {
   |   let sleep = sleep_prog.wait()
18 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let proc = @process.spawn(group, sleep, ["500"])
   |     group.add_defer(() => debug_inspect(proc.try_wait(), content="Some(0)"))

<WORKDIR>/src/process/spawn_in_group_test.mbt:27:10-27:25:
   | ///|
   | async test "spawn_in_group cancel" {
   |   let sleep = sleep_prog.wait()
27 |   @async.with_task_group() <| outer => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     outer.spawn_bg() <| () => {

<WORKDIR>/src/process/spawn_in_group_test.mbt:33:12-33:27:
   |       defer r.close()
   |       inspect(r.read_all().text().trim(), content="received termination signal")
   |     }
33 |     @async.with_task_group() <| inner => {
   |            ^^^^^^^^^^^^^^^
   |       let _ = @process.spawn(inner, sleep, ["10000"], stdout=w, no_wait=true)
   |       @async.sleep(300)

<WORKDIR>/src/process/spawn_in_group_test.mbt:43:10-43:25:
   | ///|
   | async test "Process::wait" {
   |   let sleep = sleep_prog.wait()
43 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     let child = @process.spawn(group, sleep, stdout=w, [

<WORKDIR>/src/process/spawn_in_group_test.mbt:68:10-68:25:
   | ///|
   | async test "Process::try_wait" {
   |   let sleep = sleep_prog.wait()
68 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     let child = @process.spawn(group, sleep, stdout=w, [

<WORKDIR>/src/process/spawn_in_group_test.mbt:89:10-89:25:
   | async test "Process::cancel" {
   |   let sleep = sleep_prog.wait()
   |   let t0 = @async.now()
89 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     let child = @process.spawn(group, sleep, stdout=w, ["10000"])

<WORKDIR>/src/process/wait_test.mbt:20:10-20:25:
   | async test "basic wait" {
   |   let log = StringBuilder()
   |   let test_prog = sleep_prog.wait()
20 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg() <| () => {
   |       for i in 0..<2 {

<WORKDIR>/src/process/wait_test.mbt:51:10-51:25:
   | async test "wait_pid" {
   |   let log = StringBuilder()
   |   let test_prog = sleep_prog.wait()
51 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     group.spawn_bg() <| () => {
   |       for _ in 0..<2 {

<WORKDIR>/src/process/wait_test.mbt:102:26-102:41:
    | async test "signal exit code" {
    |   guard !(@event_loop.platform is Windows) else {  }
    |   let sleep = sleep_prog.wait()
102 |   let exit_code = @async.with_task_group <| group => {
    |                          ^^^^^^^^^^^^^^^
    |     let proc = @process.spawn(group, sleep, ["1000", "-use-default-handler"])
    |     group.spawn_bg(no_wait=true) <| () => {

<WORKDIR>/src/protect_from_cancel_test.mbt:18:10-18:25:
   | ///|
   | async test "protect_from_cancel" {
   |   let log = StringBuilder()
18 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg() <| () => {
   |       @async.protect_from_cancel <| () => {

<WORKDIR>/src/protect_from_cancel_test.mbt:56:10-56:25:
   | ///|
   | async test "protect_from_cancel wait" {
   |   let log = StringBuilder()
56 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg() <| () => {
   |       @async.sleep(200)

<WORKDIR>/src/protect_from_cancel_test.mbt:63:12-63:27:
   |       @async.sleep(200)
   |       log <+ "400ms tick\n"
   |     }
63 |     @async.with_task_group(group => {
   |            ^^^^^^^^^^^^^^^
   |       group.spawn_bg() <| () => {
   |         @async.sleep(300)

<WORKDIR>/src/protect_from_cancel_test.mbt:94:10-94:25:
   | ///|
   | async test "protect_from_cancel with_timeout" {
   |   let log = StringBuilder()
94 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg() <| () => {
   |       @async.sleep(200)

<WORKDIR>/src/protect_from_cancel_test.mbt:127:14-127:29:
    |   let log = StringBuilder()
    |   let result : Error = @test_util.expect_error_async <| () => {
    |     (
127 |       @async.with_task_group(root => {
    |              ^^^^^^^^^^^^^^^
    |         root.spawn_bg() <| () => {
    |           @async.sleep(200)

<WORKDIR>/src/protect_from_cancel_test.mbt:158:10-158:25:
    | ///|
    | async test "protect_from_cancel nested1" {
    |   let log = StringBuilder()
158 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     root.spawn_bg() <| () => {
    |       @async.sleep(200)

<WORKDIR>/src/protect_from_cancel_test.mbt:191:10-191:25:
    | ///|
    | async test "protect_from_cancel nested2" {
    |   let log = StringBuilder()
191 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     root.spawn_bg() <| () => {
    |       @async.sleep(200)

<WORKDIR>/src/protect_from_cancel_test.mbt:230:10-230:25:
    | ///|
    | async test "protect_from_cancel in cancellation handler" {
    |   let log = StringBuilder()
230 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     root.spawn_bg(no_wait=true) <| () => {
    |       match @async.handle_cancellation(() => @async.sleep(400)) {

<WORKDIR>/src/protect_from_cancel_test.mbt:260:10-260:25:
    | ///|
    | async test "cancel while scheduled" {
    |   let log = StringBuilder()
260 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     root.spawn_bg() <| () => {
    |       for _ in 0..<2 {

<WORKDIR>/src/protect_from_cancel_test.mbt:303:10-303:25:
    | ///|
    | async test "error in async cancel" {
    |   let log = StringBuilder()
303 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     root.spawn_bg() <| () => {
    |       for _ in 0..<2 {

<WORKDIR>/src/protect_from_cancel_test.mbt:310:12-310:27:
    |         log <+ "tick\n"
    |       }
    |     }
310 |     @async.with_task_group(group => {
    |            ^^^^^^^^^^^^^^^
    |       group.spawn_bg(no_wait=true, allow_failure=true) <| () => {
    |         errdefer {

<WORKDIR>/src/raw_fd/raw_fd_test.mbt:25:10-25:25:
   |   )
   |   assert_true(@event_loop.kind_of_fd(r, context="kind_of_fd") is Pipe)
   |   assert_true(@event_loop.kind_of_fd(w, context="kind_of_fd") is Pipe)
25 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     group.spawn_bg() <| () => {
   |       let r = @raw_fd.RawFd(r)

<WORKDIR>/src/raw_fd/raw_fd_test.mbt:67:10-67:25:
   |   )
   |   assert_true(@event_loop.kind_of_fd(r, context="kind_of_fd") is Pipe)
   |   assert_true(@event_loop.kind_of_fd(w, context="kind_of_fd") is Pipe)
67 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     group.spawn_bg() <| () => {
   |       let r = @raw_fd.RawFdStream(r)

<WORKDIR>/src/raw_fd/raw_fd_test.mbt:156:10-156:25:
    |   let log = []
    |   let server = @socket.UdpServer(@socket.Addr::parse("127.0.0.1:0"))
    |   let port = server.addr.port()
156 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg(no_wait=true) <| () => {
    |       defer server.close()

<WORKDIR>/src/return_immediately_test.mbt:17:10-17:25:
   | 
   | ///|
   | async test "return_immediately basic" {
17 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg() <| () => {
   |       @async.sleep(200)

<WORKDIR>/src/return_immediately_test.mbt:28:10-28:25:
   | 
   | ///|
   | async test "return_immediately nested" {
28 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg() <| () => { @async.sleep(300) }
   |     @async.with_task_group() <| fn(group) {

<WORKDIR>/src/return_immediately_test.mbt:30:12-30:27:
   | async test "return_immediately nested" {
   |   @async.with_task_group(root => {
   |     root.spawn_bg() <| () => { @async.sleep(300) }
30 |     @async.with_task_group() <| fn(group) {
   |            ^^^^^^^^^^^^^^^
   |       group.spawn_bg() <| () => {
   |         @async.sleep(200)

<WORKDIR>/src/return_immediately_test.mbt:44:12-44:27:
   | async test "return_immediately error on cancel" {
   |   let log = StringBuilder()
   |   let err = @test_util.expect_error_async <| () => {
44 |     @async.with_task_group(root => {
   |            ^^^^^^^^^^^^^^^
   |       root.spawn_bg() <| () => {
   |         @async.sleep(200)

<WORKDIR>/src/return_immediately_test.mbt:73:10-73:25:
   | ///|
   | async test "return_immediately recursive cancel" {
   |   let log = []
73 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     group.spawn_bg() <| () => {
   |       @async.sleep(100)

<WORKDIR>/src/return_immediately_test.mbt:78:12-78:27:
   |       @async.sleep(100)
   |       log.push("100ms tick")
   |     }
78 |     @async.with_task_group <| group => {
   |            ^^^^^^^^^^^^^^^
   |       assert_true(
   |         @async.handle_cancellation(() => group.return_immediately(())) is None,

<WORKDIR>/src/return_immediately_test.mbt:93:10-93:25:
   | ///|
   | async test "return_immediately called outside" {
   |   let log = []
93 |   @async.with_task_group() <| outer => {
   |          ^^^^^^^^^^^^^^^
   |     outer.spawn_bg() <| () => {
   |       @async.sleep(100)

<WORKDIR>/src/return_immediately_test.mbt:98:12-98:27:
   |       @async.sleep(100)
   |       log.push("100ms tick")
   |     }
98 |     @async.with_task_group(inner => {
   |            ^^^^^^^^^^^^^^^
   |       outer.spawn_bg(() => inner.return_immediately(()))
   |     })

<WORKDIR>/src/semaphore/README.mbt.md:44:10-44:25:
   | async test "mutex serializes access" {
   |   let mutex = @semaphore.Semaphore(1)
   |   let log = []
44 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     for i in 0..<3 {
   |       group.spawn_bg() <| () => {

<WORKDIR>/src/semaphore/README.mbt.md:85:10-85:25:
   |   let limit = @semaphore.Semaphore(3)
   |   let mut active = 0
   |   let mut peak = 0
85 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     for _ in 0..<8 {
   |       group.spawn_bg() <| () => {

<WORKDIR>/src/semaphore/README.mbt.md:129:10-129:25:
    |   // size 1, but starts empty — acquire blocks until release().
    |   let ready = @semaphore.Semaphore(1, initial_value=0)
    |   let log = []
129 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg() <| () => {
    |       log.push("waiter: parking")

<WORKDIR>/src/semaphore/README.mbt.md:164:10-164:25:
    |   let n = 3
    |   let done = @semaphore.Semaphore(n, initial_value=0)
    |   let log = []
164 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     for i in 0..<n {
    |       group.spawn_bg() <| () => {

<WORKDIR>/src/semaphore/README.mbt.md:233:10-233:25:
    |   let sem = @semaphore.Semaphore(1)
    |   sem.acquire() // main holds the permit
    |   let log = []
233 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     // Task A starts waiting at ~0 ms.
    |     group.spawn_bg() <| () => {

<WORKDIR>/src/semaphore/semaphore_test.mbt:18:10-18:25:
   | ///|
   | async test "semaphore mutex" {
   |   let log = StringBuilder()
18 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let semaphore = @semaphore.Semaphore(1)
   |     for i in 0..<3 {

<WORKDIR>/src/semaphore/semaphore_test.mbt:51:10-51:25:
   | ///|
   | async test "semaphore multiple value" {
   |   let log = StringBuilder()
51 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let semaphore = @semaphore.Semaphore(2)
   |     for i in 0..<6 {

<WORKDIR>/src/semaphore/semaphore_test.mbt:86:10-86:25:
   | 
   | ///|
   | async test "semaphore cancellation" {
86 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let semaphore = @semaphore.Semaphore(1)
   |     root.spawn_bg() <| () => {

<WORKDIR>/src/semaphore/semaphore_test.mbt:107:10-107:25:
    | ///|
    | async test "semaphore cancellation no_swallow" {
    |   let log = StringBuilder()
107 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let semaphore = @semaphore.Semaphore(1)
    |     semaphore.acquire()

<WORKDIR>/src/semaphore/semaphore_test.mbt:132:10-132:25:
    | ///|
    | async test "semaphore fairness" {
    |   let log = StringBuilder()
132 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let semaphore = @semaphore.Semaphore(1)
    |     root.spawn_bg() <| () => {

<WORKDIR>/src/shell/execute.mbt:532:10-532:25:
    |   // immediately before its producer is spawned, keeping any unconsumed input
    |   // end local to that one junction if the producer itself fails to spawn.
    |   let capture_stderr = sink is Buffer(_)
532 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let captured = Ref(0)
    |     let limit = match sink {

<WORKDIR>/src/signal/signal_test.mbt:27:10-27:25:
   | async test "cancel with default signal" {
   |   let test_prog = sleep_prog.wait()
   |   let log = []
27 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     let task = group.spawn(() => {

<WORKDIR>/src/signal/signal_test.mbt:58:10-58:25:
   | async test "cancel with ctrl+c" {
   |   let test_prog = sleep_prog.wait()
   |   let log = []
58 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     let task = group.spawn(() => {

<WORKDIR>/src/signal/signal_test.mbt:90:10-90:25:
   | async test "cancel with SIGHUP" {
   |   let test_prog = sleep_prog.wait()
   |   let log = []
90 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (r, w) = @process.read_from_process()
   |     let task = group.spawn(() => {

<WORKDIR>/src/signal/signal_test.mbt:120:10-120:25:
    | async test "change cancellation signal set in the middle #1" {
    |   let test_prog = sleep_prog.wait()
    |   let log = []
120 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r1, w1) = @process.write_to_process()
    |     defer w1.close()

<WORKDIR>/src/signal/signal_test.mbt:148:10-148:25:
    | async test "change cancellation signal set in the middle #2" {
    |   let test_prog = sleep_prog.wait()
    |   let log = []
148 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let (r1, w1) = @process.write_to_process()
    |     defer w1.close()

<WORKDIR>/src/socket/connect_burst_test.mbt:46:10-46:25:
   | ///|
   | async test "connection burst" {
   |   let mut result = 0
46 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @socket.TcpServer(@socket.Addr::parse("127.0.0.1:0"))
   |     let addr = server.addr

<WORKDIR>/src/socket/connect_burst_test.mbt:51:14-51:29:
   |     let addr = server.addr
   |     root.spawn_bg(() => result = server_main(server))
   |     root.spawn_bg() <| () => {
51 |       @async.with_task_group() <| fn(ctx) {
   |              ^^^^^^^^^^^^^^^
   |         for _ in 0..<6 {
   |           ctx.spawn_bg(() => client(b"ping", addr))

<WORKDIR>/src/socket/connect_burst_test.mbt:65:10-65:25:
   | ///|
   | async test "connection burst with ipv6" {
   |   let mut result = 0
65 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @socket.TcpServer(
   |       @socket.Addr::parse("[::1]:0"),

<WORKDIR>/src/socket/connect_burst_test.mbt:73:14-73:29:
   |     let addr = server.addr
   |     root.spawn_bg(() => result = server_main(server))
   |     root.spawn_bg() <| () => {
73 |       @async.with_task_group() <| fn(ctx) {
   |              ^^^^^^^^^^^^^^^
   |         for _ in 0..<6 {
   |           ctx.spawn_bg(() => client(b"ping", addr))

<WORKDIR>/src/socket/dual_stack_test.mbt:29:10-29:25:
   |   // so that there is no collision with randomly assigned IPv6 port
   |   let port = 8344
   |   let log = StringBuilder()
29 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @socket.TcpServer(@socket.Addr::parse("0.0.0.0:\{port}"))
   |     root.spawn_bg(no_wait=true) <| () => {

<WORKDIR>/src/socket/dual_stack_test.mbt:85:10-85:25:
   |   // so that there is no collision with randomly assigned IPv4 port
   |   let port = 8346
   |   let log = StringBuilder()
85 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @socket.TcpServer(
   |       @socket.Addr::parse("[::]:\{port}"),

<WORKDIR>/src/socket/dual_stack_test.mbt:141:10-141:25:
    | ///|
    | async test "dual stack server" {
    |   let log = StringBuilder()
141 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @socket.TcpServer(@socket.Addr::parse("[::]:0"))
    |     let port = server.addr.port()

<WORKDIR>/src/socket/dual_stack_test.mbt:195:10-195:25:
    |   // so that there is no collision with randomly assigned IPv6 port
    |   let port = 8344
    |   let log = StringBuilder()
195 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @socket.UdpServer(@socket.Addr::parse("0.0.0.0:\{port}"))
    |     root.spawn_bg(no_wait=true) <| () => {

<WORKDIR>/src/socket/dual_stack_test.mbt:250:10-250:25:
    |   // so that there is no collision with randomly assigned IPv4 port
    |   let port = 8346
    |   let log = StringBuilder()
250 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @socket.UdpServer(
    |       @socket.Addr::parse("[::]:\{port}"),

<WORKDIR>/src/socket/dual_stack_test.mbt:305:10-305:25:
    | ///|
    | async test "dual stack UDP server" {
    |   let log = StringBuilder()
305 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @socket.UdpServer(@socket.Addr::parse("[::]:0"))
    |     let port = server.addr.port()

<WORKDIR>/src/socket/getsockname_test.mbt:17:10-17:25:
   | 
   | ///|
   | async test "getsockname TCP" {
17 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @socket.TcpServer(@socket.Addr::parse("127.0.0.1:0"))
   |     let server_addr = server.addr

<WORKDIR>/src/socket/getsockname_test.mbt:44:10-44:25:
   | 
   | ///|
   | async test "getsockname UDP" {
44 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @socket.UdpServer(@socket.Addr::parse("127.0.0.1:0"))
   |     let server_addr = server.addr

<WORKDIR>/src/socket/happy_eyeball.mbt:50:12-50:27:
   |   let mut result = None
   |   let mut conn_err = None
   |   async fn connect_with_protocol(protocol : IpProtocolPreference) {
50 |     @async.with_task_group() <| group => {
   |            ^^^^^^^^^^^^^^^
   |       for ai = ai; !ai.is_null(); ai = ai.next() {
   |         let addr = ai.to_addr(port)

<WORKDIR>/src/socket/multicast_test.mbt:18:10-18:25:
   | ///|
   | async test "multicast basic" {
   |   let log = []
18 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let addr = @socket.Addr::parse("239.0.0.1:4200")
   |     let interface_addr = @socket.Addr::parse("127.0.0.1:0")

<WORKDIR>/src/socket/multicast_test.mbt:58:10-58:25:
   | ///|
   | async test "multicast discovery then unicast" {
   |   let log = []
58 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let interface_addr = @socket.Addr::parse("127.0.0.1:0")
   |     let server = @socket.UdpServer(@socket.Addr::parse("0.0.0.0:0"))

<WORKDIR>/src/socket/multicast_test.mbt:107:10-107:25:
    |     return
    |   }
    |   let log = []
107 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @socket.UdpServer::multicast(
    |       @socket.Addr::parse("239.0.0.1:0"),

<WORKDIR>/src/socket/multicast_test.mbt:150:10-150:25:
    |     return
    |   }
    |   let log = []
150 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @socket.UdpServer(@socket.Addr::parse("[::]:0"))
    |     defer server.close()

<WORKDIR>/src/socket/multicast_test.mbt:206:10-206:25:
    |     return
    |   }
    |   let log = []
206 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @socket.UdpServer(@socket.Addr::parse("[::]:0"))
    |     let port = server.addr.port()

<WORKDIR>/src/socket/read_exactly_test.mbt:22:10-22:25:
   |     buf..write_string(msg).write_char('\n')
   |   }
   | 
22 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     // server
   |     let server = @socket.TcpServer(@socket.Addr::parse("127.0.0.1:0"))

<WORKDIR>/src/socket/read_exactly_test.mbt:71:11-71:26:
   |     buf..write_string(msg).write_char('\n')
   |   }
   | 
71 |   (@async.with_task_group() <| root => {
   |           ^^^^^^^^^^^^^^^
   |     // server
   |     let server = @socket.TcpServer(@socket.Addr::parse("127.0.0.1:0"))

<WORKDIR>/src/socket/resolve_host_test.mbt:28:10-28:25:
   | ///|
   | async test "resolve cancel" {
   |   let log = StringBuilder()
28 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let lock = @async.Semaphore(1, initial_value=1)
   |     let task = root.spawn(() => {

<WORKDIR>/src/socket/reuse_addr_test.mbt:20:12-20:27:
   |   async fn run_server(server : @socket.TcpServer) -> Unit {
   |     defer server.close()
   |     let port = server.addr.port()
20 |     @async.with_task_group <| group => {
   |            ^^^^^^^^^^^^^^^
   |       group.spawn_bg() <| () => {
   |         let (conn, _) = server.accept()

<WORKDIR>/src/socket/reuse_port_test.mbt:27:12-27:27:
   |   let mut accepted1 = 0
   |   let mut accepted2 = 0
   |   let finished = @async.with_timeout_opt(10000, () => {
27 |     @async.with_task_group() <| group => {
   |            ^^^^^^^^^^^^^^^
   |       let server1 = @socket.TcpServer(
   |         @socket.Addr::parse("127.0.0.1:0"),

<WORKDIR>/src/socket/reuse_port_test.mbt:75:12-75:27:
   |   let mut received1 = 0
   |   let mut received2 = 0
   |   let finished = @async.with_timeout_opt(10000, () => {
75 |     @async.with_task_group() <| group => {
   |            ^^^^^^^^^^^^^^^
   |       let server1 = @socket.UdpServer(
   |         @socket.Addr::parse("127.0.0.1:0"),

<WORKDIR>/src/socket/tcp.mbt:152:10-152:25:
    |     None => None
    |     Some(n) => Some(@async.Semaphore(n))
    |   }
152 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     for ;; {
    |       // only accept the connection if we have enough

<WORKDIR>/src/spawn_loop_test.mbt:18:10-18:25:
   | ///|
   | async test "spawn_loop basic" {
   |   let log = StringBuilder()
18 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     let mut i = 0
   |     root.spawn_loop() <| () => {

<WORKDIR>/src/spawn_loop_test.mbt:43:12-43:27:
   | async test "spawn_loop basic-error" {
   |   let log = StringBuilder()
   |   let err = @test_util.expect_error_async <| () => {
43 |     @async.with_task_group(root => {
   |            ^^^^^^^^^^^^^^^
   |       let mut i = 0
   |       root.spawn_loop() <| () => {

<WORKDIR>/src/spawn_loop_test.mbt:69:10-69:25:
   | ///|
   | async test "spawn_loop retry-exponential" {
   |   let log = []
69 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let mut i = 0
   |     let start = @async.now()

<WORKDIR>/src/spawn_test.mbt:19:12-19:27:
   | async test "spawn error1" {
   |   let buf = StringBuilder()
   |   let result = @test_util.expect_error_async <| () => {
19 |     @async.with_task_group(root => {
   |            ^^^^^^^^^^^^^^^
   |       root.spawn_bg() <| () => {
   |         @async.sleep(1000)

<WORKDIR>/src/spawn_test.mbt:43:12-43:27:
   | async test "spawn error2" {
   |   let buf = StringBuilder()
   |   let result = @test_util.expect_error_async <| () => {
43 |     @async.with_task_group(root => {
   |            ^^^^^^^^^^^^^^^
   |       root.spawn_bg() <| () => {
   |         @async.sleep(200)

<WORKDIR>/src/spawn_test.mbt:68:14-68:29:
   |   let log = []
   |   @test_util.assert_raise_async <| () => {
   |     (
68 |       @async.with_task_group(group => {
   |              ^^^^^^^^^^^^^^^
   |         group.spawn_bg() <| () => {
   |           // emulate a non-cancellable job,

<WORKDIR>/src/stdio/stdio_test.mbt:39:10-39:25:
   | 
   | ///|
   | async test "redirect pipe" {
39 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let cat = cat.wait()
   |     let (cat_read, we_write) = @process.write_to_process()

<WORKDIR>/src/stdio/stdio_test.mbt:68:10-68:25:
   | ///|
   | async test "stdio cancel" {
   |   let cat = cat.wait()
68 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (cat_read, we_write) = @process.write_to_process()
   |     let (we_read, cat_write) = @process.read_from_process()

<WORKDIR>/src/stdio/stdio_test.mbt:105:10-105:25:
    | async test "stdout and stderr are the same" {
    |   let cat = cat.wait()
    |   let (cat_read, we_write) = @process.write_to_process()
105 |   @async.with_task_group <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let cat_task = group.spawn() <| () => {
    |       @process.collect_output_merged(cat, [], stdin=cat_read)

<WORKDIR>/src/timer_test.mbt:18:10-18:25:
   | ///|
   | async test "basic sleep" {
   |   let buf = StringBuilder()
18 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg() <| () => {
   |       @async.sleep(100)

<WORKDIR>/src/timer_test.mbt:53:10-53:25:
   | ///|
   | async test "Timer basic" {
   |   let log = []
53 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     group.spawn_bg() <| () => {
   |       @async.sleep(150)

<WORKDIR>/src/timer_test.mbt:65:12-65:27:
   |     @async.sleep(300)
   |     log.push("creating timer")
   |     let timer = @async.Timer(300)
65 |     @async.with_task_group() <| group => {
   |            ^^^^^^^^^^^^^^^
   |       for _ in 0..<3 {
   |         group.spawn_bg() <| () => {

<WORKDIR>/src/timer_test.mbt:124:10-124:25:
    |     (@async.now() - start + 50).to_int() / 150
    |   }
    |   let timer = @async.Timer(450)
124 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg() <| () => {
    |       @async.sleep(150)

<WORKDIR>/src/timer_test.mbt:155:10-155:25:
    |   }
    | 
    |   let timer = @async.Timer(300)
155 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     group.spawn_bg() <| () => {
    |       timer.wait()

<WORKDIR>/src/tls/certificate_test.mbt:17:10-17:25:
   | 
   | ///|
   | async test "get_peer_certificate" {
17 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (client_read_from_server, server_write_to_client) = @pipe.pipe()
   |     let (server_read_from_client, client_write_to_server) = @pipe.pipe()

<WORKDIR>/src/tls/channel_binding_test.mbt:17:10-17:25:
   | 
   | ///|
   | async test "channel binding" {
17 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let (client_read_from_server, server_write_to_client) = @pipe.pipe()
   |     let (server_read_from_client, client_write_to_server) = @pipe.pipe()

<WORKDIR>/src/tls/shutdown_test.mbt:17:10-17:25:
   | 
   | ///|
   | async test "peer close connection" {
17 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     // server
   |     let server = @socket.TcpServer(@socket.Addr::parse("127.0.0.1:0"))

<WORKDIR>/src/tls/tls_test.mbt:51:10-51:25:
   | ///|
   | async test "one way" {
   |   let log = StringBuilder()
51 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let (client_read_from_server, server_write_to_client) = @pipe.pipe()
   |     let (server_read_from_client, client_write_to_server) = @pipe.pipe()

<WORKDIR>/src/tls/tls_test.mbt:104:10-104:25:
    | ///|
    | async test "echo" {
    |   let log = StringBuilder()
104 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (client_read_from_server, server_write_to_client) = @pipe.pipe()
    |     let (server_read_from_client, client_write_to_server) = @pipe.pipe()

<WORKDIR>/src/tls/tls_test.mbt:156:10-156:25:
    | 
    | ///|
    | async test "`connect` accidental close" {
156 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (client_read_from_server, server_write_to_client) = @pipe.pipe()
    |     let (server_read_from_client, client_write_to_server) = @pipe.pipe()

<WORKDIR>/src/tls/tls_test.mbt:190:10-190:25:
    | 
    | ///|
    | async test "`read` already closed" {
190 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (client_read_from_server, server_write_to_client) = @pipe.pipe()
    |     let (server_read_from_client, client_write_to_server) = @pipe.pipe()

<WORKDIR>/src/tls/tls_test.mbt:272:10-272:25:
    | 
    | ///|
    | async test "client custom root certificate" {
272 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (client_read_from_server, server_write_to_client) = @pipe.pipe()
    |     let (server_read_from_client, client_write_to_server) = @pipe.pipe()

<WORKDIR>/src/tls/tls_test.mbt:309:10-309:25:
    | 
    | ///|
    | async test "client custom root certificate rejects different root" {
309 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     let (client_read_from_server, server_write_to_client) = @pipe.pipe()
    |     let (server_read_from_client, client_write_to_server) = @pipe.pipe()

<WORKDIR>/src/wait_test.mbt:18:10-18:25:
   | ///|
   | async test "wait basic" {
   |   let buf = StringBuilder()
18 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg() <| () => {
   |       @async.sleep(200)

<WORKDIR>/src/wait_test.mbt:47:10-47:25:
   | ///|
   | async test "wait cancelled" {
   |   let buf = StringBuilder()
47 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     let task = root.spawn(() => {
   |       @async.sleep(1000)

<WORKDIR>/src/wait_test.mbt:75:10-75:25:
   | ///|
   | async test "try_wait" {
   |   let log = StringBuilder()
75 |   @async.with_task_group() <| root => {
   |          ^^^^^^^^^^^^^^^
   |     let task = root.spawn(no_wait=true, () => {
   |       @async.sleep(450)

<WORKDIR>/src/websocket/README.mbt.md:55:10-55:25:
   | ///|
   | #cfg(any(target="native", target="wasm"))
   | async test "WebSocket client example" {
55 |   @async.with_task_group(group => {
   |          ^^^^^^^^^^^^^^^
   |     let port = 42080
   |     let addr = @socket.Addr::parse("127.0.0.1:\{port}")

<WORKDIR>/src/websocket/bad_client_test.mbt:17:10-17:25:
   | 
   | ///|
   | async test "bad client" {
17 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
   |     let port = server.addr.port()

<WORKDIR>/src/websocket/bad_client_test.mbt:41:14-41:29:
   |       defer http_client.close()
   |       let ws_client = @websocket.from_http_client(http_client, "/")
   |       defer ws_client.close()
41 |       @async.with_task_group() <| group => {
   |              ^^^^^^^^^^^^^^^
   |         group.spawn_bg() <| () => {
   |           for frame in frames {

<WORKDIR>/src/websocket/control_test.mbt:17:10-17:25:
   | 
   | ///|
   | async test "ping auto-reply" {
17 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
   |     let port = server.addr.port()

<WORKDIR>/src/websocket/control_test.mbt:42:10-42:25:
   | 
   | ///|
   | async test "pong ignored" {
42 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
   |     let port = server.addr.port()

<WORKDIR>/src/websocket/control_test.mbt:67:10-67:25:
   | 
   | ///|
   | async test "ping auto-reply race-with-write" {
67 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
   |     let port = server.addr.port()

<WORKDIR>/src/websocket/control_test.mbt:80:14-80:29:
   |       let request = conn.read_request()
   |       let ws = @websocket.from_http_server(request, conn)
   |       defer ws.close()
80 |       @async.with_task_group() <| group => {
   |              ^^^^^^^^^^^^^^^
   |         // currently, auto-reply is only triggered when the user is actually reading.
   |         group.spawn_bg(no_wait=true, () => ignore(ws.recv().read_all()))

<WORKDIR>/src/websocket/control_test.mbt:110:10-110:25:
    | 
    | ///|
    | async test "close test" {
110 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
    |     let port = server.addr.port()

<WORKDIR>/src/websocket/control_test.mbt:123:14-123:29:
    |       let request = conn.read_request()
    |       let ws = @websocket.from_http_server(request, conn)
    |       defer ws.close()
123 |       @async.with_task_group() <| group => {
    |              ^^^^^^^^^^^^^^^
    |         // currently, auto-reply is only triggered when the user is actually reading.
    |         group.spawn_bg() <| () => {

<WORKDIR>/src/websocket/control_test.mbt:159:10-159:25:
    | 
    | ///|
    | async test "send ping" {
159 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
    |     let port = server.addr.port()

<WORKDIR>/src/websocket/control_test.mbt:174:12-174:27:
    |     }
    |     let ws = @websocket.connect("ws://127.0.0.1:\{port}")
    |     defer ws.close()
174 |     @async.with_task_group() <| group => {
    |            ^^^^^^^^^^^^^^^
    |       group.spawn_bg() <| () => {
    |         ws.ping()

<WORKDIR>/src/websocket/control_test.mbt:186:10-186:25:
    | 
    | ///|
    | async test "ping inside message" {
186 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
    |     let port = server.addr.port()

<WORKDIR>/src/websocket/control_test.mbt:201:12-201:27:
    |     }
    |     let ws = @websocket.connect("ws://127.0.0.1:\{port}")
    |     defer ws.close()
201 |     @async.with_task_group() <| group => {
    |            ^^^^^^^^^^^^^^^
    |       group.spawn_bg() <| () => {
    |         ws..start_message(Text)..ping()..write("1234").end_message()

<WORKDIR>/src/websocket/control_test.mbt:212:10-212:25:
    | 
    | ///|
    | async test "multiple ping" {
212 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
    |     let port = server.addr.port()

<WORKDIR>/src/websocket/control_test.mbt:229:12-229:27:
    |     }
    |     let ws = @websocket.connect("ws://127.0.0.1:\{port}")
    |     defer ws.close()
229 |     @async.with_task_group() <| group => {
    |            ^^^^^^^^^^^^^^^
    |       group.spawn_bg() <| () => {
    |         @async.with_task_group() <| inner => {

<WORKDIR>/src/websocket/control_test.mbt:231:16-231:31:
    |     defer ws.close()
    |     @async.with_task_group() <| group => {
    |       group.spawn_bg() <| () => {
231 |         @async.with_task_group() <| inner => {
    |                ^^^^^^^^^^^^^^^
    |           inner.spawn_bg(() => ws.ping())
    |           inner.spawn_bg(() => ws.ping())

<WORKDIR>/src/websocket/control_test.mbt:246:10-246:25:
    | 
    | ///|
    | async test "ping cancelled" {
246 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
    |     let port = server.addr.port()

<WORKDIR>/src/websocket/control_test.mbt:263:12-263:27:
    |     }
    |     let ws = @websocket.connect("ws://127.0.0.1:\{port}")
    |     defer ws.close()
263 |     @async.with_task_group() <| group => {
    |            ^^^^^^^^^^^^^^^
    |       group.spawn_bg() <| () => {
    |         inspect(ws.recv().read_all().text(), content="abcd")

<WORKDIR>/src/websocket/control_test.mbt:280:10-280:25:
    | 
    | ///|
    | async test "duplicated ping" {
280 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
    |     let port = server.addr.port()

<WORKDIR>/src/websocket/control_test.mbt:297:12-297:27:
    |     }
    |     let ws = @websocket.connect("ws://127.0.0.1:\{port}")
    |     defer ws.close()
297 |     @async.with_task_group() <| group => {
    |            ^^^^^^^^^^^^^^^
    |       group.spawn_bg() <| () => {
    |         @async.with_task_group() <| inner => {

<WORKDIR>/src/websocket/control_test.mbt:299:16-299:31:
    |     defer ws.close()
    |     @async.with_task_group() <| group => {
    |       group.spawn_bg() <| () => {
299 |         @async.with_task_group() <| inner => {
    |                ^^^^^^^^^^^^^^^
    |           inner.spawn_bg(() => ws.ping(msg=b"1"))
    |           inner.spawn_bg() <| () => {

<WORKDIR>/src/websocket/external_client_test.mbt:18:10-18:25:
   | ///|
   | async test "external client" {
   |   let log = []
18 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
   |     let port = server.addr.port()

<WORKDIR>/src/websocket/utf8_validation_test.mbt:18:10-18:25:
   | ///|
   | async test "UTF8 validation" {
   |   let log = []
18 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
   |     let addr = server.addr

<WORKDIR>/src/websocket/utf8_validation_test.mbt:92:10-92:25:
   | 
   | ///|
   | async test "UTF8 validation large message" {
92 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
   |     let port = server.addr.port()

<WORKDIR>/src/websocket/utf8_validation_test.mbt:106:12-106:27:
    |     }
    |     let client = @websocket.connect("ws://127.0.0.1:\{port}")
    |     defer client.close()
106 |     @async.with_task_group() <| group => {
    |            ^^^^^^^^^^^^^^^
    |       let chunk_text = String::make(1024, '☺')
    |       let chunk_bin = @utf8.encode(chunk_text)

<WORKDIR>/src/websocket/websocket_test.mbt:17:10-17:25:
   | 
   | ///|
   | async test "websocket basic" {
17 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
   |     let addr = server.addr

<WORKDIR>/src/websocket/websocket_test.mbt:59:10-59:25:
   | 
   | ///|
   | async test "single frame multiple read" {
59 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
   |     let addr = server.addr

<WORKDIR>/src/websocket/websocket_test.mbt:88:10-88:25:
   | 
   | ///|
   | async test "ignored message" {
88 |   @async.with_task_group() <| group => {
   |          ^^^^^^^^^^^^^^^
   |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
   |     let addr = server.addr

<WORKDIR>/src/websocket/websocket_test.mbt:118:10-118:25:
    | ///|
    | async test "write buffering" {
    |   let log = []
118 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
    |     let addr = server.addr

<WORKDIR>/src/websocket/websocket_test.mbt:157:10-157:25:
    | 
    | ///|
    | async test "large message" {
157 |   @async.with_task_group() <| group => {
    |          ^^^^^^^^^^^^^^^
    |     let server = @http.Server(@socket.Addr::parse("127.0.0.1:0"))
    |     let addr = server.addr

<WORKDIR>/src/with_timeout_test.mbt:18:10-18:25:
   | ///|
   | async test "with_timeout normal exit" {
   |   let log = []
18 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg() <| () => {
   |       @async.sleep(300)

<WORKDIR>/src/with_timeout_test.mbt:38:10-38:25:
   | #warnings("-fragile_catch_all")
   | async test "with_timeout failure" {
   |   let log = StringBuilder()
38 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg() <| () => {
   |       @async.sleep(200)

<WORKDIR>/src/with_timeout_test.mbt:67:10-67:25:
   | ///|
   | async test "with_timeout timeout" {
   |   let log = StringBuilder()
67 |   @async.with_task_group(root => {
   |          ^^^^^^^^^^^^^^^
   |     root.spawn_bg() <| () => {
   |       @async.sleep(300)

<WORKDIR>/src/with_timeout_test.mbt:151:12-151:27:
    | async test "with_timeout error_on_cancel" {
    |   let log = StringBuilder()
    |   let err = @test_util.expect_error_async <| () => {
151 |     @async.with_task_group(root => {
    |            ^^^^^^^^^^^^^^^
    |       root.spawn_bg() <| () => {
    |         @async.sleep(200)

<WORKDIR>/src/with_timeout_test.mbt:182:12-182:27:
    | async test "with_timeout error-on-timeout" {
    |   let log = StringBuilder()
    |   let err = @test_util.expect_error_async <| () => {
182 |     @async.with_task_group(root => {
    |            ^^^^^^^^^^^^^^^
    |       root.spawn_bg() <| () => {
    |         @async.sleep(200)

<WORKDIR>/src/with_timeout_test.mbt:210:10-210:25:
    | ///|
    | async test "with_timeout_opt normal exit" {
    |   let log = []
210 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     root.spawn_bg() <| () => {
    |       @async.sleep(200)

<WORKDIR>/src/with_timeout_test.mbt:231:10-231:25:
    | #warnings("-fragile_catch_all")
    | async test "with_timeout_opt failure" {
    |   let log = StringBuilder()
231 |   @async.with_task_group(root => {
    |          ^^^^^^^^^^^^^^^
    |     root.spawn_bg() <| () => {
    |       @async.sleep(200)

<WORKDIR>/src/with_timeout_test.mbt:260:10-260:25:
    | ///|
    | async test "with_timeout_opt timeout" {
    |   let log = []
260 |   @async.with_task_group() <| root => {
    |          ^^^^^^^^^^^^^^^
    |     root.spawn_bg() <| () => {
    |       @async.sleep(200)

<WORKDIR>/test_programs/concurrent_stdio_write/main.mbt:17:10-17:25:
   | 
   | ///|
   | async fn main {
17 |   @async.with_task_group <| group => {
   |          ^^^^^^^^^^^^^^^
   |     group.spawn_bg() <| () => {
   |       for _ in 0..<100 {
"" (escaped)
```
