# Dokumentasi Teknis DiceDB: Cara Kerja Code Secara Detail

## Daftar Isi
1. [Gambaran Umum](#gambaran-umum)
2. [Alur Eksekusi Utama](#alur-eksekusi-utama)
3. [Sistem Command Processing](#sistem-command-processing)
4. [Sistem Storage dan Persistence](#sistem-storage-dan-persistence)
5. [Sistem Sharding](#sistem-sharding)
6. [Sistem Networking](#sistem-networking)
7. [Sistem Reactive (WATCH)](#sistem-reactive-watch)
8. [Sistem Eviction](#sistem-eviction)
9. [Sistem Autentikasi](#sistem-autentikasi)
10. [Thread Safety dan Concurrency](#thread-safety-dan-concurrency)

---

## Gambaran Umum

DiceDB adalah in-memory database yang ditulis dalam Go, dirancang sebagai alternatif Redis dengan kemampuan reactive real-time. Database ini menggunakan arsitektur multi-threaded dengan sharding untuk memanfaatkan multi-core processor modern.

### Karakteristik Utama:
- **In-memory storage** dengan optional Write-Ahead Logging (WAL)
- **Sharding berbasis consistent hashing** (xxhash) untuk distribusi load
- **Event-driven networking** menggunakan epoll (Linux) atau kqueue (macOS)
- **Reactive queries** melalui fitur `.WATCH` commands
- **Redis-compatible protocol** untuk kompatibilitas dengan client Redis

---

## Alur Eksekusi Utama

### 1. Startup Sequence

```
main.go:main()
    ↓
cmd/root.go:Execute()
    ↓
cmd/root.go:runDiceDB()
    ↓
server/server.go:Start()
```

**Detail per tahap:**

#### a. Initialization Phase (cmd/root.go)
File: `cmd/root.go`

```go
func runDiceDB(cmd *cobra.Command, args []string) {
    // 1. Load konfigurasi dari file YAML dan flags
    config.Load(cmd.Flags())

    // 2. Setup logger
    slog.SetLogLoggerLevel(getLogLevel())

    // 3. Validasi konfigurasi
    if config.Config.NumShards == -1 {
        config.Config.NumShards = runtime.NumCPU()
    }

    // 4. Start server
    server.Start()
}
```

**Proses konfigurasi:**
- Menggunakan Viper untuk membaca file `dicedb.yaml` dari metadata directory
- Command-line flags memiliki prioritas lebih tinggi dari file config
- Reflection digunakan untuk auto-generate flags dari struct tags
- Default values diambil dari struct tags `default:"value"`

#### b. Server Initialization (server/server.go)
File: `server/server.go`

```go
func Start() {
    // 1. Initialize ShardManager dengan jumlah shard = CPU cores
    shardManager := shardmanager.NewShardManager(
        config.Config.NumShards,
        watchManager,
        nil, // query watcher
        config.Config.EnableWAL,
    )

    // 2. Jalankan ShardManager (start semua shard threads)
    shardManager.Run(ctx)

    // 3. Initialize server engine (default: IronHawk)
    server := ironhawk.NewServer(
        shardManager,
        config.Config.Host,
        config.Config.Port,
        config.Config.MaxClients,
    )

    // 4. Jalankan server
    server.Run(ctx)
}
```

### 2. Request Processing Flow

**End-to-end flow dari client request hingga response:**

```
Client Connection
    ↓
Server.AcceptConnectionRequests()
    ↓
Create IOThread untuk client
    ↓
IOThread.Start() - goroutine per client
    ↓
IOThread.Receive() - read dari socket
    ↓
Parse wire.Command
    ↓
Command.Execute(shardManager)
    ↓
ShardManager.GetShardForKey() - hash key ke shard
    ↓
Send command ke shard via channel
    ↓
Shard.ProcessCommand()
    ↓
CommandMeta.Eval(store) - execute di Store
    ↓
Store operations (Get/Set/Delete)
    ↓
Return CmdRes
    ↓
IOThread.Send() - write ke socket
    ↓
Response dikirim ke client
```

---

## Sistem Command Processing

### 1. Command Registry Pattern

File: `internal/cmd/cmd.go`

DiceDB menggunakan self-registering command pattern:

```go
// Global command registry
var CommandRegistry = make(map[string]*CommandMeta)

// Setiap command mendaftar diri di init()
func init() {
    CommandRegistry["GET"] = &CommandMeta{
        Name:        "GET",
        Syntax:      "GET key",
        IsWatchable: true,
        Eval:        evalGET,
        Execute:     executeGET,
    }
}
```

**Keuntungan pattern ini:**
- Mudah menambah command baru tanpa modifikasi core
- Automatic registration saat import
- Centralized metadata untuk help dan syntax

### 2. Command Metadata Structure

```go
type CommandMeta struct {
    Name        string                    // Command name
    Syntax      string                    // Syntax untuk help
    Help        string                    // Help text
    Eval        func(*Store, []string) *CmdRes  // Function untuk eval di store
    Execute     func(*ShardManager, []string) *CmdRes // Func untuk koordinasi shard
    IsWatchable bool                      // Apakah support .WATCH
}
```

### 3. Execution Pattern

Ada dua mode eksekusi:

#### Mode 1: Direct Store Evaluation
Untuk single-key commands:

```go
func executeGET(sm *ShardManager, args []string) *CmdRes {
    if len(args) != 1 {
        return &CmdRes{Status: wire.Status_ERR, Message: "wrong number of arguments"}
    }

    key := args[0]
    // Dapatkan shard berdasarkan hash key
    shard := sm.GetShardForKey(key)

    // Execute di shard
    return shard.store.Eval(evalGET, args)
}
```

#### Mode 2: Multi-Shard Coordination
Untuk commands yang perlu akses multiple shards:

```go
func executeMGET(sm *ShardManager, args []string) *CmdRes {
    results := make([]*CmdRes, len(args))

    // Group keys by shard
    shardKeys := make(map[int][]string)
    for i, key := range args {
        shardID := sm.GetShardIDForKey(key)
        shardKeys[shardID] = append(shardKeys[shardID], key)
    }

    // Execute di setiap shard secara parallel
    var wg sync.WaitGroup
    for shardID, keys := range shardKeys {
        wg.Add(1)
        go func(sid int, ks []string) {
            defer wg.Done()
            shard := sm.GetShard(sid)
            // Process keys di shard ini
        }(shardID, keys)
    }
    wg.Wait()

    return mergeResults(results)
}
```

### 4. Command Evaluation di Store

File: `internal/store/store.go`

```go
type Store struct {
    store   *ITable[string, *object.Obj]  // Main key-value store
    expires *ITable[*object.Obj, int64]   // Expiration timestamps
    mu      sync.RWMutex                   // Lock untuk atomic operations
}

func (s *Store) Get(key string) (*object.Obj, bool) {
    // 1. Dapatkan object dari store
    obj, found := s.store.Get(key)
    if !found {
        return nil, false
    }

    // 2. Check expiration
    if s.hasExpired(obj) {
        s.Delete(key)
        return nil, false
    }

    // 3. Update access time untuk LRU
    s.evictionStrategy.OnAccess(key, obj, AccessTypeRead)

    // 4. Return object
    return obj, true
}

func (s *Store) Set(key string, obj *object.Obj) {
    // 1. Store object
    s.store.Put(key, obj)

    // 2. Set expiration jika ada
    if obj.ExpiresAt > 0 {
        s.expires.Put(obj, obj.ExpiresAt)
    }

    // 3. Update eviction metadata
    s.evictionStrategy.OnAccess(key, obj, AccessTypeWrite)

    // 4. Trigger eviction jika perlu
    if s.shouldEvict() {
        s.evict()
    }

    // 5. Notify watchers (untuk .WATCH)
    s.notifyWatchers(key)
}
```

---

## Sistem Storage dan Persistence

### 1. Object Type System

File: `internal/object/object.go`

DiceDB menggunakan tagged union untuk menyimpan berbagai tipe data:

```go
type Obj struct {
    Type           Type           // String, Int, JSON, Set, etc.
    Value          interface{}    // Actual value
    LastAccessedAt int64          // Untuk LRU eviction
}

// Type constants
const (
    TypeString     Type = iota
    TypeInt
    TypeFloat
    TypeJSON
    TypeByteArray
    TypeSet
    TypeSortedSet
    TypeHashMap
    TypeBloomFilter
    TypeHyperLogLog
)
```

**Type Assertions:**
```go
func AssertType(obj *Obj, expectedType Type) error {
    if obj.Type != expectedType {
        return fmt.Errorf("expected %s but got %s",
            expectedType, obj.Type)
    }
    return nil
}
```

### 2. ITable Interface - Generic Map Abstraction

File: `internal/store/table.go`

```go
type ITable[K comparable, V any] interface {
    Put(key K, value V)
    Get(key K) (V, bool)
    Delete(key K)
    Len() int
    All(func(k K, obj V) bool)  // Iterate semua entries
}
```

**Implementasi menggunakan sync.Map:**

```go
type RegMap[K comparable, V any] struct {
    m sync.Map
}

func (r *RegMap[K, V]) Put(key K, value V) {
    r.m.Store(key, value)
}

func (r *RegMap[K, V]) Get(key K) (V, bool) {
    val, ok := r.m.Load(key)
    if !ok {
        var zero V
        return zero, false
    }
    return val.(V), true
}
```

**Keuntungan abstraksi ini:**
- Dapat swap implementasi tanpa ubah Store logic
- Generic interface mendukung berbagai tipe K/V
- Thread-safe operations melalui sync.Map

### 3. Write-Ahead Log (WAL)

File: `internal/wal/wal.go`

WAL adalah optional persistence layer untuk durability:

```go
type WAL interface {
    Init() error
    Stop()
    LogCommand(c *wire.Command) error
    ReplayCommand(cb func(c *wire.Command) error) error
}
```

**Implementasi: walForge**

File: `internal/wal/walforge/wal_forge.go`

```go
type walForge struct {
    logDir       string
    bufferSizeMB int
    buffer       []byte
    bufferPos    int
    currentFile  *os.File
    mu           sync.Mutex
}

func (w *walForge) LogCommand(cmd *wire.Command) error {
    w.mu.Lock()
    defer w.mu.Unlock()

    // 1. Serialize command
    data, err := proto.Marshal(cmd)
    if err != nil {
        return err
    }

    // 2. Write ke buffer
    if w.bufferPos+len(data) > len(w.buffer) {
        // Flush buffer jika penuh
        w.flush()
    }

    copy(w.buffer[w.bufferPos:], data)
    w.bufferPos += len(data)

    // 3. Rotate log jika perlu
    if w.shouldRotate() {
        w.rotate()
    }

    return nil
}
```

**WAL Rotation Modes:**

1. **Time-based:** Rotate setiap N detik
2. **Size-based:** Rotate saat file mencapai size tertentu

```go
func (w *walForge) shouldRotate() bool {
    switch w.rotationMode {
    case "time":
        return time.Since(w.lastRotation) > w.rotationInterval
    case "segment-size":
        stat, _ := w.currentFile.Stat()
        return stat.Size() > w.maxSegmentSize
    }
    return false
}
```

**Recovery Process:**

```go
func (w *walForge) ReplayCommand(callback func(*wire.Command) error) error {
    // 1. Scan semua WAL segments di directory
    files := w.getSortedWALFiles()

    // 2. Replay setiap segment secara berurutan
    for _, file := range files {
        // 3. Read dan deserialize commands
        commands := w.readCommands(file)

        // 4. Execute callback untuk setiap command
        for _, cmd := range commands {
            if err := callback(&cmd); err != nil {
                return err
            }
        }
    }

    return nil
}
```

---

## Sistem Sharding

### 1. ShardManager Architecture

File: `internal/shardmanager/shard_manager.go`

```go
type ShardManager struct {
    shards       []*shard.Shard
    numShards    int
    watchManager *WatchManager
    mu           sync.RWMutex
}

func NewShardManager(numShards int, watchManager *WatchManager) *ShardManager {
    sm := &ShardManager{
        numShards:    numShards,
        shards:       make([]*shard.Shard, numShards),
        watchManager: watchManager,
    }

    // Create shard untuk setiap core
    for i := 0; i < numShards; i++ {
        sm.shards[i] = shard.NewShard(i, watchManager)
    }

    return sm
}
```

### 2. Consistent Hashing untuk Key Distribution

```go
func (sm *ShardManager) GetShardIDForKey(key string) int {
    // Gunakan xxhash untuk consistent hashing
    hash := xxhash.Sum64String(key)
    return int(hash % uint64(sm.numShards))
}

func (sm *ShardManager) GetShardForKey(key string) *shard.Shard {
    shardID := sm.GetShardIDForKey(key)
    return sm.shards[shardID]
}
```

**Mengapa xxhash?**
- Sangat cepat untuk hashing
- Distribusi uniform untuk load balancing
- Low collision rate

### 3. Shard Lifecycle

File: `internal/shard/shard.go`

```go
type Shard struct {
    ID           int
    store        *store.Store
    thread       *ShardThread
    commandQueue chan *Command
}

func (s *Shard) Run(ctx context.Context) {
    // Start shard thread
    go s.thread.Start(ctx)

    // Process commands dari queue
    for {
        select {
        case cmd := <-s.commandQueue:
            result := s.processCommand(cmd)
            cmd.ResponseChan <- result
        case <-ctx.Done():
            return
        }
    }
}
```

### 4. ShardThread - Cron Tasks

File: `internal/shardthread/shard_thread.go`

Setiap shard memiliki background tasks:

```go
type ShardThread struct {
    ticker *time.Ticker
}

func (st *ShardThread) Start(ctx context.Context) {
    st.ticker = time.NewTicker(1 * time.Second)

    for {
        select {
        case <-st.ticker.C:
            // Periodic tasks:
            st.cleanupExpiredKeys()
            st.checkEviction()
            st.syncWAL()
        case <-ctx.Done():
            st.ticker.Stop()
            return
        }
    }
}
```

---

## Sistem Networking

### 1. IronHawk Engine Architecture

File: `internal/server/ironhawk/ironhawk.go`

IronHawk menggunakan low-level syscall networking untuk performance maksimal:

```go
type Server struct {
    host         string
    port         int
    serverFD     int              // Server socket file descriptor
    ioManager    *IOThreadManager
    maxClients   int
    mu           sync.Mutex
}
```

### 2. Socket Setup dan Binding

```go
func (s *Server) BindAndListen() error {
    // 1. Create socket menggunakan syscall
    fd, err := syscall.Socket(
        syscall.AF_INET,
        syscall.SOCK_STREAM|syscall.SOCK_NONBLOCK,
        0,
    )
    if err != nil {
        return err
    }

    // 2. Set socket options
    syscall.SetsockoptInt(fd, syscall.SOL_SOCKET, syscall.SO_REUSEADDR, 1)
    syscall.SetsockoptInt(fd, syscall.SOL_SOCKET, syscall.SO_KEEPALIVE, 1)

    // 3. Bind ke address
    addr := syscall.SockaddrInet4{Port: s.port}
    copy(addr.Addr[:], net.ParseIP(s.host).To4())

    if err := syscall.Bind(fd, &addr); err != nil {
        return err
    }

    // 4. Listen
    if err := syscall.Listen(fd, s.maxClients); err != nil {
        return err
    }

    s.serverFD = fd
    return nil
}
```

### 3. IOMultiplexer - Platform Abstraction

File: `internal/server/ironhawk/io_multiplexer.go`

```go
type IOMultiplexer interface {
    Subscribe(event Event) error
    Poll(timeout time.Duration) ([]Event, error)
    Close() error
}
```

**Linux Implementation (epoll):**

```go
type EpollMultiplexer struct {
    epfd int
}

func (e *EpollMultiplexer) Subscribe(event Event) error {
    var epollEvent syscall.EpollEvent
    epollEvent.Events = syscall.EPOLLIN | syscall.EPOLLET
    epollEvent.Fd = int32(event.FD)

    return syscall.EpollCtl(
        e.epfd,
        syscall.EPOLL_CTL_ADD,
        event.FD,
        &epollEvent,
    )
}

func (e *EpollMultiplexer) Poll(timeout time.Duration) ([]Event, error) {
    events := make([]syscall.EpollEvent, 128)
    n, err := syscall.EpollWait(e.epfd, events, int(timeout.Milliseconds()))

    result := make([]Event, n)
    for i := 0; i < n; i++ {
        result[i] = Event{
            FD:   int(events[i].Fd),
            Type: EventTypeRead,
        }
    }

    return result, err
}
```

**Darwin Implementation (kqueue):**

```go
type KqueueMultiplexer struct {
    kqfd int
}

func (k *KqueueMultiplexer) Poll(timeout time.Duration) ([]Event, error) {
    events := make([]syscall.Kevent_t, 128)
    timespec := syscall.NsecToTimespec(timeout.Nanoseconds())

    n, err := syscall.Kevent(k.kqfd, nil, events, &timespec)

    result := make([]Event, n)
    for i := 0; i < n; i++ {
        result[i] = Event{
            FD:   int(events[i].Ident),
            Type: EventTypeRead,
        }
    }

    return result, err
}
```

### 4. IOThread - Per-Client Handler

File: `internal/server/ironhawk/io_thread.go`

```go
type IOThread struct {
    clientFD     int
    shardManager *ShardManager
    readBuffer   []byte
    writeBuffer  []byte
}

func (io *IOThread) Start(ctx context.Context) {
    defer syscall.Close(io.clientFD)

    for {
        select {
        case <-ctx.Done():
            return
        default:
            // Read dari socket
            cmd, err := io.Receive()
            if err != nil {
                return
            }

            // Process command
            result := cmd.Execute(io.shardManager)

            // Write response ke socket
            if err := io.Send(result); err != nil {
                return
            }
        }
    }
}
```

### 5. Wire Protocol

File: `wire/wire.proto` (generated code)

DiceDB menggunakan Protocol Buffers untuk wire protocol:

```protobuf
message Command {
    string cmd = 1;
    repeated string args = 2;
}

message Result {
    Status status = 1;
    string message = 2;
    oneof result {
        GETResult get_res = 3;
        SETResult set_res = 4;
        // ... other result types
    }
}
```

---

## Sistem Reactive (WATCH)

### 1. WatchManager Architecture

File: `internal/watchmanager/watch_manager.go`

```go
type WatchManager struct {
    keyFPMap    map[string]map[uint64]struct{}  // Key → Set<Fingerprints>
    fpClientMap map[uint64]map[int]struct{}     // Fingerprint → Set<ClientFDs>
    fpCmdMap    map[uint64]*wire.Command        // Fingerprint → Command
    mu          sync.RWMutex
}
```

**Data Structure Explanation:**

- `keyFPMap`: Mapping dari key ke semua fingerprints yang watch key tersebut
- `fpClientMap`: Mapping dari fingerprint ke semua clients yang subscribe
- `fpCmdMap`: Mapping dari fingerprint ke command yang di-watch

### 2. Watch Registration

```go
func (wm *WatchManager) HandleWatch(clientFD int, cmd *wire.Command) error {
    wm.mu.Lock()
    defer wm.mu.Unlock()

    // 1. Generate fingerprint dari command
    fingerprint := wm.generateFingerprint(cmd)

    // 2. Extract key dari command
    key := cmd.Args[0]

    // 3. Register di keyFPMap
    if wm.keyFPMap[key] == nil {
        wm.keyFPMap[key] = make(map[uint64]struct{})
    }
    wm.keyFPMap[key][fingerprint] = struct{}{}

    // 4. Register di fpClientMap
    if wm.fpClientMap[fingerprint] == nil {
        wm.fpClientMap[fingerprint] = make(map[int]struct{})
    }
    wm.fpClientMap[fingerprint][clientFD] = struct{}{}

    // 5. Store command di fpCmdMap
    wm.fpCmdMap[fingerprint] = cmd

    // 6. Execute command sekali untuk initial value
    return wm.executeAndSend(clientFD, cmd)
}
```

### 3. Fingerprint Generation

```go
func (wm *WatchManager) generateFingerprint(cmd *wire.Command) uint64 {
    // Gunakan farmhash untuk stable hash
    data := cmd.Cmd + "|" + strings.Join(cmd.Args, "|")
    return farm.Fingerprint64([]byte(data))
}
```

**Mengapa Fingerprint?**
- Identifikasi unique untuk setiap query pattern
- Multiple clients bisa subscribe ke fingerprint yang sama
- Efficient lookup dan notification

### 4. Watch Notification Flow

```go
func (wm *WatchManager) NotifyWatchers(key string) {
    wm.mu.RLock()
    fingerprints := wm.keyFPMap[key]
    wm.mu.RUnlock()

    // Untuk setiap fingerprint yang watch key ini
    for fp := range fingerprints {
        wm.mu.RLock()
        clients := wm.fpClientMap[fp]
        cmd := wm.fpCmdMap[fp]
        wm.mu.RUnlock()

        // Execute command untuk mendapatkan nilai terbaru
        result := cmd.Execute(shardManager)

        // Kirim ke semua subscribed clients
        for clientFD := range clients {
            go wm.sendToClient(clientFD, result)
        }
    }
}
```

### 5. Client-Side Watch Implementation

Dari example chatroom:

```go
// Subscribe ke updates
client.Fire(&wire.Command{
    Cmd:  "GET.WATCH",
    Args: []string{"last_message"},
})

// Listen untuk updates
ch, _ := client.WatchCh()
for resp := range ch {
    // Process update
    onMessage(resp)
}
```

---

## Sistem Eviction

### 1. Eviction Strategy Interface

File: `internal/store/eviction.go`

```go
type EvictionStrategy interface {
    ShouldEvict(store *Store) int
    EvictVictims(store *Store, toEvict int)
    OnAccess(key string, obj *object.Obj, accessType AccessType)
}
```

### 2. LRU Implementation using Max-Heap

File: `internal/store/eviction_primitive.go`

```go
type PrimitiveEvictionStrategy struct {
    maxKeys      int
    evictionRatio float64  // Default 0.1 (evict 10%)
    heap         *maxHeap   // Max heap berdasarkan LastAccessedAt
    mu           sync.Mutex
}

func (p *PrimitiveEvictionStrategy) OnAccess(
    key string,
    obj *object.Obj,
    accessType AccessType,
) {
    p.mu.Lock()
    defer p.mu.Unlock()

    // Update last accessed time
    obj.LastAccessedAt = time.Now().UnixNano()

    // Update position di heap
    p.heap.Update(key, obj.LastAccessedAt)
}
```

### 3. Eviction Trigger

```go
func (p *PrimitiveEvictionStrategy) ShouldEvict(store *Store) int {
    currentSize := store.Len()
    threshold := int(float64(p.maxKeys) * 0.9)  // 90% threshold

    if currentSize > threshold {
        toEvict := int(float64(p.maxKeys) * p.evictionRatio)
        return toEvict
    }

    return 0
}
```

### 4. Victim Selection dan Eviction

```go
func (p *PrimitiveEvictionStrategy) EvictVictims(store *Store, toEvict int) {
    p.mu.Lock()
    defer p.mu.Unlock()

    evicted := 0

    // Pop dari heap (least recently used)
    for evicted < toEvict && !p.heap.IsEmpty() {
        // Heap memberikan item dengan LastAccessedAt tertua
        key := p.heap.Pop()

        // Delete dari store
        store.Delete(key)
        evicted++
    }

    slog.Info("eviction completed",
        slog.Int("evicted", evicted),
        slog.Int("remaining", store.Len()))
}
```

### 5. Max-Heap Implementation

```go
type heapItem struct {
    key       string
    timestamp int64
}

type maxHeap struct {
    items    []*heapItem
    keyIndex map[string]int  // Quick lookup
}

func (h *maxHeap) Push(key string, timestamp int64) {
    item := &heapItem{key: key, timestamp: timestamp}
    h.items = append(h.items, item)
    h.keyIndex[key] = len(h.items) - 1
    h.heapifyUp(len(h.items) - 1)
}

func (h *maxHeap) Pop() string {
    if len(h.items) == 0 {
        return ""
    }

    // Ambil root (oldest item)
    key := h.items[0].key

    // Move last item ke root
    last := len(h.items) - 1
    h.items[0] = h.items[last]
    h.items = h.items[:last]

    delete(h.keyIndex, key)

    if len(h.items) > 0 {
        h.heapifyDown(0)
    }

    return key
}
```

---

## Sistem Autentikasi

### 1. Session-Based Authentication

File: `internal/auth/session.go`

```go
type Session struct {
    ID         string
    UserID     string
    State      SessionState  // Pending, Active, Expired
    CreatedAt  time.Time
    ExpiresAt  time.Time
}

type SessionState int

const (
    SessionStatePending SessionState = iota
    SessionStateActive
    SessionStateExpired
)
```

### 2. User Management

```go
type User struct {
    Username  string
    Passwords []string  // Multiple passwords per user
}

type AuthManager struct {
    users    map[string]*User
    sessions map[string]*Session
    mu       sync.RWMutex
}
```

### 3. Authentication Flow

```go
func (am *AuthManager) Authenticate(username, password string) (*Session, error) {
    am.mu.RLock()
    user, exists := am.users[username]
    am.mu.RUnlock()

    if !exists {
        return nil, errors.New("user not found")
    }

    // Check password menggunakan bcrypt
    if !am.verifyPassword(user, password) {
        return nil, errors.New("invalid password")
    }

    // Create new session
    session := &Session{
        ID:        generateSessionID(),
        UserID:    username,
        State:     SessionStateActive,
        CreatedAt: time.Now(),
        ExpiresAt: time.Now().Add(24 * time.Hour),
    }

    am.mu.Lock()
    am.sessions[session.ID] = session
    am.mu.Unlock()

    return session, nil
}
```

### 4. Password Hashing

```go
func (am *AuthManager) verifyPassword(user *User, password string) bool {
    for _, hashedPwd := range user.Passwords {
        err := bcrypt.CompareHashAndPassword(
            []byte(hashedPwd),
            []byte(password),
        )
        if err == nil {
            return true
        }
    }
    return false
}
```

### 5. Session Validation di IOThread

```go
func (io *IOThread) validateSession() error {
    if config.Config.Password == "" {
        // No password mode - auto activate session
        return nil
    }

    if io.session == nil || io.session.State != SessionStateActive {
        return errors.New("authentication required")
    }

    if time.Now().After(io.session.ExpiresAt) {
        io.session.State = SessionStateExpired
        return errors.New("session expired")
    }

    return nil
}
```

---

## Thread Safety dan Concurrency

### 1. Concurrency Model

DiceDB menggunakan multi-level concurrency:

```
┌─────────────────────────────────────────┐
│  Server (accept connections)            │
│  - Single goroutine untuk accept        │
└─────────────────────────────────────────┘
            ↓
┌─────────────────────────────────────────┐
│  IOThreads (N goroutines)               │
│  - 1 goroutine per client connection    │
│  - Max MaxClients connections           │
└─────────────────────────────────────────┘
            ↓
┌─────────────────────────────────────────┐
│  ShardManager                            │
│  - NumShards = CPU count                │
└─────────────────────────────────────────┘
            ↓
┌─────────────────────────────────────────┐
│  Shards (N goroutines)                  │
│  - 1 goroutine per shard                │
│  - Independent stores                   │
└─────────────────────────────────────────┘
            ↓
┌─────────────────────────────────────────┐
│  ShardThreads (N goroutines)            │
│  - 1 background thread per shard        │
│  - Cron tasks (expiry, eviction)        │
└─────────────────────────────────────────┘
```

### 2. Lock-Free Operations

**sync.Map untuk ITable:**
```go
type RegMap[K comparable, V any] struct {
    m sync.Map  // Lock-free concurrent map
}
```

Keuntungan:
- No explicit locking untuk read operations
- Optimized untuk read-heavy workloads
- Built-in thread safety

### 3. Shard Isolation

**No cross-shard locking:**
```go
func (sm *ShardManager) GetShardForKey(key string) *shard.Shard {
    // Tidak perlu lock karena shard array read-only setelah init
    shardID := sm.GetShardIDForKey(key)
    return sm.shards[shardID]
}
```

Setiap shard independen:
- Separate store per shard
- No shared state between shards
- Parallel processing tanpa contention

### 4. Channel-Based Communication

**Command queue per shard:**
```go
type Shard struct {
    commandQueue chan *Command
}

func (s *Shard) ExecuteAsync(cmd *Command) {
    // Non-blocking send
    select {
    case s.commandQueue <- cmd:
        // Command queued
    default:
        // Queue full, handle error
    }
}
```

### 5. Context-Based Cancellation

**Graceful shutdown:**
```go
func (s *Server) Run(ctx context.Context) {
    // Semua goroutines listen ke ctx.Done()

    go s.AcceptConnections(ctx)

    <-ctx.Done()  // Wait untuk shutdown signal

    // Cleanup
    s.cleanup()
}

func (io *IOThread) Start(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            // Graceful cleanup
            syscall.Close(io.clientFD)
            return
        default:
            // Normal processing
        }
    }
}
```

### 6. Atomic Operations

**Counter updates:**
```go
import "sync/atomic"

type Stats struct {
    totalCommands uint64
    totalErrors   uint64
}

func (s *Stats) IncrementCommands() {
    atomic.AddUint64(&s.totalCommands, 1)
}

func (s *Stats) GetCommands() uint64 {
    return atomic.LoadUint64(&s.totalCommands)
}
```

### 7. Read-Write Locks

**WatchManager:**
```go
func (wm *WatchManager) NotifyWatchers(key string) {
    // Read lock untuk lookup
    wm.mu.RLock()
    fingerprints := wm.keyFPMap[key]
    wm.mu.RUnlock()

    // Minimize lock hold time
    for fp := range fingerprints {
        wm.mu.RLock()
        clients := wm.fpClientMap[fp]
        wm.mu.RUnlock()

        // Send tanpa hold lock
        for clientFD := range clients {
            go wm.sendToClient(clientFD, result)
        }
    }
}
```

**Best Practices:**
- Minimize lock hold time
- Use RLock untuk read operations
- Release locks before expensive operations
- Avoid nested locks (deadlock prevention)

---

## Performance Optimizations

### 1. Zero-Copy Networking
- Direct syscall usage tanpa Go net package overhead
- Memory-mapped buffers untuk read/write

### 2. Object Pooling
```go
var cmdPool = sync.Pool{
    New: func() interface{} {
        return &wire.Command{}
    },
}

func getCommand() *wire.Command {
    return cmdPool.Get().(*wire.Command)
}

func putCommand(cmd *wire.Command) {
    cmd.Reset()
    cmdPool.Put(cmd)
}
```

### 3. Batch Operations
- Eviction dalam batches untuk efisiensi
- WAL buffer writes sebelum flush

### 4. Platform-Specific Optimizations
- epoll untuk Linux (lebih scalable)
- kqueue untuk macOS/BSD
- Compile-time platform selection

---

## Error Handling Patterns

### 1. Command-Level Errors
```go
type CmdRes struct {
    Status  wire.Status
    Message string
    Result  interface{}
}

// Return error dengan status
return &CmdRes{
    Status:  wire.Status_ERR,
    Message: "ERR wrong number of arguments",
}
```

### 2. Store-Level Errors
```go
func (s *Store) Get(key string) (*object.Obj, bool) {
    // Return (nil, false) untuk key not found
    // Tidak throw error untuk normal cases
}
```

### 3. Network-Level Errors
```go
func (io *IOThread) Receive() (*wire.Command, error) {
    n, err := syscall.Read(io.clientFD, io.readBuffer)
    if err != nil {
        if err == syscall.EAGAIN {
            // Non-blocking, no data available
            return nil, nil
        }
        // Real error, close connection
        return nil, err
    }
}
```

---

## Kesimpulan

DiceDB mengimplementasikan arsitektur modern untuk in-memory database dengan fokus pada:

1. **Performance:** Low-level syscalls, lock-free structures, sharding
2. **Scalability:** Multi-core utilization, horizontal sharding
3. **Reliability:** WAL untuk persistence, graceful shutdown
4. **Real-time:** Reactive queries melalui .WATCH feature
5. **Maintainability:** Clean interfaces, modular design

Design patterns utama yang digunakan:
- **Strategy Pattern:** Eviction strategies, WAL implementations
- **Registry Pattern:** Command registration
- **Observer Pattern:** Watch notifications
- **Repository Pattern:** Store abstraction
- **Factory Pattern:** Object creation

Thread safety melalui:
- Shard isolation (no cross-shard locks)
- Lock-free structures (sync.Map)
- Channel-based communication
- Context-based cancellation
- Atomic operations untuk counters

Sistem ini mendemonstrasikan best practices Go programming untuk high-performance network services.
