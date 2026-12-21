# Instructions for AI coding agents

IBKR Facade is a Spring Boot REST gateway in front of the Interactive Brokers TWS API. See [README.md](README.md)
for the architecture, the REST API and the configuration.

Build and run the unit tests with `mvn package` (JDK 21+, the TWS API jar is vendored in `lib`).

## Keep the documentation and the presentation in sync

The default branch is `master`.

When a change affects the business logic, updating the related documentation is part of the task, and has to be
done before the change is pushed to `master`:

- [README.md](README.md), including its diagrams,
- [docs/openapi.yaml](docs/openapi.yaml), when the REST API changes,
- the project presentation: [IBKR Facade – presentation](https://claude.ai/artifact/1iDAMCEKckXBbJvAV9rJk7).

Business logic means anything a user of the facade can notice, for example:

- the REST endpoints, their parameters, responses and error codes,
- the order safety checks (paper / live guard, market price check, idempotency) and the order lifecycle,
- market data, prices, futures, options, account, positions and news behaviour,
- the configuration properties and their defaults, the authentication, the deployment (Docker Compose stack).

A refactoring, a test or a build change with no visible effect needs no update.

The presentation is not stored in this repository. If you can't edit it, don't skip it silently: tell the person
you work for which slides are out of date and what has to change on them.
