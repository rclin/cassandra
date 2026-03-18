# CLAUDE.md — Apache Cassandra Codebase Guide

## Project Overview

Apache Cassandra is a highly-scalable, distributed, partitioned row store written in Java. This repository is the **trunk (4.1-SNAPSHOT)** branch of the [official Apache git repo](https://gitbox.apache.org/repos/asf/cassandra.git). The GitHub repository is a **read-only mirror** — patches are submitted via [JIRA](https://issues.apache.org/jira/browse/CASSANDRA/) with attached diffs or links to branches.

## Requirements

- **Java**: >= 1.8 (OpenJDK and Oracle JVMs tested; Java 11 also supported)
- **Python**: 3.6+ for `cqlsh` (2.7 works but deprecated)
- **Ant**: Apache Ant for building

## Repository Layout

```
cassandra/
├── src/
│   ├── java/org/apache/cassandra/   # Main Java source
│   ├── antlr/                       # ANTLR grammar files (CQL parser)
│   ├── resources/                   # Non-Java resources bundled in jar
│   └── gen-java/                    # ANTLR-generated Java (do not edit)
├── test/
│   ├── unit/                        # JUnit unit tests
│   ├── long/                        # Long-running functional tests
│   ├── burn/                        # Burn/stress tests
│   ├── memory/                      # Memory-focused tests
│   ├── distributed/                 # In-JVM distributed tests
│   ├── microbench/                  # JMH microbenchmarks
│   ├── conf/                        # Test configuration
│   └── resources/                   # Test resources
├── conf/                            # Default configuration files
│   ├── cassandra.yaml               # Main server configuration
│   ├── cassandra-env.sh             # JVM/environment setup
│   ├── logback.xml                  # Logging configuration
│   └── jvm*.options                 # JVM option files (per Java version)
├── bin/                             # Scripts (cassandra, cqlsh, nodetool, sstable tools)
├── tools/                           # Extra tools (stress, fqltool)
├── pylib/                           # Python cqlsh library
├── lib/                             # Third-party JARs
├── build/                           # Build output (generated, not committed)
├── doc/                             # Documentation source
├── .circleci/                       # CircleCI CI configuration
├── build.xml                        # Primary Ant build file
├── build.properties.default         # Default build properties
└── CHANGES.txt                      # Release change log
```

## Key Source Packages (`src/java/org/apache/cassandra/`)

| Package | Responsibility |
|---|---|
| `config` | Configuration loading (`DatabaseDescriptor`, `Config`, `cassandra.yaml` parsing) |
| `db` | Core database engine: ColumnFamilyStore, memtables, SSTables, compaction, commit log, consistency levels |
| `cql3` | CQL parser (ANTLR grammar), statements, query execution pipeline |
| `service` | `CassandraDaemon`, `StorageService`, read/write coordinators, client state |
| `net` | Internode messaging (`MessagingService`, verb handlers, netty pipelines) |
| `gms` | Gossip protocol: `Gossiper`, `FailureDetector`, endpoint state |
| `dht` | Distributed hash table: partitioners, tokens, ranges |
| `locator` | Replication strategies, snitch, topology |
| `transport` | Native CQL protocol server (client-facing) |
| `io` | SSTable I/O, file utilities, compression |
| `repair` | Anti-entropy repair: `ActiveRepairService`, incremental repair |
| `streaming` | SSTable streaming between nodes |
| `index` | Secondary indexes, SASI |
| `auth` | Authentication, authorization, role management |
| `schema` | Schema management, keyspaces, tables, types |
| `hints` | Hinted handoff |
| `batchlog` | Batch log for logged batch durability |
| `metrics` | Metrics collection (Dropwizard Metrics) |
| `concurrent` | Thread pool management (`Stage`, `StageManager`) |
| `cache` | Row/key cache |
| `tracing` | Query tracing |
| `audit` | Audit logging |
| `fql` | Full query logging |
| `security` | SSL/TLS utilities |
| `tools` | SSTable tools (export, scrub, upgrade, verify) |
| `utils` | General utilities: `FBUtilities`, `ByteBufferUtil`, bloom filters, etc. |

## Build System

Cassandra uses **Apache Ant** with `build.xml` as the primary build file. Maven metadata is also maintained for publishing artifacts, but day-to-day builds use Ant.

### Common Build Commands

```bash
# Compile main sources
ant build

# Build the main JAR
ant jar

# Compile everything including tests
ant build-test

# Clean build artifacts
ant clean

# Full clean (including downloaded dependencies)
ant realclean

# Generate IDE project files
ant generate-idea-files
ant generate-eclipse-files

# Build JavaDoc
ant javadoc

# Build distribution artifacts
ant artifacts
```

### Dependency Resolution

Dependencies are declared in `build.xml` and resolved automatically via Maven Ant Tasks from Maven Central. They are cached in `~/.m2/repository`. Override the repository URLs in `build.properties` (copy from `build.properties.default`).

## Running Tests

All test commands require `ant build-test` first (it's a dependency of the test targets).

### Unit Tests

```bash
# Run all unit tests
ant test

# Run a specific test class
ant testsome -Dtest.name=org.apache.cassandra.db.SomeTest

# Run specific test method(s)
ant testsome -Dtest.name=org.apache.cassandra.db.SomeTest -Dtest.methods=testMethod1,testMethod2

# Run tests from a file list (one class per line, e.g. org/apache/cassandra/db/SomeTest.java)
ant testclasslist -Dtest.classlistfile=testlist.txt
```

### Variant Test Runs

```bash
# Tests with SSTable compression enabled
ant test-compression

# Tests with Change-Data-Capture (CDC) enabled
ant test-cdc

# Tests with a system keyspaces directory configured
ant test-system-keyspace-directory

# Long-running tests
ant long-test

# Burn tests
ant test-burn

# CQL-specific tests
ant cql-test

# Run specific CQL tests
ant cql-test-some -Dtest.name=org.apache.cassandra.cql3.SomeTest
```

### In-JVM Distributed Tests

```bash
# Run all in-JVM dtests
ant test-jvm-dtest

# Run some in-JVM dtests
ant test-jvm-dtest-some -Dtest.name=org.apache.cassandra.distributed.test.SomeTest

# Build the dtest-compatible JAR (for use with Python dtests)
ant dtest-jar
```

### Python dtests (External)

Python dtests live in a separate repository: [cassandra-dtest](https://github.com/apache/cassandra-dtest). They use [CCM (Cassandra Cluster Manager)](https://github.com/pcmanus/ccm) to manage local clusters.

### Code Coverage

```bash
ant codecoverage
```

### Microbenchmarks (JMH)

```bash
ant build-jmh
ant microbench -Dbenchmark.name=SomeBenchmark
```

## Test Conventions

Follow guidelines in `TESTING.md`. Key points:

1. **Test structure**: Setup → precondition assertions → action under test → postcondition assertions.
2. **All branches and inputs** must be exercised. Test boundary values for ranges.
3. **All state transitions** should be tested, including illegal transitions (verify exceptions thrown).
4. **Avoid global state** by injecting dependencies as constructor arguments or overriding protected methods annotated `@VisibleForTesting`.
5. **Unit tests** (`test/unit`): Narrow scope — data structures, verb handlers, helpers.
6. **Integration tests**: Larger components with internode communication mocked where practical.
7. **dtests**: End-to-end cluster tests only. Not a substitute for Java functional tests.
8. **Don't mock the storage layer** when the component under test genuinely needs it.
9. Test classes go in `test/unit/org/apache/cassandra/<same-package-as-class>/`.

### Test Isolation

Use `SchemaLoader` and `ServerTestUtils` for tests that need schema/database state. Tests should clean up after themselves. Use `CassandraIsolatedJunit4ClassRunner` or `OrderedJUnit4ClassRunner` for tests requiring specific ordering or isolation.

## Code Style

Follow the [Cassandra code style wiki](https://cwiki.apache.org/confluence/display/CASSANDRA2/CodeStyle). Key conventions visible in the codebase:

- **Braces**: Opening brace on the same line.
- **Indentation**: 4 spaces (no tabs).
- **Imports**: No wildcard imports.
- **License header**: All source files must include the Apache 2.0 license header.
- **`@VisibleForTesting`**: Annotate methods/fields loosened for testing.
- **`Preconditions`**: Use Guava `Preconditions` for argument validation.
- **Logging**: Use SLF4J (`LoggerFactory.getLogger(ClassName.class)`).
- **Nullability**: Avoid returning `null`; use `Optional` or throw where appropriate.

## Configuration

Primary configuration is `conf/cassandra.yaml`, parsed into `org.apache.cassandra.config.Config` by `DatabaseDescriptor`. During tests, `DatabaseDescriptor.daemonInitialization()` or `DatabaseDescriptor.toolInitialization()` is called to load config.

JVM options are split by Java version:
- `conf/jvm8-server.options` / `conf/jvm11-server.options`
- `conf/jvm8-clients.options` / `conf/jvm11-clients.options`
- `conf/jvm-server.options` (version-agnostic)

## Running Cassandra

```bash
# Start in foreground (Ctrl-C to stop)
bin/cassandra -f

# Connect with CQL shell
bin/cqlsh

# Node management
bin/nodetool status
bin/nodetool ring

# SSTable tools
bin/sstableverify
bin/sstablescrub
bin/sstableloader
```

## Branch Strategy

The repository mirrors the upstream Apache branches:
- `trunk` — current development (4.1)
- `cassandra-4.0` — 4.0 maintenance
- `cassandra-3.11` — 3.11 maintenance
- `cassandra-3.0` — 3.0 maintenance

Changes are merged upward: `3.0 → 3.11 → 4.0 → trunk`.

## Contribution Workflow

1. File a [JIRA ticket](https://issues.apache.org/jira/browse/CASSANDRA/).
2. Develop on a local or GitHub branch.
3. Attach a patch to the JIRA or post a link to your GitHub branch.
4. **Do not open GitHub PRs** — the GitHub repo is a read-only mirror.
5. Patches are reviewed and committed to the official repo at `gitbox.apache.org`.

## CI

CircleCI is configured in `.circleci/`. Three resource tiers: LOWRES (default), MIDRES, HIGHRES. Config is generated from `config-2_1.yml` — do not edit `config.yml` directly. See `.circleci/readme.md` for update instructions.

## IDE Setup

```bash
# IntelliJ IDEA
ant generate-idea-files

# Eclipse
ant generate-eclipse-files
```

See the [IDEA guide](https://cwiki.apache.org/confluence/display/CASSANDRA2/RunningCassandraInIDEA) and [Eclipse guide](https://cwiki.apache.org/confluence/display/CASSANDRA2/RunningCassandraInEclipse) on the wiki.

## Useful Tools and Resources

- **CCM**: [Cassandra Cluster Manager](https://github.com/pcmanus/ccm) — manage local multi-node clusters for development
- **cassandra-dtest**: [Python distributed tests](https://github.com/apache/cassandra-dtest)
- **JIRA**: [issues.apache.org/jira/browse/CASSANDRA](https://issues.apache.org/jira/browse/CASSANDRA/)
- **Mailing lists**: dev@cassandra.apache.org, user@cassandra.apache.org
- **Slack**: `#cassandra` on [ASF Slack](https://s.apache.org/slack-invite)
- **Wiki**: [cwiki.apache.org/confluence/display/CASSANDRA2](https://cwiki.apache.org/confluence/display/CASSANDRA2/)
