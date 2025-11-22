# Dokumentasi Teknis DiceDB

Selamat datang di dokumentasi teknis lengkap untuk DiceDB. Dokumentasi ini dibuat untuk memberikan pemahaman mendalam tentang cara kerja, konfigurasi, dan arsitektur DiceDB.

## Daftar Dokumentasi

### 1. [Cara Kerja Code Secara Detail](01-cara-kerja-code.md)

Dokumentasi komprehensif tentang cara kerja internal DiceDB, mencakup:

- **Alur Eksekusi Utama** - Startup sequence dan request processing flow
- **Sistem Command Processing** - Command registry, metadata, dan execution patterns
- **Sistem Storage dan Persistence** - Object type system, ITable interface, WAL implementation
- **Sistem Sharding** - ShardManager architecture, consistent hashing, shard lifecycle
- **Sistem Networking** - IronHawk engine, IOMultiplexer, low-level syscalls
- **Sistem Reactive (WATCH)** - WatchManager architecture, fingerprint-based subscriptions
- **Sistem Eviction** - LRU implementation, max-heap, eviction strategies
- **Sistem Autentikasi** - Session management, password hashing
- **Thread Safety dan Concurrency** - Lock-free structures, shard isolation, context cancellation

**Target Pembaca:** Developer yang ingin memahami implementasi internal DiceDB atau berkontribusi ke codebase.

---

### 2. [Konfigurasi dan Penggunaan](02-konfigurasi-dan-penggunaan.md)

Panduan lengkap untuk menggunakan DiceDB dalam berbagai skenario, mencakup:

- **Instalasi dan Setup** - Docker, build from source, CLI installation
- **Konfigurasi** - File konfigurasi YAML, command-line flags, environment variables
- **Menjalankan DiceDB** - Development mode, production mode, systemd service, Docker Compose
- **Client SDK Usage** - Go client examples, connection pooling, error handling
- **Use Case Scenarios:**
  - Session Storage untuk Web Application
  - Real-time Leaderboard untuk Gaming
  - Real-time Chat Application
  - Distributed Rate Limiting
  - Caching Layer untuk Database Queries
  - Distributed Locking
- **Command Reference** - Lengkap dengan contoh penggunaan
- **Monitoring dan Debugging** - Logging, metrics, health checks
- **Best Practices** - Connection management, key naming, TTL management, security

**Target Pembaca:** Developer aplikasi yang ingin mengintegrasikan DiceDB, DevOps engineers, System Administrators.

---

### 3. [Arsitektur Detail dengan C4 Model](03-arsitektur-detail.md)

Dokumentasi arsitektur menggunakan C4 Model untuk visualisasi multi-level, mencakup:

- **Level 1: System Context** - Big picture, external actors, system boundaries
- **Level 2: Container Diagram** - DiceDB server process, file system storage, configuration system
- **Level 3: Component Diagram** - IronHawk Engine, ShardManager, WatchManager, Command System
- **Level 4: Code Diagram** - Implementasi detail Store, Object system, Eviction strategy, WAL
- **Design Patterns:**
  - Strategy Pattern (Eviction, WAL)
  - Registry Pattern (Commands)
  - Observer Pattern (Watch)
  - Factory Pattern (Objects)
  - Adapter Pattern (IOMultiplexer)
  - Command Pattern (Execution)
- **Interface Design Patterns:**
  - Generic Interface Pattern (ITable)
  - Small Interface Principle
  - Functional Options Pattern
  - Interface Composition
- **Critical Architectural Decisions:**
  - Sharding Architecture
  - Low-Level Networking
  - Reactive Queries
  - sync.Map untuk Storage
  - Optional WAL
- **Performance Characteristics** - Time/space complexity, throughput, latency
- **Scalability Considerations** - Vertical scaling, horizontal scaling, deployment topologies
- **Critical Parts** - Concurrency hotspots, memory management, monitoring points

**Target Pembaca:** Software Architects, Senior Engineers, Technical Leaders, Developer yang ingin deep dive ke arsitektur.

---

## Cara Menggunakan Dokumentasi Ini

### Untuk Pemula

