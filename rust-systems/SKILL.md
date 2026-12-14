---
name: rust-systems
description: Rust version of the code-systems skill. Rules for structuring, naming and writing Rust services and crates, drawn from how the Shopzoon codebase is built (Cargo workspace, axum REST, tonic gRPC, sea-orm). Use whenever creating, planning, refactoring or reviewing Rust code, a crate, a service, a handler, a repository, a DTO or an error type, even if the request only says "add a feature" or "add an endpoint".
---

# Building Rust systems

This is the Rust version of the general [`code-systems`](../code-systems/SKILL.md) skill. It applies the same golden rule (**build systems, not features**) and clean code rules with Rust's own tools: crates and modules, traits, enums, `Result` and `Option`, ownership. Follow `code-systems` too; where the two differ, this skill wins for Rust.

The rules come from how Shopzoon is built: a Cargo workspace of shared crates and services, with axum for REST, tonic for gRPC and sea-orm for Postgres. Where Shopzoon itself is not consistent yet, the rule here is the one that was chosen, and new code follows it.

## The golden rule, in Rust

A system is a crate or module that does one job and works wherever you put it. Before writing anything, ask: "Could another service use this crate or module without edits?" If not, it is a feature.

Signs you are building a feature, not a system:

- It reaches for globals: a `static` client, a `lazy_static` config, `std::env::var` deep inside logic.
- It takes or returns another layer's types: a repository that returns `tonic::Status`, a handler that builds SQL.
- It is copy-pasted into a second service instead of moving into `crates/`.
- Its name describes a screen or a page rather than a job.

## 1. One sentence, as the module's `//!` line

Every module starts with a `//!` doc comment that says, in one sentence, what it is for. If the sentence needs "and also", split the module.

```rust
//! Parsing and validation for incoming gRPC request fields.
```

## 2. Where code goes

- **One Cargo workspace.** Shared libraries live in `crates/`, deployable binaries in `services/`. Every dependency version is set once in the root `[workspace.dependencies]`; member crates write `foo.workspace = true`.
- **Shared crates are small and do one job** (`types` for value types and typed ids, `rpc` for the gRPC server side, `upstream` for the gRPC client side, `web` for the HTTP side). Heavy dependencies (sqlx, sea-orm, prost) sit behind cargo features.
- **When two services repeat code, it moves into a shared crate.**
- **A gRPC service is flat, one file per job:** `main.rs`, `config.rs`, `db.rs`, `entities/` (one file per table), `repository.rs`, `request.rs` (parse and validate), `grpc.rs` (handlers; always this name), `mapping.rs` (entity to proto), `error.rs`.
- **An HTTP service is split by feature:** `app/` (router, state), `clients.rs`, and `features/<name>/` with `mod.rs` (router), `rest.rs` (handlers), `model.rs` (DTOs), `error.rs`, and `service.rs` only when there is logic beyond calling one client or repository.
- **No service layer by default.** A handler calls the repository directly until there is real logic to put between them.

## 3. Commands down, errors and values up

- **`main.rs` only wires.** It loads config, builds repositories and clients, passes them into `AppState` or a handler's `new()`, and starts the server. No globals, no `static` state.
- **Dependencies come in through `new()` or `AppState`.** Something that may be swapped later (a template loader, a storage backend) is a trait, held as `Arc<dyn Trait>` or a generic.
- A lower layer never knows its caller: repositories return domain results, not HTTP or gRPC types; handlers translate.

## 4. Types at the edge, typed inside

- **Parse at the edge.** HTTP handlers take `ValidatedJson`, `ValidatedQuery` and `ValidatedPath`, which deserialize and run `validator` rules before the handler body runs. gRPC handlers parse proto strings into typed ids and enums straight away with `request.rs` helpers. Past the edge, no function takes a raw `String` id.
- **Ids are typed:** `ProjectId = Unid<Project>`, never a bare `Uuid`.
- **A closed set of values is an `enum`**, not a `&str`.
- **Settings are a typed `AppConfig`** (`confique`), each field with its env var and default.

## 5. Data in structs, behaviour in `impl`s

- DTOs, params and entities are plain structs with `derive`s and no behaviour beyond small accessors (`query.page()`).
- Conversions are `From` / `TryFrom` impls in `mapping.rs` (or `model.rs` for DTOs).
- Behaviour lives in handlers, services and repositories, which take data in and give data back.

## Naming, inputs and outputs, errors

These are the house rules in detail. Read them before writing a new handler, DTO, repository or error type:

- `references/structure-and-naming.md`: file layout, type, function, variable, constant and boolean names.
- `references/inputs-outputs-errors.md`: request types, responses, repositories, error enums, internal errors.

The short version:

- I/O types are **verb + noun + suffix**, matching the handler: `…Request` (JSON body or gRPC message), `…Query` (query string), `…Path` (grouped path params), `…Response`, `…Params` (into a repository or service). Checked or stored data is a plain noun (`Project`).
- Each slice owns **one error enum**: `thiserror` + serde `{code, details}` in `SCREAMING_SNAKE_CASE`, implementing `ApiError` or `RpcDomainError` with an exhaustive `match`.
- Internal failures are `anyhow`, logged and reported **once**, at the boundary, and reach the caller as an opaque `INTERNAL_ERROR`.

## Anti-patterns and patterns

- `references/anti-patterns.md`: what to avoid, each with a before and after.
- `references/patterns.md`: the idioms to reach for (ownership, `Result`/`Option`, iterators, `match`, enums and traits for the domain).

## Checklist before calling it done

- [ ] Every module starts with a one-sentence `//!` line, with no "and also".
- [ ] It sits in the right place (`crates/` if shared, the right file in its service) and imports nothing from its callers.
- [ ] `main.rs` only wires; dependencies come in through `new()` or `AppState`; no globals.
- [ ] Input is parsed at the edge; ids are typed; closed sets are enums.
- [ ] Names follow `references/structure-and-naming.md`; I/O types use the agreed suffixes.
- [ ] Errors use the slice's `thiserror` enum; internal errors are reported once and stay opaque.
- [ ] No `unwrap`, `expect` or `panic!` outside tests, except `expect` on an invariant with a reason.
- [ ] `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` and `cargo test` pass.
