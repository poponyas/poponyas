<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="poponyas — Rodion, Go backend developer" src="./assets/header-light.svg" width="100%">
</picture>

### Hi, I'm Rodion

I build backends in Go, from HTTP APIs and gRPC services to applications powered by PostgreSQL.
My projects cover authentication, messaging, ticket booking and event-driven analytics.
I also contribute to the Go backend of **[Tonight](https://github.com/poponyas/Tonight)**, a meetup app built with a team.

### Tech stack

**Backend:** Go · HTTP / REST · gRPC · Protocol Buffers · Lua 
**Data & storage:** PostgreSQL · Redis · Elasticsearch · Kafka · ClickHouse · S3  
**Infrastructure:** Docker Compose · Kubernetes · Git  
**Observability:** Prometheus · Grafana · OpenTelemetry

### Selected projects

**[TicketRush](https://github.com/poponyas/TicketRush)**  
A ticket booking platform covering event discovery, reservations and QR-based admission.
The Go backend handles concurrent bookings with PostgreSQL transactions, enforces role-based access and processes booking events through Kafka and ClickHouse for asynchronous analytics.  
`Go` `PostgreSQL` `Redis` `Kafka` `ClickHouse`

**[Tonight](https://github.com/poponyas/Tonight)**  
A meetup app with an Android client and a Go backend, developed as a team.
My backend work covers registration and authentication, user profiles, meetup participation and S3-backed avatar storage; the application also includes a chat service.  
`Go` `PostgreSQL` `S3` `Android / Kotlin`

**[GrpcChat](https://github.com/poponyas/GrpcChat)**  
A terminal-based messaging app with group chats and direct conversations.
Uses gRPC for real-time message delivery, with account sessions and persistent chat history in PostgreSQL.  
`Go` `gRPC` `Protocol Buffers` `PostgreSQL`

**[ServiceAuth](https://github.com/poponyas/ServiceAuth)**  
An authentication service exposing registration, login and admin-role checks over gRPC.
Combines JWT-based authentication, bcrypt password hashing and PostgreSQL-backed user storage, with Protocol Buffers defining the service contract.  
`Go` `gRPC` `PostgreSQL` `JWT` `bcrypt`
