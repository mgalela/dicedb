# Dokumentasi Teknis DiceDB: Arsitektur Detail dengan C4 Model

## Daftar Isi
1. [C4 Model Overview](#c4-model-overview)
2. [Level 1: System Context](#level-1-system-context)
3. [Level 2: Container Diagram](#level-2-container-diagram)
4. [Level 3: Component Diagram](#level-3-component-diagram)
5. [Level 4: Code Diagram](#level-4-code-diagram)
6. [Design Patterns](#design-patterns)
7. [Interface Design Patterns](#interface-design-patterns)
8. [Critical Architectural Decisions](#critical-architectural-decisions)
9. [Performance Characteristics](#performance-characteristics)
10. [Scalability Considerations](#scalability-considerations)

---

## C4 Model Overview

C4 Model adalah pendekatan untuk visualisasi arsitektur software yang terdiri dari 4 level:

1. **System Context** - Big picture: sistem dan users/systems yang berinteraksi
2. **Container** - High-level technical building blocks (applications, data stores)
3. **Component** - Components dalam setiap container
4. **Code** - Implementasi detail dari components

---

## Level 1: System Context

### Diagram System Context

```
┌──────────────────────────────────────────────────────────────────┐
│                        System Context                             │
└──────────────────────────────────────────────────────────────────┘

    ┌─────────────┐                                   ┌─────────────┐
    │ Web Client  │                                   │Mobile Client│
    │             │                                   │             │
    └──────┬──────┘                                   └──────┬──────┘
           │                                                 │
           │  HTTP/WebSocket                    HTTP/WebSocket│
           │                                                 │
           └────────────────┬───────────────────────────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │                       │
                │   DiceDB System       │
                │                       │
                │  - In-Memory Store    │
                │  - Reactive Queries   │
                │  - Redis-Compatible   │
                │                       │
                └───────────┬───────────┘
                            │
           ┌────────────────┼────────────────┐
           │                │                │
           ▼                ▼                ▼
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │ Backend  │    │  Game    │    │  Chat    │
    │   App    │    │  Server  │    │  Server  │
    └──────────┘    └──────────┘    └──────────┘
         │
         │ Reads/Writes
         ▼
    ┌──────────┐
    │  MySQL   │
    │ Database │
    └──────────┘

    External Systems:
    ┌──────────────┐
    │  Monitoring  │
    │  (Prometheus)│
    └──────────────┘
```

### Aktor dan External Systems

**Users/Clients:**
- Web Applications (menggunakan DiceDB sebagai cache/session store)
- Mobile Applications (real-time data updates)
- Game Servers (leaderboards, real-time state)
- Chat Applications (reactive messaging)
- Backend Services (cache layer untuk database)

**External Systems:**
- Primary Databases (MySQL, PostgreSQL) - DiceDB sebagai cache layer
- Monitoring Systems (Prometheus, Grafana) - untuk metrics
- Log Aggregation (ELK Stack) - untuk centralized logging

**DiceDB System Responsibilities:**
- High-speed in-memory data storage
- Real-time reactive query subscriptions (.WATCH)
- Redis-compatible protocol support
- Horizontal scalability melalui sharding
- Optional persistence via WAL

---

## Level 2: Container Diagram

### Architecture Overview

```
┌────────────────────────────────────────────────────────────────────────┐
│                          DiceDB System                                  │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │                    DiceDB Server Process                        │   │
│  │                                                                  │   │
│  │  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐   │   │
│  │  │  IronHawk    │────▶│ ShardManager │────▶│ WatchManager │   │   │
│  │  │   Engine     │     │              │     │              │   │   │
│  │  │              │     │  8 Shards    │     │  (Reactive)  │   │   │
│  │  └──────┬───────┘     └──────┬───────┘     └──────────────┘   │   │
│  │         │                    │                                 │   │
│  │         │                    │                                 │   │
│  │         ▼                    ▼                                 │   │
│  │  ┌──────────────────────────────────┐                         │   │
│  │  │      Per-Shard Components        │                         │   │
│  │  │                                  │                         │   │
│  │  │  ┌───────┐  ┌────────┐  ┌─────┐ │                         │   │
│  │  │  │ Store │  │ Evict  │  │ WAL │ │                         │   │
│  │  │  │       │  │Strategy│  │     │ │                         │   │
│  │  │  └───────┘  └────────┘  └─────┘ │                         │   │
│  │  │                                  │                         │   │
│  │  └──────────────────────────────────┘                         │   │
│  │                                                                  │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                  File System Storage                          │   │
│  │                                                                  │   │
│  │  /var/lib/dicedb/wal/                                          │   │
│  │    ├── segment-00001.log                                       │   │
│  │    ├── segment-00002.log                                       │   │
│  │    └── segment-00003.log                                       │   │
│  │                                                                  │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              Configuration Files                              │   │
│  │                                                                  │   │
│  │  ~/.dicedb/dicedb.yaml                                         │   │
│  │                                                                  │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                          │
└────────────────────────────────────────────────────────────────────────┘

        ▲                           ▲                        ▲
        │                           │                        │
   TCP:7379                    File I/O                 Config Load
        │                           │                        │
        │                           │                        │
    ┌───┴────┐                 ┌────┴────┐             ┌────┴────┐
    │Clients │                 │  Disk   │             │ Viper   │
    └────────┘                 └─────────┘             └─────────┘
```

### Container Descriptions

#### 1. DiceDB Server Process (Go Application)

**Technology:** Go 1.21+
**Responsibilities:**
- Accept dan manage client connections
- Route commands ke appropriate shards
- Manage reactive subscriptions
- Coordinate persistence operations

**Key Characteristics:**
- Single process, multi-threaded (goroutines)
- Low-level syscall networking untuk performance
- Event-driven architecture
- Graceful shutdown support

#### 2. File System Storage

**Technology:** Local filesystem / Network-attached storage
**Responsibilities:**
- Persist WAL segments
- Store configuration files

**File Structure:**
```
/var/lib/dicedb/
├── wal/
│   ├── segment-00001.log
│   ├── segment-00002.log
│   └── segment-current.log
└── metadata/

~/.dicedb/
└── dicedb.yaml
```

#### 3. Configuration System

**Technology:** Viper (Go config library)
**Responsibilities:**
- Load configuration dari multiple sources
- Merge configs dengan prioritas
- Watch config changes

**Config Sources (priority order):**
1. Command-line flags
2. Environment variables
3. Config file (YAML)
4. Default values

---

## Level 3: Component Diagram

### IronHawk Engine Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                        IronHawk Engine                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌────────────────┐                                                 │
│  │     Server     │                                                 │
│  │                │                                                 │
│  │  - serverFD    │  Accepts new connections                       │
│  │  - host:port   │                                                 │
│  └────────┬───────┘                                                 │
│           │                                                          │
│           │ Accept()                                                │
│           ▼                                                          │
│  ┌────────────────────┐                                             │
│  │  IOThreadManager   │                                             │
│  │                    │  Manages pool of IOThreads                  │
│  │  - threads []      │  (one per client connection)                │
│  │  - maxClients      │                                             │
│  └────────┬───────────┘                                             │
│           │                                                          │
│           │ Create IOThread per connection                         │
│           ▼                                                          │
│  ┌────────────────────────────────────────────┐                    │
│  │         IOThread Pool                      │                    │
│  │                                            │                    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐ │                    │
│  │  │IOThread 1│  │IOThread 2│  │IOThread N│ │                    │
│  │  │          │  │          │  │          │ │                    │
│  │  │ clientFD │  │ clientFD │  │ clientFD │ │                    │
│  │  │ session  │  │ session  │  │ session  │ │                    │
│  │  │ buffers  │  │ buffers  │  │ buffers  │ │                    │
│  │  └──────────┘  └──────────┘  └──────────┘ │                    │
│  │                                            │                    │
│  └────────┬───────────────────────────────────┘                    │
│           │                                                          │
│           │ Read/Write via                                         │
│           ▼                                                          │
│  ┌────────────────────┐                                             │
│  │  IOMultiplexer     │  Platform-specific I/O                     │
│  │                    │                                             │
│  │  Linux: epoll      │  High-performance event notification       │
│  │  Darwin: kqueue    │                                             │
│  └────────────────────┘                                             │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

### ShardManager Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                        ShardManager                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌───────────────────────────────────────────────────────┐          │
│  │            Command Router                             │          │
│  │                                                        │          │
│  │  GetShardForKey(key) → xxhash(key) % numShards       │          │
│  └───────────────────┬───────────────────────────────────┘          │
│                      │                                               │
│                      │ Route commands                               │
│                      ▼                                               │
│  ┌──────────────────────────────────────────────────────┐           │
│  │              Shard Array [8]                         │           │
│  │                                                       │           │
│  │  ┌──────┐  ┌──────┐  ┌──────┐  ...  ┌──────┐       │           │
│  │  │Shard0│  │Shard1│  │Shard2│       │Shard7│       │           │
│  │  └───┬──┘  └───┬──┘  └───┬──┘       └───┬──┘       │           │
│  └──────┼─────────┼─────────┼───────────────┼──────────┘           │
│         │         │         │               │                       │
│         ▼         ▼         ▼               ▼                       │
│  Each Shard Contains:                                               │
│  ┌─────────────────────────────────────────────┐                   │
│  │  Shard                                      │                   │
│  │  ┌──────────────────────────────────────┐  │                   │
│  │  │  Store (Key-Value Store)             │  │                   │
│  │  │  ┌─────────────────────────────────┐ │  │                   │
│  │  │  │ ITable<string, *Obj>            │ │  │                   │
│  │  │  │  - sync.Map based               │ │  │                   │
│  │  │  │  - Thread-safe operations       │ │  │                   │
│  │  │  └─────────────────────────────────┘ │  │                   │
│  │  │                                      │  │                   │
│  │  │  ┌─────────────────────────────────┐ │  │                   │
│  │  │  │ ITable<*Obj, int64>             │ │  │                   │
│  │  │  │  - Expiration timestamps        │ │  │                   │
│  │  │  └─────────────────────────────────┘ │  │                   │
│  │  └──────────────────────────────────────┘  │                   │
│  │                                             │                   │
│  │  ┌──────────────────────────────────────┐  │                   │
│  │  │  EvictionStrategy                    │  │                   │
│  │  │  - LRU heap                          │  │                   │
│  │  │  - OnAccess tracking                 │  │                   │
│  │  │  - Batch eviction                    │  │                   │
│  │  └──────────────────────────────────────┘  │                   │
│  │                                             │                   │
│  │  ┌──────────────────────────────────────┐  │                   │
│  │  │  ShardThread                         │  │                   │
│  │  │  - Cron tasks (1s ticker)            │  │                   │
│  │  │  - Cleanup expired keys              │  │                   │
│  │  │  - Trigger eviction                  │  │                   │
│  │  │  - Sync WAL                          │  │                   │
│  │  └──────────────────────────────────────┘  │                   │
│  │                                             │                   │
│  │  ┌──────────────────────────────────────┐  │                   │
│  │  │  WAL (optional)                      │  │                   │
│  │  │  - Command logging                   │  │                   │
│  │  │  - Segment rotation                  │  │                   │
│  │  │  - Recovery on startup               │  │                   │
│  │  └──────────────────────────────────────┘  │                   │
│  └─────────────────────────────────────────────┘                   │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

### WatchManager Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                        WatchManager                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌───────────────────────────────────────────────────────┐          │
│  │         Registration System                            │          │
│  │                                                        │          │
│  │  HandleWatch(clientFD, cmd)                           │          │
│  │    1. Generate fingerprint from command               │          │
│  │    2. Register in maps                                │          │
│  │    3. Execute and send initial value                  │          │
│  └───────────────────┬───────────────────────────────────┘          │
│                      │                                               │
│                      ▼                                               │
│  ┌──────────────────────────────────────────────────────┐           │
│  │           Three Core Maps                            │           │
│  │                                                       │           │
│  │  ┌─────────────────────────────────────────────┐    │           │
│  │  │ keyFPMap                                    │    │           │
│  │  │   map[string]map[uint64]struct{}            │    │           │
│  │  │                                             │    │           │
│  │  │   "user:123" → {fp1, fp2, fp3}              │    │           │
│  │  │   "counter"  → {fp4}                        │    │           │
│  │  └─────────────────────────────────────────────┘    │           │
│  │                                                       │           │
│  │  ┌─────────────────────────────────────────────┐    │           │
│  │  │ fpClientMap                                 │    │           │
│  │  │   map[uint64]map[int]struct{}               │    │           │
│  │  │                                             │    │           │
│  │  │   fp1 → {clientFD_1, clientFD_2}            │    │           │
│  │  │   fp2 → {clientFD_3}                        │    │           │
│  │  └─────────────────────────────────────────────┘    │           │
│  │                                                       │           │
│  │  ┌─────────────────────────────────────────────┐    │           │
│  │  │ fpCmdMap                                    │    │           │
│  │  │   map[uint64]*wire.Command                  │    │           │
│  │  │                                             │    │           │
│  │  │   fp1 → GET.WATCH user:123                  │    │           │
│  │  │   fp2 → ZRANGE.WATCH leaderboard 0 10       │    │           │
│  │  └─────────────────────────────────────────────┘    │           │
│  └──────────────────────────────────────────────────────┘           │
│                                                                       │
│  ┌───────────────────────────────────────────────────────┐          │
│  │         Notification System                            │          │
│  │                                                        │          │
│  │  NotifyWatchers(key)                                  │          │
│  │    1. Get fingerprints watching this key              │          │
│  │    2. For each fingerprint:                           │          │
│  │       - Get subscribed clients                        │          │
│  │       - Execute command for latest value              │          │
│  │       - Send to all clients                           │          │
│  └────────────────────────────────────────────────────────┘          │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

### Command System Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                     Command Processing System                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌───────────────────────────────────────────────────────┐          │
│  │         CommandRegistry                                │          │
│  │         (Global Singleton)                             │          │
│  │                                                        │          │
│  │  map[string]*CommandMeta                              │          │
│  │                                                        │          │
│  │  "GET"    → CommandMeta{...}                          │          │
│  │  "SET"    → CommandMeta{...}                          │          │
│  │  "ZADD"   → CommandMeta{...}                          │          │
│  │  ...                                                   │          │
│  └───────────────────┬───────────────────────────────────┘          │
│                      │                                               │
│                      │ Lookup                                       │
│                      ▼                                               │
│  ┌──────────────────────────────────────────────────────┐           │
│  │           CommandMeta                                │           │
│  │                                                       │           │
│  │  ┌─────────────────────────────────────────────┐    │           │
│  │  │ Metadata                                    │    │           │
│  │  │  - Name: string                             │    │           │
│  │  │  - Syntax: string                           │    │           │
│  │  │  - Help: string                             │    │           │
│  │  │  - IsWatchable: bool                        │    │           │
│  │  └─────────────────────────────────────────────┘    │           │
│  │                                                       │           │
│  │  ┌─────────────────────────────────────────────┐    │           │
│  │  │ Execution Functions                         │    │           │
│  │  │                                             │    │           │
│  │  │  Execute(sm, args) → CmdRes                 │    │           │
│  │  │    - Shard coordination                     │    │           │
│  │  │    - Multi-shard operations                 │    │           │
│  │  │                                             │    │           │
│  │  │  Eval(store, args) → CmdRes                 │    │           │
│  │  │    - Direct store operations                │    │           │
│  │  │    - Single-shard execution                 │    │           │
│  │  └─────────────────────────────────────────────┘    │           │
│  └──────────────────────────────────────────────────────┘           │
│                                                                       │
│  ┌───────────────────────────────────────────────────────┐          │
│  │         Command Types & Handlers                       │          │
│  │                                                        │          │
│  │  String Commands                                      │          │
│  │    GET, SET, INCR, DECR, MGET, MSET, ...             │          │
│  │                                                        │          │
│  │  Hash Commands                                        │          │
│  │    HGET, HSET, HGETALL, HMGET, HDEL, ...             │          │
│  │                                                        │          │
│  │  List Commands                                        │          │
│  │    LPUSH, RPUSH, LPOP, RPOP, LRANGE, ...             │          │
│  │                                                        │          │
│  │  Set Commands                                         │          │
│  │    SADD, SREM, SMEMBERS, SISMEMBER, ...              │          │
│  │                                                        │          │
│  │  Sorted Set Commands                                  │          │
│  │    ZADD, ZRANGE, ZREVRANGE, ZINCRBY, ...             │          │
│  │                                                        │          │
│  │  Watch Commands (Reactive)                            │          │
│  │    GET.WATCH, ZRANGE.WATCH, ...                      │          │
│  └────────────────────────────────────────────────────────┘          │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Level 4: Code Diagram

### Store Implementation Detail

```go
┌─────────────────────────────────────────────────────────────────────┐
│                    Store Implementation                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  type Store struct {                                                 │
│      store   ITable[string, *object.Obj]  // Main storage           │
│      expires ITable[*object.Obj, int64]   // Expiration tracking    │
│      mu      sync.RWMutex                 // Concurrency control    │
│      evictionStrategy EvictionStrategy     // Pluggable eviction    │
│  }                                                                    │
│                                                                       │
│  ┌───────────────────────────────────────────────────────┐          │
│  │  ITable[K, V] Interface                               │          │
│  │                                                        │          │
│  │  Put(key K, value V)                                  │          │
│  │  Get(key K) (V, bool)                                 │          │
│  │  Delete(key K)                                        │          │
│  │  Len() int                                            │          │
│  │  All(func(K, V) bool)                                 │          │
│  └───────────────────┬───────────────────────────────────┘          │
│                      │                                               │
│                      │ implements                                   │
│                      ▼                                               │
│  ┌──────────────────────────────────────────────────────┐           │
│  │  RegMap[K, V] struct                                 │           │
│  │                                                       │           │
│  │    m sync.Map                                        │           │
│  │                                                       │           │
│  │  func (r *RegMap[K,V]) Put(k K, v V) {              │           │
│  │      r.m.Store(k, v)                                 │           │
│  │  }                                                    │           │
│  │                                                       │           │
│  │  func (r *RegMap[K,V]) Get(k K) (V, bool) {         │           │
│  │      val, ok := r.m.Load(k)                          │           │
│  │      if !ok { return zero, false }                   │           │
│  │      return val.(V), true                            │           │
│  │  }                                                    │           │
│  └──────────────────────────────────────────────────────┘           │
│                                                                       │
│  ┌───────────────────────────────────────────────────────┐          │
│  │  Core Operations                                       │          │
│  │                                                        │          │
│  │  func (s *Store) Get(key string) (*Obj, bool) {       │          │
│  │      obj, found := s.store.Get(key)                   │          │
│  │      if !found { return nil, false }                  │          │
│  │                                                        │          │
│  │      // Check expiration                              │          │
│  │      if s.hasExpired(obj) {                           │          │
│  │          s.Delete(key)                                │          │
│  │          return nil, false                            │          │
│  │      }                                                 │          │
│  │                                                        │          │
│  │      // Update LRU                                    │          │
│  │      s.evictionStrategy.OnAccess(                     │          │
│  │          key, obj, AccessTypeRead)                    │          │
│  │                                                        │          │
│  │      return obj, true                                 │          │
│  │  }                                                     │          │
│  │                                                        │          │
│  │  func (s *Store) Set(key string, obj *Obj) {          │          │
│  │      s.store.Put(key, obj)                            │          │
│  │                                                        │          │
│  │      if obj.ExpiresAt > 0 {                           │          │
│  │          s.expires.Put(obj, obj.ExpiresAt)            │          │
│  │      }                                                 │          │
│  │                                                        │          │
│  │      s.evictionStrategy.OnAccess(                     │          │
│  │          key, obj, AccessTypeWrite)                   │          │
│  │                                                        │          │
│  │      if s.shouldEvict() { s.evict() }                 │          │
│  │      s.notifyWatchers(key)                            │          │
│  │  }                                                     │          │
│  └────────────────────────────────────────────────────────┘          │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

### Object Type System Detail

```go
┌─────────────────────────────────────────────────────────────────────┐
│                    Object Type System                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  type Obj struct {                                                   │
│      Type           Type          // Object type enum               │
│      Value          interface{}   // Polymorphic value              │
│      LastAccessedAt int64          // For LRU tracking              │
│  }                                                                    │
│                                                                       │
│  type Type int                                                       │
│                                                                       │
│  const (                                                             │
│      TypeString     Type = iota                                     │
│      TypeInt                                                         │
│      TypeFloat                                                       │
│      TypeJSON                                                        │
│      TypeByteArray                                                   │
│      TypeSet                                                         │
│      TypeSortedSet                                                   │
│      TypeHashMap                                                     │
│      TypeBloomFilter                                                 │
│      TypeHyperLogLog                                                 │
│  )                                                                    │
│                                                                       │
│  ┌───────────────────────────────────────────────────────┐          │
│  │  Type Assertions                                       │          │
│  │                                                        │          │
│  │  func AssertType(obj *Obj, expected Type) error {     │          │
│  │      if obj.Type != expected {                        │          │
│  │          return ErrWrongType                          │          │
│  │      }                                                 │          │
│  │      return nil                                       │          │
│  │  }                                                     │          │
│  │                                                        │          │
│  │  func AssertTypes(obj *Obj, types []Type) error {     │          │
│  │      for _, t := range types {                        │          │
│  │          if obj.Type == t { return nil }              │          │
│  │      }                                                 │          │
│  │      return ErrWrongType                              │          │
│  │  }                                                     │          │
│  └────────────────────────────────────────────────────────┘          │
│                                                                       │
│  ┌───────────────────────────────────────────────────────┐          │
│  │  Type-Specific Implementations                         │          │
│  │                                                        │          │
│  │  String:                                              │          │
│  │    Value: string                                      │          │
│  │                                                        │          │
│  │  Int:                                                 │          │
│  │    Value: int64                                       │          │
│  │                                                        │          │
│  │  Set:                                                 │          │
│  │    Value: map[string]struct{}                         │          │
│  │                                                        │          │
│  │  SortedSet:                                           │          │
│  │    Value: *SortedSet                                  │          │
│  │      type SortedSet struct {                          │          │
│  │          members map[string]float64                   │          │
│  │          sorted  []SortedSetEntry                     │          │
│  │      }                                                 │          │
│  │                                                        │          │
│  │  HashMap:                                             │          │
│  │    Value: map[string]string                           │          │
│  │                                                        │          │
│  │  JSON:                                                │          │
│  │    Value: interface{} (parsed JSON)                   │          │
│  └────────────────────────────────────────────────────────┘          │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

### Eviction Strategy Detail

```go
┌─────────────────────────────────────────────────────────────────────┐
│                Eviction Strategy Implementation                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  type EvictionStrategy interface {                                   │
│      ShouldEvict(store *Store) int                                   │
│      EvictVictims(store *Store, toEvict int)                         │
│      OnAccess(key string, obj *Obj, accessType AccessType)           │
│  }                                                                    │
│                                                                       │
│  ┌───────────────────────────────────────────────────────┐          │
│  │  PrimitiveEvictionStrategy                             │          │
│  │                                                        │          │
│  │  type PrimitiveEvictionStrategy struct {              │          │
│  │      maxKeys       int                                │          │
│  │      evictionRatio float64                            │          │
│  │      heap          *maxHeap                           │          │
│  │      mu            sync.Mutex                         │          │
│  │  }                                                     │          │
│  │                                                        │          │
│  │  func (p *PrimitiveEvictionStrategy)                  │          │
│  │       ShouldEvict(store *Store) int {                 │          │
│  │                                                        │          │
│  │      current := store.Len()                           │          │
│  │      threshold := int(float64(p.maxKeys) * 0.9)       │          │
│  │                                                        │          │
│  │      if current > threshold {                         │          │
│  │          return int(float64(p.maxKeys) *              │          │
│  │                     p.evictionRatio)                  │          │
│  │      }                                                 │          │
│  │      return 0                                         │          │
│  │  }                                                     │          │
│  │                                                        │          │
│  │  func (p *PrimitiveEvictionStrategy)                  │          │
│  │       EvictVictims(store *Store, toEvict int) {       │          │
│  │                                                        │          │
│  │      p.mu.Lock()                                      │          │
│  │      defer p.mu.Unlock()                              │          │
│  │                                                        │          │
│  │      evicted := 0                                     │          │
│  │      for evicted < toEvict && !p.heap.IsEmpty() {    │          │
│  │          key := p.heap.Pop()                          │          │
│  │          store.Delete(key)                            │          │
│  │          evicted++                                    │          │
│  │      }                                                 │          │
│  │  }                                                     │          │
│  │                                                        │          │
│  │  func (p *PrimitiveEvictionStrategy)                  │          │
│  │       OnAccess(key string, obj *Obj,                  │          │
│  │                accessType AccessType) {               │          │
│  │                                                        │          │
│  │      p.mu.Lock()                                      │          │
│  │      defer p.mu.Unlock()                              │          │
│  │                                                        │          │
│  │      obj.LastAccessedAt = time.Now().UnixNano()       │          │
│  │      p.heap.Update(key, obj.LastAccessedAt)           │          │
│  │  }                                                     │          │
│  └────────────────────────────────────────────────────────┘          │
│                                                                       │
│  ┌───────────────────────────────────────────────────────┐          │
│  │  Max-Heap for LRU                                      │          │
│  │                                                        │          │
│  │  type maxHeap struct {                                │          │
│  │      items    []*heapItem                             │          │
│  │      keyIndex map[string]int                          │          │
│  │  }                                                     │          │
│  │                                                        │          │
│  │  type heapItem struct {                               │          │
│  │      key       string                                 │          │
│  │      timestamp int64                                  │          │
│  │  }                                                     │          │
│  │                                                        │          │
│  │  // Heap maintains oldest items at top                │          │
│  │  // (smaller timestamp = higher priority for eviction)│          │
│  │                                                        │          │
│  │  func (h *maxHeap) Push(key string, ts int64)         │          │
│  │  func (h *maxHeap) Pop() string                       │          │
│  │  func (h *maxHeap) Update(key string, ts int64)       │          │
│  │  func (h *maxHeap) heapifyUp(index int)               │          │
│  │  func (h *maxHeap) heapifyDown(index int)             │          │
│  └────────────────────────────────────────────────────────┘          │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

### WAL Implementation Detail

```go
┌─────────────────────────────────────────────────────────────────────┐
│                    WAL (Write-Ahead Log) Implementation              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  type WAL interface {                                                │
│      Init() error                                                    │
│      Stop()                                                          │
│      LogCommand(c *wire.Command) error                               │
│      ReplayCommand(cb func(c *wire.Command) error) error             │
│  }                                                                    │
│                                                                       │
│  ┌───────────────────────────────────────────────────────┐          │
│  │  walForge Implementation                               │          │
│  │                                                        │          │
│  │  type walForge struct {                               │          │
│  │      logDir          string                           │          │
│  │      bufferSizeMB    int                              │          │
│  │      buffer          []byte                           │          │
│  │      bufferPos       int                              │          │
│  │      currentFile     *os.File                         │          │
│  │      currentSegment  int                              │          │
│  │      rotationMode    string                           │          │
│  │      maxSegmentSize  int64                            │          │
│  │      rotationTime    time.Duration                    │          │
│  │      lastRotation    time.Time                        │          │
│  │      syncInterval    time.Duration                    │          │
│  │      mu              sync.Mutex                       │          │
│  │  }                                                     │          │
│  │                                                        │          │
│  │  func (w *walForge) LogCommand(cmd *wire.Command)     │          │
│  │                              error {                   │          │
│  │      w.mu.Lock()                                      │          │
│  │      defer w.mu.Unlock()                              │          │
│  │                                                        │          │
│  │      // 1. Serialize command (protobuf)               │          │
│  │      data, err := proto.Marshal(cmd)                  │          │
│  │      if err != nil { return err }                     │          │
│  │                                                        │          │
│  │      // 2. Write to buffer                            │          │
│  │      if w.bufferPos + len(data) > len(w.buffer) {    │          │
│  │          w.flush()                                    │          │
│  │      }                                                 │          │
│  │                                                        │          │
│  │      copy(w.buffer[w.bufferPos:], data)               │          │
│  │      w.bufferPos += len(data)                         │          │
│  │                                                        │          │
│  │      // 3. Check rotation                             │          │
│  │      if w.shouldRotate() {                            │          │
│  │          w.rotate()                                   │          │
│  │      }                                                 │          │
│  │                                                        │          │
│  │      return nil                                       │          │
│  │  }                                                     │          │
│  │                                                        │          │
│  │  func (w *walForge) flush() error {                   │          │
│  │      if w.bufferPos == 0 { return nil }               │          │
│  │                                                        │          │
│  │      _, err := w.currentFile.Write(                   │          │
│  │          w.buffer[:w.bufferPos])                      │          │
│  │      if err != nil { return err }                     │          │
│  │                                                        │          │
│  │      w.currentFile.Sync()  // fsync                   │          │
│  │      w.bufferPos = 0                                  │          │
│  │                                                        │          │
│  │      return nil                                       │          │
│  │  }                                                     │          │
│  │                                                        │          │
│  │  func (w *walForge) shouldRotate() bool {             │          │
│  │      switch w.rotationMode {                          │          │
│  │      case "time":                                     │          │
│  │          return time.Since(w.lastRotation) >          │          │
│  │                 w.rotationTime                        │          │
│  │      case "segment-size":                             │          │
│  │          stat, _ := w.currentFile.Stat()              │          │
│  │          return stat.Size() > w.maxSegmentSize        │          │
│  │      }                                                 │          │
│  │      return false                                     │          │
│  │  }                                                     │          │
│  │                                                        │          │
│  │  func (w *walForge) rotate() error {                  │          │
│  │      // 1. Flush current buffer                       │          │
│  │      w.flush()                                        │          │
│  │                                                        │          │
│  │      // 2. Close current file                         │          │
│  │      w.currentFile.Close()                            │          │
│  │                                                        │          │
│  │      // 3. Create new segment                         │          │
│  │      w.currentSegment++                               │          │
│  │      filename := fmt.Sprintf("%s/segment-%05d.log",  │          │
│  │          w.logDir, w.currentSegment)                  │          │
│  │                                                        │          │
│  │      file, err := os.Create(filename)                 │          │
│  │      if err != nil { return err }                     │          │
│  │                                                        │          │
│  │      w.currentFile = file                             │          │
│  │      w.lastRotation = time.Now()                      │          │
│  │                                                        │          │
│  │      return nil                                       │          │
│  │  }                                                     │          │
│  │                                                        │          │
│  │  func (w *walForge) ReplayCommand(                    │          │
│  │      callback func(*wire.Command) error) error {      │          │
│  │                                                        │          │
│  │      // 1. Get all segment files sorted               │          │
│  │      files := w.getSortedSegments()                   │          │
│  │                                                        │          │
│  │      // 2. Replay each segment                        │          │
│  │      for _, file := range files {                     │          │
│  │          data, _ := os.ReadFile(file)                 │          │
│  │                                                        │          │
│  │          // 3. Deserialize commands                   │          │
│  │          offset := 0                                  │          │
│  │          for offset < len(data) {                     │          │
│  │              var cmd wire.Command                     │          │
│  │              err := proto.Unmarshal(                  │          │
│  │                  data[offset:], &cmd)                 │          │
│  │              if err != nil { break }                  │          │
│  │                                                        │          │
│  │              // 4. Execute callback                   │          │
│  │              if err := callback(&cmd); err != nil {   │          │
│  │                  return err                           │          │
│  │              }                                         │          │
│  │                                                        │          │
│  │              offset += proto.Size(&cmd)               │          │
│  │          }                                             │          │
│  │      }                                                 │          │
│  │                                                        │          │
│  │      return nil                                       │          │
│  │  }                                                     │          │
│  └────────────────────────────────────────────────────────┘          │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Design Patterns

### 1. Strategy Pattern

**Digunakan di:** Eviction Strategy, WAL Implementation

```go
// Interface untuk strategi
type EvictionStrategy interface {
    ShouldEvict(store *Store) int
    EvictVictims(store *Store, toEvict int)
    OnAccess(key string, obj *Obj, accessType AccessType)
}

// Multiple implementasi
type PrimitiveEvictionStrategy struct { ... }  // LRU
type LFUEvictionStrategy struct { ... }         // LFU (future)
type RandomEvictionStrategy struct { ... }      // Random (future)

// Usage - pluggable
store := &Store{
    evictionStrategy: &PrimitiveEvictionStrategy{...},
}
```

**Keuntungan:**
- Easy untuk add eviction algorithms baru
- Testable secara independen
- Runtime swappable

### 2. Registry Pattern

**Digunakan di:** Command System

```go
// Global registry
var CommandRegistry = make(map[string]*CommandMeta)

// Self-registration di init()
func init() {
    CommandRegistry["GET"] = &CommandMeta{
        Name: "GET",
        Eval: evalGET,
        Execute: executeGET,
    }
}

// Lookup and execute
func executeCommand(cmdName string, args []string) *CmdRes {
    meta, exists := CommandRegistry[cmdName]
    if !exists {
        return &CmdRes{Status: wire.Status_ERR, Message: "unknown command"}
    }
    return meta.Execute(shardManager, args)
}
```

**Keuntungan:**
- Extensible - add commands tanpa modify core
- Automatic registration
- Centralized metadata

### 3. Observer Pattern

**Digunakan di:** Watch/Reactive System

```go
// WatchManager bertindak sebagai Subject
type WatchManager struct {
    keyFPMap    map[string]map[uint64]struct{}  // Observers per key
    fpClientMap map[uint64]map[int]struct{}     // Client FDs (observers)
}

// Subscribe (attach observer)
func (wm *WatchManager) HandleWatch(clientFD int, cmd *wire.Command) {
    fp := generateFingerprint(cmd)
    key := cmd.Args[0]

    // Register observer
    wm.keyFPMap[key][fp] = struct{}{}
    wm.fpClientMap[fp][clientFD] = struct{}{}
}

// Notify observers
func (wm *WatchManager) NotifyWatchers(key string) {
    for fp := range wm.keyFPMap[key] {
        for clientFD := range wm.fpClientMap[fp] {
            // Notify each observer
            sendUpdate(clientFD, result)
        }
    }
}
```

**Keuntungan:**
- Decoupled notification system
- Multiple observers per subject
- Dynamic subscription/unsubscription

### 4. Factory Pattern

**Digunakan di:** Object Creation

```go
func NewObj(value interface{}, expiresAt int64, objType Type) *Obj {
    return &Obj{
        Type:           objType,
        Value:          value,
        ExpiresAt:      expiresAt,
        LastAccessedAt: time.Now().UnixNano(),
    }
}

// Type-specific factories
func NewString(value string, ttl time.Duration) *Obj {
    expiresAt := 0
    if ttl > 0 {
        expiresAt = time.Now().Add(ttl).Unix()
    }
    return NewObj(value, expiresAt, TypeString)
}

func NewSortedSet() *Obj {
    return NewObj(&SortedSet{
        members: make(map[string]float64),
        sorted:  make([]SortedSetEntry, 0),
    }, 0, TypeSortedSet)
}
```

### 5. Adapter Pattern

**Digunakan di:** IOMultiplexer (Platform Abstraction)

```go
// Interface umum
type IOMultiplexer interface {
    Subscribe(event Event) error
    Poll(timeout time.Duration) ([]Event, error)
    Close() error
}

// Platform-specific adapters
type EpollMultiplexer struct {  // Linux
    epfd int
}

type KqueueMultiplexer struct {  // Darwin/BSD
    kqfd int
}

// Factory function memilih adapter berdasarkan platform
func NewIOMultiplexer() IOMultiplexer {
    if runtime.GOOS == "linux" {
        return &EpollMultiplexer{}
    }
    return &KqueueMultiplexer{}
}
```

**Keuntungan:**
- Platform-agnostic code
- Easy testing dengan mock implementations
- Clean separation of platform-specific code

### 6. Command Pattern

**Digunakan di:** Command Execution System

```go
type Command struct {
    Cmd  string
    Args []string
}

type CommandMeta struct {
    Name    string
    Execute func(*ShardManager, []string) *CmdRes
    Eval    func(*Store, []string) *CmdRes
}

// Encapsulates action sebagai object
func (cmd *Command) Execute(sm *ShardManager) *CmdRes {
    meta := CommandRegistry[cmd.Cmd]
    return meta.Execute(sm, cmd.Args)
}
```

### 7. Template Method Pattern

**Digunakan di:** Command Execution Flow

```go
// Template method di base
func executeCommand(sm *ShardManager, args []string) *CmdRes {
    // 1. Validate (template step)
    if err := validate(args); err != nil {
        return errorResult(err)
    }

    // 2. Get shard (template step)
    shard := sm.GetShardForKey(args[0])

    // 3. Execute (hook for subclass/specific command)
    return shard.store.Eval(specificEvalFunc, args)
}
```

---

## Interface Design Patterns

### 1. Generic Interface Pattern

**ITable[K, V] - Type-Safe Generic Map**

```go
type ITable[K comparable, V any] interface {
    Put(key K, value V)
    Get(key K) (V, bool)
    Delete(key K)
    Len() int
    All(func(k K, obj V) bool)
}
```

**Keuntungan:**
- Type safety dengan Go generics
- Reusable untuk berbagai tipe K/V
- Abstraksi dari implementasi konkrit
- Easy mocking untuk testing

**Implementasi:**

```go
// Concrete implementation
type RegMap[K comparable, V any] struct {
    m sync.Map
}

// Can swap implementations
type HashTable[K comparable, V any] struct {
    buckets []bucket
    mu      sync.RWMutex
}
```

### 2. Small Interface Principle

DiceDB mengikuti prinsip "accept interfaces, return structs":

```go
// Small, focused interfaces
type EvictionStrategy interface {
    ShouldEvict(store *Store) int
    EvictVictims(store *Store, toEvict int)
    OnAccess(key string, obj *Obj, accessType AccessType)
}

type WAL interface {
    Init() error
    Stop()
    LogCommand(c *wire.Command) error
    ReplayCommand(cb func(c *wire.Command) error) error
}
```

**Keuntungan:**
- Easy mocking
- Loose coupling
- Better testability
- Clear contracts

### 3. Functional Options Pattern

**Untuk konfigurasi Store:**

```go
type StoreOption func(*Store)

func WithMaxKeys(max int) StoreOption {
    return func(s *Store) {
        s.evictionStrategy = &PrimitiveEvictionStrategy{
            maxKeys: max,
        }
    }
}

func WithWAL(wal WAL) StoreOption {
    return func(s *Store) {
        s.wal = wal
    }
}

// Usage
store := NewStore(
    WithMaxKeys(10000),
    WithWAL(walInstance),
)
```

### 4. Interface Composition

```go
// Small interfaces
type Reader interface {
    Read(key string) (*Obj, bool)
}

type Writer interface {
    Write(key string, obj *Obj)
}

type Deleter interface {
    Delete(key string)
}

// Composed interface
type Storage interface {
    Reader
    Writer
    Deleter
}
```

---

## Critical Architectural Decisions

### 1. Sharding Architecture

**Decision:** Shard-per-core dengan consistent hashing

**Rationale:**
- Maximize CPU utilization
- Minimize lock contention
- Predictable performance scaling
- No cross-shard transactions needed untuk single-key ops

**Trade-offs:**
- Multi-key operations lebih kompleks
- Memory overhead per shard
- Rebalancing pada resize

**Implementation:**
```go
// xxhash untuk distribution
func (sm *ShardManager) GetShardIDForKey(key string) int {
    hash := xxhash.Sum64String(key)
    return int(hash % uint64(sm.numShards))
}
```

**Critical Considerations:**
- Shard count harus fixed di startup (no dynamic resharding)
- Multi-key operations perlu careful coordination
- Monitor shard balance untuk hotspots

### 2. Low-Level Networking

**Decision:** Direct syscall networking via epoll/kqueue

**Rationale:**
- Eliminate Go runtime overhead
- Full control over I/O buffering
- Better performance untuk high-throughput
- Reduced garbage collection pressure

**Trade-offs:**
- Platform-specific code
- More complex error handling
- Loss of Go's nice abstractions

**Implementation:**
```go
// Direct syscall usage
fd, _ := syscall.Socket(syscall.AF_INET, syscall.SOCK_STREAM, 0)
syscall.Bind(fd, &addr)
syscall.Listen(fd, maxClients)

// epoll for event notification
epfd, _ := syscall.EpollCreate1(0)
syscall.EpollCtl(epfd, syscall.EPOLL_CTL_ADD, fd, &event)
```

**Critical Considerations:**
- Requires platform-specific implementations
- Error handling crucial (EAGAIN, EINTR)
- Buffer management critical untuk performance

### 3. Reactive Queries (.WATCH)

**Decision:** Fingerprint-based subscription system

**Rationale:**
- Efficient multi-client subscriptions
- Stable query identification
- Deduplication of identical queries
- Scalable notification system

**Trade-offs:**
- Memory overhead untuk tracking
- Complexity dalam notification logic
- Potential for stale subscriptions

**Implementation:**
```go
type WatchManager struct {
    keyFPMap    map[string]map[uint64]struct{}
    fpClientMap map[uint64]map[int]struct{}
    fpCmdMap    map[uint64]*wire.Command
}
```

**Critical Considerations:**
- Client cleanup saat disconnect
- Memory bounds untuk subscriptions
- Notification ordering guarantees

### 4. sync.Map untuk Storage

**Decision:** Gunakan sync.Map sebagai underlying storage

**Rationale:**
- Lock-free reads
- Built-in thread safety
- Optimized untuk read-heavy workloads
- Good performance characteristics

**Trade-offs:**
- No ordering guarantees
- Limited API (no size, iteration tricky)
- Memory tidak immediately freed

**Critical Considerations:**
- Tidak cocok untuk write-heavy workloads
- Iteration via `All()` bisa expensive
- Consider alternative untuk specific use cases

### 5. Optional WAL

**Decision:** WAL optional, disabled by default

**Rationale:**
- Pure in-memory untuk maximum performance
- WAL untuk durability when needed
- User choice pada performance vs durability trade-off

**Implementation:**
```go
if config.EnableWAL {
    shard.wal = walforge.New(config.WALDir)
}

func (s *Store) Set(key string, obj *Obj) {
    s.store.Put(key, obj)

    if s.wal != nil {
        s.wal.LogCommand(&wire.Command{Cmd: "SET", Args: []string{key, ...}})
    }
}
```

**Critical Considerations:**
- WAL replay saat startup bisa slow
- Segment rotation strategy penting
- Disk I/O dapat bottleneck

---

## Performance Characteristics

### 1. Time Complexity

**Core Operations:**

| Operation | Time Complexity | Notes |
|-----------|----------------|-------|
| GET | O(1) average | sync.Map lookup |
| SET | O(1) average + O(log n) eviction update | Heap update for LRU |
| DELETE | O(1) average | sync.Map delete |
| ZADD | O(log n) | Sorted set insertion |
| ZRANGE | O(log n + m) | n = set size, m = range size |
| SADD | O(1) | Set insertion |
| HGET | O(1) | Hash field lookup |

**Sharding Operations:**

| Operation | Time Complexity | Notes |
|-----------|----------------|-------|
| GetShardForKey | O(1) | xxhash + modulo |
| MGET (multi-key) | O(k) | k = number of keys |
| MSET (multi-key) | O(k) | k = number of keys |

### 2. Space Complexity

**Per Object:**
```
Object overhead = 24 bytes (Obj struct) + value size + 16 bytes (map entry)
```

**Per Shard:**
```
Shard overhead = Store + EvictionStrategy + WAL
               ≈ 64 bytes (Store) + 32 bytes (Strategy) + WAL size
```

**Total Memory:**
```
Total = (num_objects × object_overhead) + (num_shards × shard_overhead) + WAL_buffer
```

### 3. Throughput Characteristics

**Single-threaded throughput:**
- Simple GET/SET: ~100K ops/sec
- Complex operations (ZADD): ~50K ops/sec

**Multi-threaded throughput (8 shards):**
- Simple GET/SET: ~800K ops/sec
- Scales near-linearly dengan CPU cores

**Network-bound operations:**
- Limited by network bandwidth dan serialization overhead
- Protocol buffers serialization: ~1-2μs per command

### 4. Latency Characteristics

**P50 Latencies:**
- GET: <100μs
- SET: <150μs
- ZADD: <200μs

**P99 Latencies:**
- GET: <500μs
- SET: <1ms
- ZADD: <2ms

**Factors affecting latency:**
- Eviction events (periodic spikes)
- WAL syncs (if enabled)
- Network serialization
- GC pauses

---

## Scalability Considerations

### 1. Vertical Scaling

**CPU Scaling:**
```
Throughput ≈ NumShards × SingleThreadThroughput
```

- Near-linear scaling sampai CPU count
- Sweet spot: 1 shard per physical core
- Hyperthreading: diminishing returns

**Memory Scaling:**
```
Max Objects = (Available RAM - System Overhead) / Avg Object Size
```

- Monitor eviction rate
- Set appropriate maxKeys per shard
- Consider memory fragmentation

### 2. Horizontal Scaling

**Client-side sharding:**
```go
type ShardedClient struct {
    clients []*dicedb.Client
}

func (sc *ShardedClient) Get(key string) (*wire.Result, error) {
    shard := hash(key) % len(sc.clients)
    return sc.clients[shard].Fire(&wire.Command{
        Cmd:  "GET",
        Args: []string{key},
    })
}
```

**Consistent hashing untuk client:**
```go
type ConsistentHash struct {
    ring     map[uint64]string
    nodes    []string
    replicas int
}

func (ch *ConsistentHash) GetNode(key string) string {
    hash := xxhash.Sum64String(key)
    // Find closest node in ring
    return ch.ring[hash]
}
```

### 3. Watch Scalability

**Subscription limits:**
```
Max Watchers = Available Memory / (Subscription Overhead × Avg Watchers per Key)
```

**Subscription overhead:**
```
Per subscription ≈ 32 bytes (map entries) + command size
```

**Scaling strategies:**
- Limit watchers per key
- Expire stale subscriptions
- Client-side deduplication

### 4. WAL Scalability

**Write amplification:**
```
WAL writes = Command size × 2 (buffer + disk)
```

**Disk bandwidth:**
```
Max throughput = Disk Bandwidth / Avg Command Size
```

**Mitigation:**
- Larger buffers (reduce flush frequency)
- Faster storage (SSD/NVMe)
- Compression (future optimization)

### 5. Connection Scaling

**File descriptor limits:**
```bash
# Check limits
ulimit -n

# Increase limits
ulimit -n 100000
```

**Memory per connection:**
```
Per connection ≈ 16KB (buffers) + 4KB (goroutine stack) + overhead
```

**Scaling strategies:**
- Connection pooling client-side
- Monitor MaxClients setting
- Use load balancer untuk distribution

---

## Deployment Topologies

### 1. Single Instance

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   DiceDB    │
│  (8 shards) │
└─────────────┘
```

**Use case:** Development, small apps
**Pros:** Simple, low latency
**Cons:** Single point of failure, limited scale

### 2. Client-Side Sharding

```
┌─────────────┐
│   Client    │
│ (with hash) │
└──────┬──────┘
       │
       ├──────────┬──────────┐
       │          │          │
       ▼          ▼          ▼
  ┌────────┐ ┌────────┐ ┌────────┐
  │DiceDB 1│ │DiceDB 2│ │DiceDB 3│
  └────────┘ └────────┘ └────────┘
```

**Use case:** Horizontal scaling
**Pros:** Linear scaling, independent failures
**Cons:** Client complexity, no cross-shard ops

### 3. Load Balanced

```
       ┌─────────────┐
       │   Clients   │
       └──────┬──────┘
              │
              ▼
       ┌─────────────┐
       │Load Balancer│
       └──────┬──────┘
              │
       ┌──────┼──────┐
       ▼      ▼      ▼
  ┌────────┐ ┌────────┐ ┌────────┐
  │DiceDB 1│ │DiceDB 2│ │DiceDB 3│
  │(cache) │ │(cache) │ │(cache) │
  └────────┘ └────────┘ └────────┘
       │          │          │
       └──────────┴──────────┘
              ▼
       ┌─────────────┐
       │  Database   │
       └─────────────┘
```

**Use case:** Cache layer dengan redundancy
**Pros:** High availability, simple clients
**Cons:** Cache inconsistency, write amplification

---

Dokumentasi ini memberikan pemahaman mendalam tentang arsitektur DiceDB menggunakan C4 model, design patterns yang digunakan, dan considerations penting untuk deployment dan scaling.

## Critical Parts - Perhatian Khusus

### 1. Concurrency Hotspots

**WatchManager locks:**
```go
// CRITICAL: Minimize lock hold time
func (wm *WatchManager) NotifyWatchers(key string) {
    // GOOD: Release lock sebelum expensive operations
    wm.mu.RLock()
    fingerprints := wm.keyFPMap[key]
    wm.mu.RUnlock()

    // BAD: Holding lock during notification
    // wm.mu.Lock()
    // for each client { send() }  // NEVER do this!
    // wm.mu.Unlock()
}
```

### 2. Memory Management

**Eviction timing:**
```go
// CRITICAL: Evict BEFORE memory exhausted
threshold := int(float64(maxKeys) * 0.9)  // 90% threshold

// Monitor and alert jika approaching limits
if current > threshold * 0.95 {
    log.Warn("nearing memory limit")
}
```

### 3. WAL Corruption Prevention

**Atomic writes:**
```go
// CRITICAL: Ensure atomic segment writes
func (w *walForge) rotate() error {
    // 1. Flush buffer
    w.flush()

    // 2. Sync to disk (critical!)
    w.currentFile.Sync()

    // 3. Close file
    w.currentFile.Close()

    // 4. Only then create new segment
    w.currentSegment++
}
```

### 4. Connection Cleanup

**Graceful shutdown:**
```go
// CRITICAL: Clean up resources
func (io *IOThread) Start(ctx context.Context) {
    defer func() {
        syscall.Close(io.clientFD)
        io.cleanup()
        io.watchManager.UnsubscribeClient(io.clientFD)
    }()
}
```

### 5. Error Handling di Network Layer

**EAGAIN handling:**
```go
// CRITICAL: Handle non-blocking I/O correctly
n, err := syscall.Read(fd, buffer)
if err != nil {
    if err == syscall.EAGAIN {
        // No data available, not an error
        return nil, nil
    }
    // Real error, close connection
    return nil, err
}
```

## Monitoring Points

### Key Metrics to Track:

1. **Per-shard load distribution**
   - Monitor key distribution across shards
   - Detect hotspots

2. **Eviction rate**
   - High eviction = need more memory
   - Track eviction latency spikes

3. **Watch subscription count**
   - Monitor growth
   - Set limits if needed

4. **WAL lag**
   - Buffer flush frequency
   - Segment rotation timing

5. **Connection churn**
   - New connections per second
   - Connection lifetime

6. **Command latency**
   - P50, P99, P999
   - Per command type

7. **Memory usage**
   - Per shard
   - Total process
   - Growth rate