1. Mulai dengan **[Konfigurasi dan Penggunaan](02-konfigurasi-dan-penggunaan.md)**
2. Pelajari instalasi dan basic usage
3. Ikuti use case scenarios yang relevan dengan kebutuhan Anda
4. Eksperimen dengan examples yang disediakan

### Untuk Developer

1. Baca **[Cara Kerja Code](01-cara-kerja-code.md)** untuk memahami internals
2. Pelajari design patterns dan architectural decisions
3. Review **[Arsitektur Detail](03-arsitektur-detail.md)** untuk big picture
4. Kontribusi ke codebase dengan pemahaman yang solid

### Untuk Architects

1. Mulai dengan **[Arsitektur Detail](03-arsitektur-detail.md)**
2. Review C4 diagrams untuk berbagai levels
3. Evaluasi design patterns dan architectural decisions
4. Assess scalability dan performance characteristics
5. Plan deployment topology sesuai requirements

---

## Struktur Direktori

```
techdocs/
├── README.md                        # File ini
├── 01-cara-kerja-code.md           # Internal workings
├── 02-konfigurasi-dan-penggunaan.md # Configuration & usage guide
└── 03-arsitektur-detail.md         # Architecture with C4 model
```

---

## Kontribusi

Dokumentasi ini adalah living document. Jika Anda menemukan:

- **Kesalahan atau ketidakakuratan** - Silakan buat issue atau pull request
- **Area yang perlu penjelasan lebih detail** - Tambahkan di issue untuk diskusi
- **Use cases baru** - Kontribusikan examples Anda
- **Best practices** - Share pembelajaran Anda

---

## Konvensi yang Digunakan

### Code Blocks

```go
// Go code examples
func Example() {
    // Implementation
}
```

```bash
# Shell commands
dicedb --help
```

```yaml
# Configuration files
host: "0.0.0.0"
port: 7379
```

### Diagram ASCII

```
┌─────────────┐
│  Component  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Details   │
└─────────────┘
```

### Penekanan

- **Bold** untuk istilah penting dan keywords
- `code` untuk nama file, fungsi, variables
- *Italic* untuk emphasis

### Struktur Kode

```
File: path/to/file.go:123
```

Menunjukkan lokasi spesifik di codebase.

---

## Glossary

**Shard** - Partisi independen dari data untuk parallel processing

**IOThread** - Goroutine yang menangani satu client connection

**Fingerprint** - Hash unik yang mengidentifikasi query pattern untuk .WATCH

**WAL (Write-Ahead Log)** - Log persistence untuk durability

**Eviction** - Proses menghapus keys untuk free memory

**LRU (Least Recently Used)** - Strategi eviction berdasarkan access time

**Watch** - Fitur reactive untuk subscribe ke query results

**ShardManager** - Komponen yang koordinasi multiple shards

**CommandRegistry** - Registry global untuk semua commands yang tersedia

**IOMultiplexer** - Abstraksi untuk platform-specific I/O (epoll/kqueue)

---

## Resources Tambahan

### DiceDB Resources

- **Website:** https://dicedb.io
- **GitHub:** https://github.com/DiceDB/dice
- **Discord:** https://discord.gg/6r8uXWtXh7
- **Documentation:** https://dicedb.io/get-started/installation/

### Related Technologies

- **Redis:** https://redis.io/documentation
- **Go Programming:** https://golang.org/doc/
- **Protocol Buffers:** https://developers.google.com/protocol-buffers
- **epoll:** https://man7.org/linux/man-pages/man7/epoll.7.html
- **kqueue:** https://www.freebsd.org/cgi/man.cgi?query=kqueue

---

## Changelog

### 2025-11-22

- ✨ Initial creation of technical documentation
- 📝 Added comprehensive code walkthrough (01-cara-kerja-code.md)
- 📝 Added configuration and usage guide (02-konfigurasi-dan-penggunaan.md)
- 📝 Added detailed architecture with C4 model (03-arsitektur-detail.md)
- 📚 Created this README as documentation index

---

## Lisensi

Dokumentasi ini mengikuti lisensi yang sama dengan DiceDB project: BSD 3-Clause License.

---

**Happy Learning! 🚀**

Jika ada pertanyaan atau butuh klarifikasi, silakan buka issue di GitHub repository atau diskusi di Discord community.
