# CLAUDE.md - AI Assistant Guide for ServiceComb Java Chassis

## Project Overview

Apache ServiceComb Java Chassis is a microservices SDK for rapid development of microservices in Java, providing service registration, service discovery, dynamic routing, and service management. Current version is **3.3.0-SNAPSHOT** (Java Chassis 3).

The framework's core design principle is **decoupling programming models from communication models** - developers focus on APIs during development and can flexibly switch communication models during deployment. The transport layer is built on Vert.x for reactive, non-blocking I/O, while exposing synchronous development interfaces for business logic.

- **GroupId:** `org.apache.servicecomb`
- **ArtifactId:** `java-chassis`
- **License:** Apache License 2.0
- **Java:** OpenJDK 17 required
- **Parent POM:** `org.apache:apache:34`
- **Docs:** https://servicecomb.apache.org/references/java-chassis/zh_CN/

## Build Commands

```bash
# Standard build (compile + unit tests)
mvn clean install

# Quick build (skip checks)
mvn clean install -DskipTests -Dcheckstyle.skip -Dspotbugs.skip=true

# Build with integration tests (requires Docker)
mvn clean install -Pdocker -Pit

# Build with code coverage
mvn clean install -Pjacoco -Pcoverage

# Full CI build (matches GitHub Actions)
mvn clean install -Dcheckstyle.skip -Dspotbugs.skip=true -B -Pdocker -Pjacoco -Pit -Pcoverage

# Run only checkstyle
mvn -B -Pit install -DskipTests -Dspotbugs.skip=true checkstyle:check

# Run only SpotBugs
mvn -B -Pit -DskipTests clean verify spotbugs:spotbugs

# Build a single module (e.g., core)
mvn clean install -pl core -am

# OWASP dependency security check (slow, manual only)
mvn verify -Powasp-dependency-check
```

**Required tools:** JDK 17 (Temurin), Maven 3.9.9+

## Module Structure

```
java-chassis/
├── dependencies/          # Centralized dependency version management (BOM)
├── parents/               # Parent POM with test dependency defaults
├── foundations/           # Foundation libraries (9 modules)
│   ├── foundation-spi        # Service Provider Interface framework
│   ├── foundation-vertx       # Vert.x integration
│   ├── foundation-common      # Common utilities (Jackson, Spring, Guava)
│   ├── foundation-config      # Configuration management
│   ├── foundation-metrics     # Metrics abstractions
│   ├── foundation-ssl         # SSL/TLS handling
│   ├── foundation-test-scaffolding  # Test utilities
│   ├── foundation-protobuf    # Protocol Buffers support
│   └── foundation-registry    # Service registry abstractions
├── core/                  # Core runtime engine (invocation, filters, bootstrap)
├── swagger/               # OpenAPI spec generation and invocation
├── providers/             # Programming model implementations
│   ├── provider-springmvc     # Spring MVC @RequestMapping
│   ├── provider-pojo          # Plain POJO with @RpcSchema
│   ├── provider-jaxrs         # JAX-RS @Path
│   └── provider-rest-common   # Shared REST infrastructure (@RestSchema)
├── transports/            # Network transport protocols
│   ├── transport-rest         # HTTP/REST (Vert.x-based)
│   ├── transport-highway      # Custom high-performance RPC protocol
│   └── transport-common       # Shared transport infrastructure
├── handlers/              # Request/response processing pipeline
│   ├── handler-loadbalance        # Client-side load balancing
│   ├── handler-governance         # Service governance (routing, retries)
│   ├── handler-fault-injection    # Chaos engineering
│   ├── handler-flowcontrol-qps    # Rate limiting
│   ├── handler-router             # Dynamic routing
│   ├── handler-publickey-auth     # Public key authentication
│   └── handler-tracing-zipkin     # Zipkin distributed tracing
├── service-registry/      # Pluggable registry backends (8 implementations)
│   ├── registry-service-center    # Apache ServiceComb Service Center
│   ├── registry-consul            # HashiCorp Consul
│   ├── registry-zookeeper         # Apache ZooKeeper
│   ├── registry-nacos             # Alibaba Nacos
│   ├── registry-etcd              # ETCD
│   ├── registry-lightweight       # In-memory lightweight
│   ├── registry-local             # Single-JVM local
│   └── registry-zero-config       # Zero-configuration (multicast)
├── dynamic-config/        # Dynamic configuration sources (7 implementations)
│   ├── config-apollo, config-nacos, config-consul
│   ├── config-zookeeper, config-etcd, config-kie, config-cc
├── spring-boot/           # Spring Boot starters
│   └── spring-boot-starters/
│       ├── java-chassis-spring-boot-starter-standalone  # Standalone Vert.x server
│       └── java-chassis-spring-boot-starter-servlet     # Servlet container
├── edge/                  # Edge service / API gateway
├── metrics/               # Metrics (Micrometer integration)
├── tracing/               # Distributed tracing (Zipkin/Brave)
├── governance/            # Service governance policies
├── solutions/             # Solution templates
├── clients/               # HTTP clients for registries and config centers
├── common/                # Common modules (access-log, protobuf, rest)
├── huawei-cloud/          # Huawei Cloud integrations
├── demo/                  # Integration test demos (19+ projects, activated with -Pit)
├── coverage-reports/      # Aggregated coverage reports
├── ci/                    # CI configuration (checkstyle, spotbugs configs)
├── etc/                   # IDE code style configs (Google Java Style)
└── distribution/          # Release packaging (activated with -Prelease)
```

