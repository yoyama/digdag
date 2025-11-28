# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Digdag is a workflow engine for multi-step data processing. It executes workflows defined in `.dig` files (YAML format) with support for task dependencies, retries, scheduling, and a plugin system for extensibility.

## Build Commands

### Building the project
```bash
./gradlew build
```

### Running tests
```bash
# Run all tests
./gradlew check

# Run tests in a specific module
./gradlew digdag-core:test

# Run a specific test (requires CI_ACCEPTANCE_TEST=true for digdag-tests)
CI_ACCEPTANCE_TEST=true ./gradlew digdag-tests:test --info --tests acceptance.BuiltInVariablesIT
```

### Testing with PostgreSQL
By default, tests use H2 in-memory database. To use PostgreSQL:
```bash
export DIGDAG_TEST_POSTGRESQL="$(cat config/test_postgresql.properties)"
./gradlew check
```

### Building CLI executable
```bash
./gradlew cli
```
The executable will be created at `pkg/digdag-<version>.jar`

## Architecture

### Module Structure

The project is organized into multiple Gradle modules with clear separation of concerns:

- **digdag-spi**: Service Provider Interface - defines extension points for plugins (operators, storage, templates, etc.)
- **digdag-client**: Client library for REST API communication
- **digdag-core**: Core workflow execution engine containing:
  - `agent`: Task execution agents
  - `workflow`: Workflow execution logic (WorkflowExecutor)
  - `session`: Session and attempt management
  - `repository`: Project and workflow definition storage
  - `schedule`: Workflow scheduling
  - `database`: Database layer with JDBI
  - `config`: Configuration evaluation engine
  - `plugin`: Plugin loading and dependency management
  - `storage`: Archive storage abstraction
  - `queue`: Task queue implementation
  - `log`: Logging infrastructure
  - `notification`: Notification system
- **digdag-standards**: Standard built-in operators (echo, sh, py, rb, http, mail, etc.)
- **digdag-storage-s3**: S3 storage plugin
- **digdag-storage-gcs**: Google Cloud Storage plugin
- **digdag-server**: REST API server implementation
- **digdag-cli**: Command-line interface and server launcher
- **digdag-guice-rs** / **digdag-guice-rs-server**: Guice-based REST server framework
- **digdag-plugin-utils**: Utilities for plugin development
- **digdag-tests**: Integration and acceptance tests
- **digdag-commons**: Common utilities
- **digdag-docs**: Documentation (Sphinx-based)

### Dependency Flow
```
digdag-cli → digdag-server → digdag-core → digdag-spi
digdag-standards → digdag-core
digdag-storage-* → digdag-core
```

### Key Architectural Patterns

1. **Plugin System**: Uses Java ServiceLoader for extensibility. Plugins implement interfaces from `digdag-spi` (e.g., `OperatorFactory`, `StorageFactory`, `TemplateEngine`). Maven dependencies are resolved at runtime via Eclipse Aether.

2. **Dependency Injection**: Uses Google Guice throughout. Each module defines its own Guice modules.

3. **Operator Pattern**: All workflow tasks are executed by operators. Each operator type has a factory implementing `OperatorFactory` that creates `Operator` instances for execution.

4. **Workflow Execution**:
   - Workflows are parsed from `.dig` files into a task tree
   - `WorkflowExecutor` manages session attempts and task state transitions
   - Tasks progress through states: BLOCKED → READY → RUNNING → SUCCESS/ERROR
   - State is persisted in database (H2 or PostgreSQL)

5. **Database Layer**: Uses JDBI 2.x for database access with TransactionManager for transaction handling. Supports both H2 (in-memory, for testing) and PostgreSQL (production).

6. **Immutables**: Uses `org.immutables:value` annotation processor to generate immutable value classes. IntelliJ users should enable "Delegate IDE build/run actions to gradle" to avoid compile errors with annotation processing.

## Common Development Tasks

### Adding a new operator
1. Create a new `*OperatorFactory` class in `digdag-standards` implementing `OperatorFactory`
2. Implement `getType()` to return the operator name
3. Create an inner `Operator` class that implements the `run()` method
4. Register the factory in the Guice module

### Running the server locally
```bash
./gradlew cli
./pkg/digdag-<version>.jar server --memory
```

### Updating REST API documentation
```bash
./gradlew swaggerYaml  # Updates digdag-docs/src/api/swagger.yaml
```

### Building documentation
```bash
# Setup Python environment
python3 -m venv .venv
source .venv/bin/activate
pip install -r digdag-docs/requirements.txt -c digdag-docs/constraints.txt

# Build docs
./gradlew site
# Output: digdag-docs/build/html/index.html
```

## Important Notes

- **JDK Version**: Build requires JDK 8 (Java 8)
- **Test Coverage**: Reports generated at `digdag-*/build/reports/jacoco/test/html/index.html`
- **SpotBugs Reports**: Generated at `digdag-*/build/reports/findbugs/main.html`
- **CI Sharding**: Tests are automatically sharded across CI workers using `CI_NODE_INDEX` and `CI_NODE_TOTAL` environment variables
- **JavaScript Engine**: Uses GraalVM JS for JavaScript template evaluation in workflows
