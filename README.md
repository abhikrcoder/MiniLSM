# Mini LSM Key-Value Store

A simple LSM (Log-Structured Merge-tree) based key-value store with Write-Ahead Log (WAL) implementation.

## Features

- WAL (Write-Ahead Log) for durability
- MemTable for fast writes
- SSTable for persistent storage
- CLI interface
- Dockerized

## Building and Running

### With Docker

```bash
docker-compose build
docker-compose run --rm lsm-store
```

### Without Docker

```bash
javac -d . src/main/java/com/lsm/*.java
java com.lsm.Main
```

## Commands

- `PUT <key> <value>` - Store a key-value pair
- `GET <key>` - Retrieve a value by key
- `DELETE <key>` - Delete a key
- `EXIT` - Exit the application

## Architecture

1. **WAL**: All writes are first appended to `wal.log` in format: `timestamp|key|value`
2. **MemTable**: In-memory sorted table (TreeMap) for fast writes
3. **SSTable**: When MemTable is full, it's flushed to disk as a sorted file
4. **Recovery**: On startup, WAL is read to rebuild MemTable

## Data Model

```java
record Entry(String key, String value, long timestamp) {}
```

The WAL format is: `timestamp|key|value`
# MiniLSM