### Dependency Flow

```
dependencies/ (BOM - version management)
  └─> parents/default/ (inherits BOM, adds test deps)
       └─> All modules inherit from parents/default
            foundations → core → providers/transports/handlers → spring-boot starters
```

## Key Dependencies

| Dependency | Version | Purpose |
|---|---|---|
| Spring Boot | 3.3.5 | Application framework |
| Spring Framework | 6.1.10 | Core framework |
| Vert.x | 4.5.14 | Async/event-driven transport |
| Jackson | 2.18.3 | JSON/XML serialization |
| Netty | 4.1.119.Final | Network I/O |
| Protocol Buffers | 3.23.4 | Binary serialization |
| Micrometer | 1.14.6 | Metrics |
| Brave | 6.2.0 | Distributed tracing |
| Resilience4j | 1.7.0 | Fault tolerance |

## Architecture Deep Dive

### Core Design: Decoupled Programming & Communication

Consumer, transport, handler/filter, and producer are decoupled. Each layer works together through OpenAPI contract definitions. This means:
- A service written with SpringMVC annotations can be called via REST or Highway transport
- Consumer code can call services using RPC proxy or RestTemplate without knowing the transport
- Filters apply uniformly regardless of programming model or transport

### SPI Plugin System

All extensible components use Java's `ServiceLoader` via `SPIServiceUtils` (`foundation-spi`). Plugins are registered in `META-INF/services/` files.

Key SPI extension points:
- `org.apache.servicecomb.core.Transport` - Transport implementations
- `org.apache.servicecomb.core.ProducerProvider` - Programming model providers
- `org.apache.servicecomb.core.filter.FilterProvider` - Filter providers

```java
// Load all implementations sorted by priority
List<Transport> transports = SPIServiceUtils.loadSortedService(Transport.class);
// Get highest-priority implementation
Transport transport = SPIServiceUtils.getPriorityHighestService(Transport.class);
```

### Filter Chain

The `Filter` interface (`core/src/main/java/.../core/filter/Filter.java`) is the core processing pipeline:

```java
public interface Filter extends Ordered {
  String getName();
  CompletableFuture<Response> onFilter(Invocation invocation, FilterNode nextNode);
  default boolean enabledForTransport(String transport) { return true; }
  default boolean enabledForMicroservice(String application, String serviceName) { return true; }
}
```

Three filter chains exist: **consumer**, **provider**, **edge**. Managed by `FilterChainsManager`.

Filter types: `ConsumerFilter`, `ProviderFilter`, `EdgeFilter`. Configuration per-microservice:
- `servicecomb.filter.<name>.<app>.<service>.order` - Execution order
- `servicecomb.filter.<name>.<app>.<service>.enabled` - Enable/disable

### Invocation Lifecycle

`Invocation` (`core/src/main/java/.../core/Invocation.java`) represents a microservice call. Types: `CONSUMER`, `PROVIDER`, `EDGE`.

