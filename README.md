<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark-v2.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light-v2.svg">
  <img alt="poponyas — Rodion, backend developer — Go, Python and Lua" src="./assets/header-light-v2.svg" width="100%">
</picture>

### Hi, I'm Rodion

I build backends in Go, from HTTP APIs and gRPC services to applications powered by PostgreSQL.
My projects cover authentication, messaging, ticket booking and event-driven analytics.
I also contribute to the Go backend of **[Tonight](https://github.com/poponyas/Tonight)**, a meetup app built with a team.

## Tech stack

**Languages**

<p>
  <img src="./assets/go.svg" alt="Go" height="28" width="56">
  <img src="./assets/python.svg" alt="Python" height="28" width="74">
  <img src="./assets/lua.svg" alt="Lua" height="28" width="56">
</p>

**Backend**

<p>
  <img src="./assets/http.svg" alt="HTTP / REST" height="28" width="110">
  <img src="./assets/grpc.svg" alt="gRPC" height="28" width="59">
  <img src="./assets/protobuf.svg" alt="Protocol Buffers" height="28" width="147">
</p>

**Data & storage**

<p>
  <img src="./assets/postgresql.svg" alt="PostgreSQL" height="28" width="103">
  <img src="./assets/redis.svg" alt="Redis" height="28" width="66">
  <img src="./assets/elasticsearch.svg" alt="Elasticsearch" height="28" width="125">
  <img src="./assets/kafka.svg" alt="Kafka" height="28" width="66">
  <img src="./assets/clickhouse.svg" alt="ClickHouse" height="28" width="103">
  <img src="./assets/s3.svg" alt="S3" height="28" width="56">
</p>

**Infrastructure**

<p>
  <img src="./assets/docker.svg" alt="Docker Compose" height="28" width="132">
  <img src="./assets/kubernetes.svg" alt="Kubernetes" height="28" width="103">
  <img src="./assets/git.svg" alt="Git" height="28" width="56">
</p>

**Observability**

<p>
  <img src="./assets/prometheus.svg" alt="Prometheus" height="28" width="103">
  <img src="./assets/grafana.svg" alt="Grafana" height="28" width="81">
  <img src="./assets/opentelemetry.svg" alt="OpenTelemetry" height="28" width="125">
</p>

## Selected projects

### 🎟️ [TicketRush](https://github.com/poponyas/TicketRush)

> A ticket booking platform covering event discovery, reservations and QR-based admission.

The Go backend handles concurrent bookings with PostgreSQL transactions, enforces role-based access and processes booking events through Kafka and ClickHouse for asynchronous analytics.  
`Go` `PostgreSQL` `Redis` `Kafka` `ClickHouse`

### 🌙 [Tonight](https://github.com/poponyas/Tonight)

> A meetup app with an Android client and a Go backend, developed as a team.

My backend work covers registration and authentication, user profiles, meetup participation and S3-backed avatar storage; the application also includes a chat service.  
`Go` `PostgreSQL` `S3` `Android / Kotlin`

### 💬 [GrpcChat](https://github.com/poponyas/GrpcChat)

> A terminal-based messaging app with group chats and direct conversations.

Uses gRPC for real-time message delivery, with account sessions and persistent chat history in PostgreSQL.  
`Go` `gRPC` `Protocol Buffers` `PostgreSQL`

### 🔐 [ServiceAuth](https://github.com/poponyas/ServiceAuth)

> An authentication service exposing registration, login and admin-role checks over gRPC.

Combines JWT-based authentication, bcrypt password hashing and PostgreSQL-backed user storage, with Protocol Buffers defining the service contract.  
`Go` `gRPC` `PostgreSQL` `JWT` `bcrypt`
