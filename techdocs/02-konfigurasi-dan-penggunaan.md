# Dokumentasi Teknis DiceDB: Konfigurasi dan Penggunaan

## Daftar Isi
1. [Instalasi dan Setup](#instalasi-dan-setup)
2. [Konfigurasi](#konfigurasi)
3. [Menjalankan DiceDB](#menjalankan-dicedb)
4. [Client SDK Usage](#client-sdk-usage)
5. [Use Case Scenarios](#use-case-scenarios)
6. [Command Reference](#command-reference)
7. [Monitoring dan Debugging](#monitoring-dan-debugging)
8. [Best Practices](#best-practices)

---

## Instalasi dan Setup

### 1. Instalasi via Docker (Recommended)

**Cara tercepat untuk mulai menggunakan DiceDB:**

```bash
# Pull dan jalankan DiceDB
docker run -p 7379:7379 dicedb/dicedb:latest
```

**Dengan konfigurasi custom:**

```bash
# Jalankan dengan volume mount untuk persistence
docker run -p 7379:7379 \
  -v $(pwd)/data:/data \
  -v $(pwd)/config:/config \
  dicedb/dicedb:latest \
  --enable-wal \
  --wal-dir=/data/wal \
  --max-clients=10000
```

### 2. Instalasi dari Source

**Prerequisites:**
- Go 1.21 atau lebih baru
- Git
- Make (optional, untuk build scripts)

**Build dari source:**

```bash
# Clone repository
git clone https://github.com/dicedb/dice.git
cd dice

# Build binary
go build -o dicedb

# Atau gunakan Makefile
make build
```

**Install ke sistem:**

```bash
# Install ke $GOPATH/bin
go install

# Atau copy binary
sudo cp dicedb /usr/local/bin/
```

### 3. Instalasi DiceDB CLI

**Menggunakan install script:**

```bash
sudo su
curl -sL https://raw.githubusercontent.com/DiceDB/dicedb-cli/refs/heads/master/install.sh | sh
```

**Manual installation:**

```bash
git clone https://github.com/DiceDB/dicedb-cli.git
cd dicedb-cli
go build -o dicedb-cli
sudo cp dicedb-cli /usr/local/bin/
```

---

## Konfigurasi

### 1. File Konfigurasi

DiceDB menggunakan file konfigurasi YAML yang terletak di metadata directory:

**Lokasi default:**
- Linux: `~/.dicedb/dicedb.yaml`
- macOS: `~/.dicedb/dicedb.yaml`
- Docker: `/config/dicedb.yaml`

### 2. Generate Config File

```bash
# Generate config file dengan default values
dicedb config-init

# Generate dan overwrite existing config
dicedb config-init --overwrite
```

### 3. Struktur Konfigurasi

**File: `dicedb.yaml`**

```yaml
# Server Configuration
host: "0.0.0.0"              # Bind address
port: 7379                    # Port number
max-clients: 20000            # Maximum concurrent connections

# Authentication
username: "dicedb"            # Default username
password: ""                  # Password (empty = no auth)

# Logging
log-level: "info"             # Levels: debug, info, warn, error

# Sharding
num-shards: -1                # -1 = auto (CPU count), or specify number

# Engine
engine: "ironhawk"            # Engine type (currently only ironhawk)

# Watch Feature (Reactive Queries)
enable-watch: false           # Enable .WATCH commands

# Write-Ahead Log (WAL) - Persistence
enable-wal: false             # Enable WAL for durability
wal-variant: "forge"          # WAL implementation variant
wal-dir: "logs"               # Directory for WAL files
wal-buffer-size-mb: 1         # Write buffer size in MB
wal-rotation-mode: "time"     # Rotation: "time" or "segment-size"
wal-max-segment-size-mb: 16   # Max segment size before rotation
wal-max-segment-rotation-time-sec: 60  # Rotation interval in seconds
wal-buffer-sync-interval-ms: 200      # Buffer sync interval
```

### 4. Command-Line Flags

Semua opsi konfigurasi dapat di-override via command-line:

```bash
# Basic usage
dicedb --host 127.0.0.1 --port 8080

# Dengan authentication
dicedb --username admin --password secret123

# Enable WAL
dicedb --enable-wal --wal-dir /var/lib/dicedb/wal

# Enable Watch feature
dicedb --enable-watch

# Custom sharding
dicedb --num-shards 8

# Debug logging
dicedb --log-level debug

# Kombinasi multiple flags
dicedb \
  --host 0.0.0.0 \
  --port 7379 \
  --enable-wal \
  --enable-watch \
  --max-clients 50000 \
  --num-shards 16 \
  --log-level info
```

### 5. Environment Variables

DiceDB juga mendukung konfigurasi via environment variables (via Viper):

```bash
# Format: DICEDB_<CONFIG_KEY>
export DICEDB_HOST="0.0.0.0"
export DICEDB_PORT="7379"
export DICEDB_PASSWORD="mysecret"
export DICEDB_ENABLE_WAL="true"
export DICEDB_ENABLE_WATCH="true"

# Jalankan
dicedb
```

### 6. Prioritas Konfigurasi

Urutan prioritas (tertinggi ke terendah):
1. Command-line flags
2. Environment variables
3. Config file (`dicedb.yaml`)
4. Default values dari struct tags

---

## Menjalankan DiceDB

### 1. Basic Server Start

```bash
# Start dengan default config
dicedb

# Output:
# INFO server starting on 0.0.0.0:7379
# INFO shards initialized count=8
# INFO server ready to accept connections
```

### 2. Production Mode

```bash
# Production configuration
dicedb \
  --host 0.0.0.0 \
  --port 7379 \
  --enable-wal \
  --wal-dir /var/lib/dicedb/wal \
  --enable-watch \
  --max-clients 100000 \
  --num-shards 16 \
  --log-level info \
  --password "$(cat /etc/dicedb/password)"
```

### 3. Development Mode

```bash
# Development dengan hot-reload (menggunakan Air)
air

# Atau manual
dicedb \
  --host 127.0.0.1 \
  --port 7379 \
  --log-level debug \
  --enable-watch
```

### 4. Systemd Service

**File: `/etc/systemd/system/dicedb.service`**

```ini
[Unit]
Description=DiceDB Server
After=network.target

[Service]
Type=simple
User=dicedb
Group=dicedb
WorkingDirectory=/var/lib/dicedb
ExecStart=/usr/local/bin/dicedb \
  --host 0.0.0.0 \
  --port 7379 \
  --enable-wal \
  --wal-dir /var/lib/dicedb/wal \
  --enable-watch \
  --max-clients 100000 \
  --log-level info
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

**Manage service:**

```bash
# Start service
sudo systemctl start dicedb

# Enable on boot
sudo systemctl enable dicedb

# Check status
sudo systemctl status dicedb

# View logs
sudo journalctl -u dicedb -f
```

### 5. Docker Compose

**File: `docker-compose.yml`**

```yaml
version: '3.8'

services:
  dicedb:
    image: dicedb/dicedb:latest
    container_name: dicedb
    ports:
      - "7379:7379"
    volumes:
      - ./data:/data
      - ./config:/config
    environment:
      - DICEDB_ENABLE_WAL=true
      - DICEDB_WAL_DIR=/data/wal
      - DICEDB_ENABLE_WATCH=true
      - DICEDB_MAX_CLIENTS=100000
    restart: unless-stopped
    command: >
      dicedb
      --host 0.0.0.0
      --port 7379
      --enable-wal
      --wal-dir /data/wal
      --enable-watch
      --max-clients 100000
```

**Jalankan:**

```bash
# Start
docker-compose up -d

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

---

## Client SDK Usage

### 1. Go Client (dicedb-go)

**Installation:**

```bash
go get github.com/dicedb/dicedb-go
```

**Basic Usage:**

```go
package main

import (
    "fmt"
    "github.com/dicedb/dicedb-go"
    "github.com/dicedb/dicedb-go/wire"
)

func main() {
    // Koneksi ke DiceDB
    client, err := dicedb.NewClient("localhost", 7379)
    if err != nil {
        panic(err)
    }
    defer client.Close()

    // SET command
    resp := client.Fire(&wire.Command{
        Cmd:  "SET",
        Args: []string{"username", "alice"},
    })
    if resp.Status == wire.Status_ERR {
        fmt.Println("Error:", resp.Message)
        return
    }

    // GET command
    resp = client.Fire(&wire.Command{
        Cmd:  "GET",
        Args: []string{"username"},
    })
    if resp.Status == wire.Status_OK {
        fmt.Println("Value:", resp.GetGETRes().Value)
    }
}
```

**Dengan Autentikasi:**

```go
client, err := dicedb.NewClientWithAuth(
    "localhost",
    7379,
    "dicedb",      // username
    "secret123",   // password
)
```

### 2. Connection Pooling

```go
type ConnectionPool struct {
    clients []*dicedb.Client
    mu      sync.Mutex
    index   int
}

func NewPool(host string, port int, size int) (*ConnectionPool, error) {
    pool := &ConnectionPool{
        clients: make([]*dicedb.Client, size),
    }

    for i := 0; i < size; i++ {
        client, err := dicedb.NewClient(host, port)
        if err != nil {
            return nil, err
        }
        pool.clients[i] = client
    }

    return pool, nil
}

func (p *ConnectionPool) GetClient() *dicedb.Client {
    p.mu.Lock()
    defer p.mu.Unlock()

    client := p.clients[p.index]
    p.index = (p.index + 1) % len(p.clients)
    return client
}
```

### 3. Error Handling

```go
func safeGet(client *dicedb.Client, key string) (string, error) {
    resp := client.Fire(&wire.Command{
        Cmd:  "GET",
        Args: []string{key},
    })

    switch resp.Status {
    case wire.Status_OK:
        return resp.GetGETRes().Value, nil
    case wire.Status_ERR:
        return "", fmt.Errorf("command error: %s", resp.Message)
    default:
        return "", fmt.Errorf("unexpected status: %v", resp.Status)
    }
}
```

---

## Use Case Scenarios

### Scenario 1: Session Storage untuk Web Application

**Use Case:** Menyimpan user sessions untuk aplikasi web dengan high-traffic.

**Implementasi:**

```go
package session

import (
    "encoding/json"
    "fmt"
    "time"
    "github.com/dicedb/dicedb-go"
    "github.com/dicedb/dicedb-go/wire"
)

type SessionStore struct {
    client *dicedb.Client
}

type Session struct {
    UserID    string                 `json:"user_id"`
    Email     string                 `json:"email"`
    Data      map[string]interface{} `json:"data"`
    CreatedAt time.Time             `json:"created_at"`
}

func NewSessionStore(host string, port int) (*SessionStore, error) {
    client, err := dicedb.NewClient(host, port)
    if err != nil {
        return nil, err
    }
    return &SessionStore{client: client}, nil
}

func (s *SessionStore) Create(sessionID string, session *Session) error {
    // Serialize session ke JSON
    data, err := json.Marshal(session)
    if err != nil {
        return err
    }

    // Set dengan TTL 24 jam
    resp := s.client.Fire(&wire.Command{
        Cmd:  "SET",
        Args: []string{
            fmt.Sprintf("session:%s", sessionID),
            string(data),
            "EX",
            "86400",  // 24 hours
        },
    })

    if resp.Status == wire.Status_ERR {
        return fmt.Errorf("failed to create session: %s", resp.Message)
    }

    return nil
}

func (s *SessionStore) Get(sessionID string) (*Session, error) {
    resp := s.client.Fire(&wire.Command{
        Cmd:  "GET",
        Args: []string{fmt.Sprintf("session:%s", sessionID)},
    })

    if resp.Status == wire.Status_ERR {
        return nil, fmt.Errorf("session not found")
    }

    var session Session
    err := json.Unmarshal([]byte(resp.GetGETRes().Value), &session)
    if err != nil {
        return nil, err
    }

    return &session, nil
}

func (s *SessionStore) Delete(sessionID string) error {
    resp := s.client.Fire(&wire.Command{
        Cmd:  "DEL",
        Args: []string{fmt.Sprintf("session:%s", sessionID)},
    })

    if resp.Status == wire.Status_ERR {
        return fmt.Errorf("failed to delete session: %s", resp.Message)
    }

    return nil
}

func (s *SessionStore) Extend(sessionID string, duration int) error {
    resp := s.client.Fire(&wire.Command{
        Cmd:  "EXPIRE",
        Args: []string{
            fmt.Sprintf("session:%s", sessionID),
            fmt.Sprintf("%d", duration),
        },
    })

    if resp.Status == wire.Status_ERR {
        return fmt.Errorf("failed to extend session: %s", resp.Message)
    }

    return nil
}
```

**Usage:**

```go
func main() {
    store, _ := session.NewSessionStore("localhost", 7379)

    // Create session
    sess := &session.Session{
        UserID:    "user123",
        Email:     "alice@example.com",
        Data:      map[string]interface{}{"role": "admin"},
        CreatedAt: time.Now(),
    }
    store.Create("abc123", sess)

    // Get session
    retrieved, _ := store.Get("abc123")
    fmt.Printf("User: %s\n", retrieved.Email)

    // Extend session
    store.Extend("abc123", 7200)  // Extend 2 hours

    // Delete session (logout)
    store.Delete("abc123")
}
```

---

### Scenario 2: Real-time Leaderboard untuk Gaming

**Use Case:** Leaderboard game yang update real-time menggunakan sorted sets.

**Implementasi:**

```go
package leaderboard

import (
    "fmt"
    "github.com/dicedb/dicedb-go"
    "github.com/dicedb/dicedb-go/wire"
)

type Leaderboard struct {
    client *dicedb.Client
    key    string
}

func NewLeaderboard(client *dicedb.Client, gameID string) *Leaderboard {
    return &Leaderboard{
        client: client,
        key:    fmt.Sprintf("leaderboard:%s", gameID),
    }
}

// Update player score
func (l *Leaderboard) UpdateScore(playerID string, score int) error {
    resp := l.client.Fire(&wire.Command{
        Cmd:  "ZADD",
        Args: []string{l.key, fmt.Sprintf("%d", score), playerID},
    })

    if resp.Status == wire.Status_ERR {
        return fmt.Errorf("failed to update score: %s", resp.Message)
    }

    return nil
}

// Increment player score
func (l *Leaderboard) IncrementScore(playerID string, delta int) error {
    resp := l.client.Fire(&wire.Command{
        Cmd:  "ZINCRBY",
        Args: []string{l.key, fmt.Sprintf("%d", delta), playerID},
    })

    if resp.Status == wire.Status_ERR {
        return fmt.Errorf("failed to increment score: %s", resp.Message)
    }

    return nil
}

// Get top N players
func (l *Leaderboard) GetTop(n int) ([]PlayerScore, error) {
    resp := l.client.Fire(&wire.Command{
        Cmd:  "ZREVRANGE",
        Args: []string{l.key, "0", fmt.Sprintf("%d", n-1), "WITHSCORES"},
    })

    if resp.Status == wire.Status_ERR {
        return nil, fmt.Errorf("failed to get top players: %s", resp.Message)
    }

    // Parse results
    var players []PlayerScore
    // ... parse response ...

    return players, nil
}

// Get player rank
func (l *Leaderboard) GetRank(playerID string) (int, error) {
    resp := l.client.Fire(&wire.Command{
        Cmd:  "ZREVRANK",
        Args: []string{l.key, playerID},
    })

    if resp.Status == wire.Status_ERR {
        return -1, fmt.Errorf("player not found")
    }

    // Parse rank
    // ... implementation ...

    return rank, nil
}

type PlayerScore struct {
    PlayerID string
    Score    int
    Rank     int
}
```

**Dengan Reactive Updates (WATCH):**

```go
func WatchLeaderboard(client *dicedb.Client, gameID string, callback func([]PlayerScore)) {
    // Subscribe ke leaderboard updates
    client.Fire(&wire.Command{
        Cmd:  "ZREVRANGE.WATCH",
        Args: []string{fmt.Sprintf("leaderboard:%s", gameID), "0", "9", "WITHSCORES"},
    })

    // Listen untuk updates
    ch, _ := client.WatchCh()
    for resp := range ch {
        if resp.Status == wire.Status_OK {
            // Parse top 10 players
            players := parseLeaderboard(resp)
            callback(players)
        }
    }
}
```

---

### Scenario 3: Real-time Chat Application

**Use Case:** Chat room dengan real-time message delivery menggunakan .WATCH feature.

**Implementasi:**

```go
package chatroom

import (
    "fmt"
    "time"
    "github.com/dicedb/dicedb-go"
    "github.com/dicedb/dicedb-go/wire"
)

type ChatRoom struct {
    client   *dicedb.Client
    roomID   string
    username string
}

func NewChatRoom(host string, port int, roomID, username string) (*ChatRoom, error) {
    client, err := dicedb.NewClient(host, port)
    if err != nil {
        return nil, err
    }

    return &ChatRoom{
        client:   client,
        roomID:   roomID,
        username: username,
    }, nil
}

// Send message
func (c *ChatRoom) SendMessage(message string) error {
    key := fmt.Sprintf("chatroom:%s:last_message", c.roomID)
    value := fmt.Sprintf("%s:%s:%d", c.username, message, time.Now().Unix())

    resp := c.client.Fire(&wire.Command{
        Cmd:  "SET",
        Args: []string{key, value},
    })

    if resp.Status == wire.Status_ERR {
        return fmt.Errorf("failed to send message: %s", resp.Message)
    }

    return nil
}

// Subscribe to messages
func (c *ChatRoom) Subscribe() error {
    key := fmt.Sprintf("chatroom:%s:last_message", c.roomID)

    resp := c.client.Fire(&wire.Command{
        Cmd:  "GET.WATCH",
        Args: []string{key},
    })

    if resp.Status == wire.Status_ERR {
        return fmt.Errorf("failed to subscribe: %s", resp.Message)
    }

    return nil
}

// Listen for messages
func (c *ChatRoom) Listen(onMessage func(username, message string, timestamp int64)) error {
    ch, err := c.client.WatchCh()
    if err != nil {
        return err
    }

    for resp := range ch {
        if resp.Status == wire.Status_OK {
            value := resp.GetGETRes().Value
            // Parse: "username:message:timestamp"
            username, message, timestamp := parseMessage(value)
            onMessage(username, message, timestamp)
        }
    }

    return nil
}

// Get message history (stored in list)
func (c *ChatRoom) GetHistory(count int) ([]Message, error) {
    key := fmt.Sprintf("chatroom:%s:history", c.roomID)

    resp := c.client.Fire(&wire.Command{
        Cmd:  "LRANGE",
        Args: []string{key, "0", fmt.Sprintf("%d", count-1)},
    })

    if resp.Status == wire.Status_ERR {
        return nil, fmt.Errorf("failed to get history: %s", resp.Message)
    }

    // Parse messages
    var messages []Message
    // ... implementation ...

    return messages, nil
}

type Message struct {
    Username  string
    Text      string
    Timestamp int64
}
```

**Complete Chat Application:**

```go
func main() {
    // Create chat room instance
    chat, err := chatroom.NewChatRoom("localhost", 7379, "room1", "alice")
    if err != nil {
        panic(err)
    }

    // Subscribe to room
    if err := chat.Subscribe(); err != nil {
        panic(err)
    }

    // Listen for messages in background
    go chat.Listen(func(username, message string, timestamp int64) {
        fmt.Printf("[%s] %s: %s\n",
            time.Unix(timestamp, 0).Format("15:04:05"),
            username,
            message)
    })

    // Send messages
    chat.SendMessage("Hello everyone!")
    chat.SendMessage("How are you?")

    // Keep running
    select {}
}
```

---

### Scenario 4: Distributed Rate Limiting

**Use Case:** Rate limiting untuk API dengan distributed counters.

**Implementasi:**

```go
package ratelimit

import (
    "fmt"
    "time"
    "github.com/dicedb/dicedb-go"
    "github.com/dicedb/dicedb-go/wire"
)

type RateLimiter struct {
    client *dicedb.Client
}

func NewRateLimiter(client *dicedb.Client) *RateLimiter {
    return &RateLimiter{client: client}
}

// Fixed window rate limiting
func (r *RateLimiter) AllowFixed(userID string, limit int, window time.Duration) (bool, error) {
    key := fmt.Sprintf("ratelimit:%s:%d", userID, time.Now().Unix()/int64(window.Seconds()))

    // Increment counter
    resp := r.client.Fire(&wire.Command{
        Cmd:  "INCR",
        Args: []string{key},
    })

    if resp.Status == wire.Status_ERR {
        return false, fmt.Errorf("failed to increment: %s", resp.Message)
    }

    count := resp.GetINCRRes().Value

    // Set expiry on first request
    if count == 1 {
        r.client.Fire(&wire.Command{
            Cmd:  "EXPIRE",
            Args: []string{key, fmt.Sprintf("%d", int(window.Seconds()))},
        })
    }

    return count <= int64(limit), nil
}

// Sliding window rate limiting
func (r *RateLimiter) AllowSliding(userID string, limit int, window time.Duration) (bool, error) {
    now := time.Now()
    key := fmt.Sprintf("ratelimit:sliding:%s", userID)

    // Remove old entries
    cutoff := now.Add(-window).UnixNano()
    r.client.Fire(&wire.Command{
        Cmd:  "ZREMRANGEBYSCORE",
        Args: []string{key, "0", fmt.Sprintf("%d", cutoff)},
    })

    // Count current requests
    resp := r.client.Fire(&wire.Command{
        Cmd:  "ZCARD",
        Args: []string{key},
    })

    if resp.Status == wire.Status_ERR {
        return false, fmt.Errorf("failed to count: %s", resp.Message)
    }

    count := resp.GetZCARDRes().Count

    if count >= int64(limit) {
        return false, nil
    }

    // Add new request
    r.client.Fire(&wire.Command{
        Cmd:  "ZADD",
        Args: []string{key, fmt.Sprintf("%d", now.UnixNano()), fmt.Sprintf("%d", now.UnixNano())},
    })

    // Set expiry
    r.client.Fire(&wire.Command{
        Cmd:  "EXPIRE",
        Args: []string{key, fmt.Sprintf("%d", int(window.Seconds())+60)},
    })

    return true, nil
}

// Token bucket rate limiting
func (r *RateLimiter) AllowTokenBucket(userID string, capacity, refillRate int, refillInterval time.Duration) (bool, error) {
    key := fmt.Sprintf("ratelimit:bucket:%s", userID)
    now := time.Now()

    // Get current state
    resp := r.client.Fire(&wire.Command{
        Cmd:  "HGETALL",
        Args: []string{key},
    })

    var tokens int
    var lastRefill time.Time

    if resp.Status == wire.Status_OK {
        // Parse existing state
        tokens, lastRefill = parseBucketState(resp)

        // Refill tokens
        elapsed := now.Sub(lastRefill)
        refills := int(elapsed / refillInterval)
        tokens = min(capacity, tokens+refills*refillRate)
        lastRefill = lastRefill.Add(time.Duration(refills) * refillInterval)
    } else {
        // Initialize
        tokens = capacity
        lastRefill = now
    }

    // Check if request allowed
    if tokens <= 0 {
        return false, nil
    }

    // Consume token
    tokens--

    // Update state
    r.client.Fire(&wire.Command{
        Cmd:  "HSET",
        Args: []string{
            key,
            "tokens", fmt.Sprintf("%d", tokens),
            "last_refill", fmt.Sprintf("%d", lastRefill.Unix()),
        },
    })

    return true, nil
}
```

**Usage dalam HTTP Middleware:**

```go
func RateLimitMiddleware(limiter *ratelimit.RateLimiter) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            userID := getUserID(r)

            // 100 requests per minute
            allowed, err := limiter.AllowSliding(userID, 100, time.Minute)
            if err != nil {
                http.Error(w, "Internal error", http.StatusInternalServerError)
                return
            }

            if !allowed {
                http.Error(w, "Rate limit exceeded", http.StatusTooManyRequests)
                return
            }

            next.ServeHTTP(w, r)
        })
    }
}
```

---

### Scenario 5: Caching Layer untuk Database Queries

**Use Case:** Cache database queries untuk mengurangi load pada primary database.

**Implementasi:**

```go
package cache

import (
    "encoding/json"
    "fmt"
    "time"
    "github.com/dicedb/dicedb-go"
    "github.com/dicedb/dicedb-go/wire"
)

type CacheLayer struct {
    client *dicedb.Client
    db     Database  // Your database interface
}

type Database interface {
    Query(sql string, args ...interface{}) (interface{}, error)
}

func NewCacheLayer(client *dicedb.Client, db Database) *CacheLayer {
    return &CacheLayer{
        client: client,
        db:     db,
    }
}

// Query dengan cache
func (c *CacheLayer) Query(cacheKey string, ttl time.Duration, query string, args ...interface{}) (interface{}, error) {
    // Try cache first
    resp := c.client.Fire(&wire.Command{
        Cmd:  "GET",
        Args: []string{cacheKey},
    })

    if resp.Status == wire.Status_OK {
        // Cache hit
        var result interface{}
        json.Unmarshal([]byte(resp.GetGETRes().Value), &result)
        return result, nil
    }

    // Cache miss - query database
    result, err := c.db.Query(query, args...)
    if err != nil {
        return nil, err
    }

    // Store in cache
    data, _ := json.Marshal(result)
    c.client.Fire(&wire.Command{
        Cmd:  "SET",
        Args: []string{
            cacheKey,
            string(data),
            "EX",
            fmt.Sprintf("%d", int(ttl.Seconds())),
        },
    })

    return result, nil
}

// Invalidate cache
func (c *CacheLayer) Invalidate(pattern string) error {
    // Delete keys matching pattern
    resp := c.client.Fire(&wire.Command{
        Cmd:  "KEYS",
        Args: []string{pattern},
    })

    if resp.Status == wire.Status_ERR {
        return fmt.Errorf("failed to get keys: %s", resp.Message)
    }

    keys := resp.GetKEYSRes().Keys

    for _, key := range keys {
        c.client.Fire(&wire.Command{
            Cmd:  "DEL",
            Args: []string{key},
        })
    }

    return nil
}

// Cache-aside pattern
func (c *CacheLayer) GetUser(userID string) (*User, error) {
    cacheKey := fmt.Sprintf("user:%s", userID)

    result, err := c.Query(
        cacheKey,
        5*time.Minute,
        "SELECT * FROM users WHERE id = ?",
        userID,
    )

    if err != nil {
        return nil, err
    }

    user := result.(*User)
    return user, nil
}

// Write-through cache
func (c *CacheLayer) UpdateUser(user *User) error {
    // Update database
    err := c.db.Query("UPDATE users SET name = ?, email = ? WHERE id = ?",
        user.Name, user.Email, user.ID)
    if err != nil {
        return err
    }

    // Update cache
    cacheKey := fmt.Sprintf("user:%s", user.ID)
    data, _ := json.Marshal(user)

    c.client.Fire(&wire.Command{
        Cmd:  "SET",
        Args: []string{
            cacheKey,
            string(data),
            "EX",
            "300",
        },
    })

    return nil
}

type User struct {
    ID    string `json:"id"`
    Name  string `json:"name"`
    Email string `json:"email"`
}
```

---

### Scenario 6: Distributed Locking

**Use Case:** Distributed locks untuk coordinating tasks across multiple servers.

**Implementasi:**

```go
package lock

import (
    "fmt"
    "time"
    "github.com/dicedb/dicedb-go"
    "github.com/dicedb/dicedb-go/wire"
)

type DistributedLock struct {
    client *dicedb.Client
    key    string
    token  string
    ttl    time.Duration
}

func NewDistributedLock(client *dicedb.Client, resource string, ttl time.Duration) *DistributedLock {
    return &DistributedLock{
        client: client,
        key:    fmt.Sprintf("lock:%s", resource),
        token:  generateToken(),
        ttl:    ttl,
    }
}

// Acquire lock
func (l *DistributedLock) Acquire() (bool, error) {
    resp := l.client.Fire(&wire.Command{
        Cmd:  "SET",
        Args: []string{
            l.key,
            l.token,
            "NX",  // Only set if not exists
            "EX",
            fmt.Sprintf("%d", int(l.ttl.Seconds())),
        },
    })

    if resp.Status == wire.Status_OK {
        return true, nil
    }

    return false, nil
}

// Release lock
func (l *DistributedLock) Release() error {
    // Use Lua script untuk atomic check-and-delete
    script := `
        if redis.call("get", KEYS[1]) == ARGV[1] then
            return redis.call("del", KEYS[1])
        else
            return 0
        end
    `

    resp := l.client.Fire(&wire.Command{
        Cmd:  "EVAL",
        Args: []string{script, "1", l.key, l.token},
    })

    if resp.Status == wire.Status_ERR {
        return fmt.Errorf("failed to release lock: %s", resp.Message)
    }

    return nil
}

// Try lock dengan retry
func (l *DistributedLock) TryAcquireWithRetry(maxRetries int, retryDelay time.Duration) (bool, error) {
    for i := 0; i < maxRetries; i++ {
        acquired, err := l.Acquire()
        if err != nil {
            return false, err
        }

        if acquired {
            return true, nil
        }

        time.Sleep(retryDelay)
    }

    return false, nil
}

// Execute with lock
func ExecuteWithLock(client *dicedb.Client, resource string, ttl time.Duration, fn func() error) error {
    lock := NewDistributedLock(client, resource, ttl)

    acquired, err := lock.Acquire()
    if err != nil {
        return err
    }

    if !acquired {
        return fmt.Errorf("failed to acquire lock")
    }

    defer lock.Release()

    return fn()
}
```

**Usage:**

```go
// Critical section
err := lock.ExecuteWithLock(client, "process-orders", 30*time.Second, func() error {
    // Only one instance will execute this at a time
    return processOrders()
})
```

---

## Command Reference

### String Commands

```bash
# SET key value [EX seconds] [NX|XX]
SET user:123 "alice"
SET session:abc "data" EX 3600
SET counter 0 NX

# GET key
GET user:123

# INCR key / DECR key
INCR counter
DECR counter

# MGET key1 key2 ...
MGET user:1 user:2 user:3

# MSET key1 value1 key2 value2 ...
MSET user:1 "alice" user:2 "bob"

# DEL key1 key2 ...
DEL user:123
```

### Hash Commands

```bash
# HSET key field value
HSET user:123 name "alice"
HSET user:123 email "alice@example.com"

# HGET key field
HGET user:123 name

# HGETALL key
HGETALL user:123

# HMGET key field1 field2 ...
HMGET user:123 name email

# HDEL key field1 field2 ...
HDEL user:123 email
```

### List Commands

```bash
# LPUSH key value1 value2 ...
LPUSH messages "hello"
LPUSH messages "world"

# RPUSH key value1 value2 ...
RPUSH queue "task1"

# LPOP key
LPOP messages

# RPOP key
RPOP queue

# LRANGE key start stop
LRANGE messages 0 10
```

### Set Commands

```bash
# SADD key member1 member2 ...
SADD tags "go" "database" "redis"

# SMEMBERS key
SMEMBERS tags

# SISMEMBER key member
SISMEMBER tags "go"

# SREM key member1 member2 ...
SREM tags "redis"
```

### Sorted Set Commands

```bash
# ZADD key score1 member1 score2 member2 ...
ZADD leaderboard 100 "player1"
ZADD leaderboard 200 "player2"

# ZRANGE key start stop [WITHSCORES]
ZRANGE leaderboard 0 10 WITHSCORES

# ZREVRANGE key start stop [WITHSCORES]
ZREVRANGE leaderboard 0 10 WITHSCORES

# ZRANK key member
ZRANK leaderboard "player1"

# ZINCRBY key increment member
ZINCRBY leaderboard 50 "player1"
```

### Watch Commands (Reactive)

```bash
# GET.WATCH key
GET.WATCH last_message

# ZREVRANGE.WATCH key start stop [WITHSCORES]
ZREVRANGE.WATCH leaderboard 0 9 WITHSCORES
```

### Utility Commands

```bash
# KEYS pattern
KEYS user:*
KEYS *

# EXISTS key1 key2 ...
EXISTS user:123

# EXPIRE key seconds
EXPIRE session:abc 3600

# TTL key
TTL session:abc

# PING
PING
```

---

## Monitoring dan Debugging

### 1. Logging

**Level logging:**

```bash
# Debug level (very verbose)
dicedb --log-level debug

# Info level (default)
dicedb --log-level info

# Warn level
dicedb --log-level warn

# Error level only
dicedb --log-level error
```

### 2. Metrics Collection

**Implementasi custom metrics:**

```go
type Metrics struct {
    TotalCommands  uint64
    TotalErrors    uint64
    CacheHits      uint64
    CacheMisses    uint64
}

func (m *Metrics) TrackCommand() {
    atomic.AddUint64(&m.TotalCommands, 1)
}

func (m *Metrics) TrackError() {
    atomic.AddUint64(&m.TotalErrors, 1)
}

func (m *Metrics) TrackCacheHit() {
    atomic.AddUint64(&m.CacheHits, 1)
}

func (m *Metrics) GetStats() map[string]uint64 {
    return map[string]uint64{
        "total_commands": atomic.LoadUint64(&m.TotalCommands),
        "total_errors":   atomic.LoadUint64(&m.TotalErrors),
        "cache_hits":     atomic.LoadUint64(&m.CacheHits),
        "cache_misses":   atomic.LoadUint64(&m.CacheMisses),
    }
}
```

### 3. Health Checks

```go
func HealthCheck(client *dicedb.Client) error {
    resp := client.Fire(&wire.Command{
        Cmd:  "PING",
        Args: []string{},
    })

    if resp.Status != wire.Status_OK {
        return fmt.Errorf("health check failed: %s", resp.Message)
    }

    return nil
}
```

---

## Best Practices

### 1. Connection Management

- Gunakan connection pooling untuk production
- Reuse connections, jangan create per request
- Implement proper connection timeout
- Handle connection errors dengan retry logic

### 2. Key Naming Conventions

```
Format: <object-type>:<id>:<field>

Examples:
  user:123:profile
  session:abc123
  cache:query:users:list
  lock:process:orders
  ratelimit:user:456
```

### 3. TTL Management

- Selalu set TTL untuk data temporary (sessions, cache)
- Gunakan appropriate TTL duration
- Consider TTL renewal untuk active sessions

### 4. Error Handling

- Selalu check response status
- Implement retry logic untuk transient errors
- Log errors untuk debugging
- Fallback ke database jika cache fails

### 5. Performance Optimization

- Batch operations dengan MGET/MSET
- Use pipelining untuk multiple commands
- Minimize data size (compress jika perlu)
- Use appropriate data structures

### 6. Security

- Enable authentication di production
- Use strong passwords
- Restrict network access (firewall)
- Don't expose DiceDB directly to internet
- Use TLS/SSL jika memungkinkan

### 7. Monitoring

- Monitor memory usage
- Track command latency
- Monitor connection count
- Alert on error rates
- Regular backup (WAL)

---

## Troubleshooting

### Problem: Connection Refused

**Solution:**
```bash
# Check if server running
ps aux | grep dicedb

# Check port binding
netstat -tlnp | grep 7379

# Check firewall
sudo ufw status
sudo ufw allow 7379/tcp
```

### Problem: Out of Memory

**Solution:**
```bash
# Enable eviction
dicedb --max-keys 1000000

# Enable WAL dan restart
dicedb --enable-wal --wal-dir /var/lib/dicedb/wal
```

### Problem: Slow Performance

**Solution:**
```bash
# Increase shards
dicedb --num-shards 16

# Check slow operations di logs
dicedb --log-level debug

# Profile application
go tool pprof http://localhost:6060/debug/pprof/profile
```

---

Dokumentasi ini memberikan panduan lengkap untuk menggunakan DiceDB dalam berbagai skenario production. Sesuaikan konfigurasi dengan kebutuhan spesifik aplikasi Anda.