Producer-side flow (`ProducerInvocationFlow`):
1. Create `Invocation` from incoming request
2. Call `invocation.onStart()` (initialize trace, record start time)
3. Run through filter chain (`providerFilterChain.onFilter(invocation)`)
4. Execute business method
5. Encode response
6. `invocation.onFinish(response)`

Key events published: `InvocationStartEvent`, `InvocationBusinessMethodStartEvent`, `InvocationBusinessFinishEvent`, `InvocationFinishEvent`.

### Programming Models

**Spring MVC** - Use `@RestSchema` + Spring MVC annotations:
```java
@RestSchema(schemaId = "controller")
@RequestMapping(path = "/springmvc/controller", produces = MediaType.APPLICATION_JSON)
public class ControllerImpl {
  @GetMapping(path = "/add")
  public int add(@RequestParam("a") int a, @RequestParam("b") int b) {
    return a + b;
  }
}
```

**POJO/RPC** - Use `@RpcSchema` + plain interfaces:
```java
@RpcSchema(schemaId = "smartCare")
public class SmartCareImpl implements SmartCare {
  @Override
  public Response addApplication(Application app) { ... }
}
```

**JAX-RS** - Use `@RestSchema` + JAX-RS annotations (`@Path`, `@GET`, `@POST`, etc.)

**Consumer-side** - Use `Invoker.createProxy()` for RPC or `RestTemplate` for REST calls.

### Transport Layer

`Transport` interface (`core/src/main/java/.../core/Transport.java`):
- `getName()` - "rest" or "highway"
- `init()` - Start listening
- `getEndpoint()` - Local address
- `getPublishEndpoint()` - Address reported to registry

**REST** (`transport-rest-vertx`): HTTP over Vert.x, supports HTTP/2, compression, SSL
**Highway** (`transport-highway`): Custom binary RPC protocol for high-performance internal communication

### Configuration System

Primary config file: `microservice.yaml` (loaded from classpath, merged from all JARs).

```yaml
servicecomb:
  service:
    application: myapp
    name: my-service
    version: 1.0.0
  registry:
    sc:
      address: http://127.0.0.1:30100
      autodiscovery: true
  rest:
    address: 0.0.0.0:8080
  highway:
    address: 0.0.0.0:7070
  tracing:
    enabled: true
    samplingRate: 0.5
```

Key property namespaces:
| Namespace | Purpose |
|---|---|
| `servicecomb.service.*` | Service identity (application, name, version) |
| `servicecomb.registry.*` | Registry endpoints and discovery settings |
| `servicecomb.rest.*` | REST transport (address, compression, HTTP/2) |
| `servicecomb.highway.*` | Highway transport (address, verticle count) |
| `servicecomb.invocation.*` | Timeouts, per-schema settings |
| `servicecomb.flowcontrol.*` | Rate limiting (QPS, strategy) |
| `servicecomb.filter.*` | Per-microservice filter ordering/enabling |
| `servicecomb.tracing.*` | Distributed tracing (enabled, sampling rate) |
| `servicecomb.datacenter.*` | Data center metadata |

## Testing

### Frameworks
- **JUnit 5** (Jupiter 5.12.2) - primary; JUnit 4 (4.13.2) supported via Vintage engine
- **Mockito** 5.15.2 - mocking
- **AssertJ** 3.27.3 - fluent assertions
- **Awaitility** 4.3.0 - async testing
- **JMockit** 1.34 - advanced mocking (used in some modules)

### Conventions
- Unit tests: `src/test/java/` with `*Test.java` naming
- Integration tests: `*IT.java` suffix, run with Failsafe plugin
- Integration test demos live in `demo/` module (activated with `-Pit` profile)
- Docker-based integration tests require `-Pdocker` profile
- Surefire runs with 2 forks, alphabetical ordering

### Running Tests
```bash
# Unit tests only
mvn test

# Unit + integration tests
mvn verify -Pit

# Skip tests entirely
mvn install -DskipTests

# Single test class
mvn test -pl core -Dtest=SomeTest

# Ignore test failures
mvn install -Dmaven.test.failure.ignore=true
```

## Code Style & Quality

### Style Rules
- **Google Java Style** - IDE configs in `etc/` (Eclipse and IntelliJ formatters)
- **Checkstyle** config: `ci/checkstyle/checkstyle.xml`
- **SpotBugs** exclusions: `ci/spotbugs/exclude.xml`

