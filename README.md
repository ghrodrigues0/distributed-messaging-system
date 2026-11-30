# Distributed Messaging System

A distributed messaging (email-like) system in **Java**, made of user and message services that talk to each other over **REST (JAX-RS)** and **gRPC**, across several domains. Built in pairs for the *Distributed Systems* course at NOVA School of Science and Technology (NOVA FCT), 2025/26.

> **Starting point:** the course staff provided a reference solution for the first project (users and messages services in REST and gRPC, Hibernate persistence and service discovery). This repository contains our second project, built on top of that base. The work described under *What we built* is ours.

## What we built

- **TLS between services:** every REST and gRPC server runs over TLS, with per-domain keystores and a shared truststore.
- **Protected admin operations:** internal admin endpoints require a shared service secret, sent in a header (REST) or in gRPC metadata.
- **Zoho Mail integration (OAuth 2.0):** a messages service backed by a real Zoho Mail account. It authenticates with OAuth 2.0, refreshes the access token automatically, and sends, lists, searches and deletes emails through the Zoho Mail API.
- **Replication with Apache Kafka:** a replicated messages service. Each operation is published to a Kafka topic and applied by every replica in the same order (state machine replication), with deduplication of events already processed.
- **Version headers:** each response from the replicated service carries the Kafka offset of the operation in an `X-MESSAGES-version` header, so clients can tell which state they have seen.

## Stack

- Java 17, Maven
- JAX-RS (Jersey), gRPC
- Hibernate
- Apache Kafka
- TLS (Java keystores)
- OAuth 2.0 (ScribeJava) with the Zoho Mail API
- Docker

## Project layout

| Package | What it holds |
|---|---|
| `api` | Service interfaces and data types (`User`, `Message`, `Result`) |
| `impl/java/servers` | Service logic: users, messages, replicated messages, Zoho-backed messages |
| `impl/rest`, `impl/grpc` | REST and gRPC servers and clients |
| `impl/zoho` | OAuth 2.0 setup, token management and Zoho Mail API types |
| `impl/utils` | Kafka publisher, subscriber and topic helpers |
| `tls/` | Test keystores and certificates for the local Docker domains |

## Running

The project runs inside Docker, with the course's test image.

1. Set the Zoho credentials as environment variables (they are not stored in the code):

   ```bash
   export ZOHO_CLIENT_ID=...
   export ZOHO_CLIENT_SECRET=...
   export ZOHO_REFRESH_TOKEN=...
   ```

2. Build the image and run the tests:

   ```bash
   mvn clean package
   ./test-sd-tp2.sh
   ```

The keystores in `tls/` use the course's default test passwords and only secure the local Docker network used by the tests. They are not meant for production.

## Authors

- Guilherme Rodrigues ([@ghrodrigues0](https://github.com/ghrodrigues0))
- Diogo Maia ([@DMaiaFCT](https://github.com/DMaiaFCT))

Base solution for the first project by the NOVA FCT Distributed Systems course staff.