### Key Checkstyle Rules
- No tab characters (spaces only)
- No trailing whitespace
- Newline at end of file
- No star imports (`import java.util.*` forbidden)
- No unused or redundant imports
- Braces required around all `if/else/for/while/do` blocks
- `else` on same line as closing brace: `} else {`
- Local variables: camelCase (`^[a-z][a-zA-Z0-9]*$`)
- Long literals use uppercase L (e.g., `100L` not `100l`)
- Switch statements must have default clause
- Whitespace required around operators and keywords
- `Throwables.propagate()` is banned (deprecated)
- Suppression: use `// CHECKSTYLE.OFF` / `// CHECKSTYLE.ON` comments

### Package Naming
- Root package: `org.apache.servicecomb`
- Sub-packages follow module structure:
  - `org.apache.servicecomb.core.*` - Core runtime (invocation, filter, exception, bootstrap)
  - `org.apache.servicecomb.foundation.*` - Foundation libraries
  - `org.apache.servicecomb.provider.*` - Providers (springmvc, pojo, jaxrs)
  - `org.apache.servicecomb.transport.*` - Transports
  - `org.apache.servicecomb.registry.*` - Registry implementations
  - `org.apache.servicecomb.demo.*` - Demo applications

## CI/CD (GitHub Actions)

Workflows in `.github/workflows/`:

| Workflow | Trigger | What it does |
|---|---|---|
| `maven.yml` | Push/PR to master | Full build + tests + coverage (60min timeout) |
| `checkstyle.yml` | PR to master | Checkstyle validation |
| `spotbugs.yml` | PR to master | SpotBugs static analysis |
| `rat_check.yml` | PR to master | Apache license header verification |
| `linelint.yml` | PR to master | Line format checking |
| `typo_check.yml` | PR to master | Typo detection (`.typos.toml` config) |

## Maven Profiles

| Profile | Purpose |
|---|---|
| `-Pit` | Include `demo/` module for integration tests |
| `-Pdocker` | Enable Docker-based integration tests |
| `-Pjacoco` | Activate JaCoCo code coverage |
| `-Pcoverage` | Include coverage-reports module |
| `-Prelease` | Release build (GPG signing, javadoc, sources, distribution) |
| `-Pdocker-machine` | Docker Machine support |
| `-Powasp-dependency-check` | OWASP CVE scanning (slow, manual) |

## PR/Contribution Guidelines

- File a [JIRA issue](https://issues.apache.org/jira/browse/SCB) before starting work (except trivial typos)
- PR title format: `[SCB-XXX] Fixes bug in <description>`
- Each commit should have a meaningful subject and body
- Run `mvn clean install -Pit` before submitting
- All files must include Apache License 2.0 header (enforced by RAT)
- Large contributions require Apache ICLA

## Key Classes Reference

| Class/Interface | Module | Purpose |
|---|---|---|
| `Invocation` | core | Represents a microservice invocation (consumer/provider/edge) |
| `Filter` | core | Filter chain interface for request/response processing |
| `FilterChainsManager` | core | Manages consumer/provider/edge filter chains |
| `Transport` | core | Transport protocol interface (REST, Highway) |
| `OperationMeta` | core | Metadata for a microservice operation |
| `ProducerProvider` | core | SPI for registering programming model providers |
| `ProducerInvocationFlow` | core | Producer-side invocation lifecycle |
| `RestSchema` | provider-rest-common | Annotation for REST service schemas |
| `RpcSchema` | provider-pojo | Annotation for POJO/RPC service schemas |
| `SPIServiceUtils` | foundation-spi | Service loader utility for all SPI extensions |
| `AbstractFilter` | core | Base class for filters with per-microservice config |

## Common Pitfalls

- Java 17 module system requires `--add-opens` flags for tests (already configured in surefire)
- The `demo/` module is only included with `-Pit` profile
- Docker must be running for integration tests (`-Pdocker`)
- Checkstyle and SpotBugs run by default in the build; skip with `-Dcheckstyle.skip -Dspotbugs.skip=true` for faster iteration
- The `dependencies/default/pom.xml` manages all third-party versions; do not declare versions in individual module POMs
- Java Chassis 3 uses Open API 3.0.x which is **not compatible** with Java Chassis 2 (Open API 2.0.x); all services in a deployment must use the same major version
