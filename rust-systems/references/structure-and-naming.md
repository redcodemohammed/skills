# Structure and naming

The house rules for where Rust code goes and what it is called.

## Workspace layout

```
Cargo.toml              # [workspace] members + [workspace.dependencies]
crates/
  types/                # value types: Unid, Slug, Subdomain, typed ids
  rpc/                  # gRPC server side: RpcDomainError, rpc::internal
  upstream/             # gRPC client side: DomainError, unexpected, parse
  web/                  # HTTP side: AppError, Response<T>, Validated*, server
  ...
services/
  catalog/              # a gRPC service
  agora/                # an HTTP service
```

Member crates never pin versions:

```toml
[dependencies]
serde.workspace = true
types = { workspace = true, features = ["sea-orm"] }
```

## gRPC service

```
src/
  main.rs         # wiring only
  config.rs       # AppConfig (confique)
  db.rs           # connect, migrate, bootstrap
  entities/       # one file per table; mod.rs re-exports
  repository.rs   # <Thing>SeaOrmRepository
  request.rs      # parse_* / validate_* / required_* for proto fields
  grpc.rs         # <Area>GrpcHandler, impl of the generated service trait
  mapping.rs      # From<entity::Model> for proto types
  error.rs        # <Area>Error
```

The handler file is always `grpc.rs`, never `service.rs`.

## HTTP service

```
src/
  main.rs
  lib.rs
  config.rs
  clients.rs                  # gRPC clients this service calls
  app/                        # router, state, openapi, cors
  features/<name>/
    mod.rs                    # router(): the slice's routes
    rest.rs                   # handlers
    model.rs                  # DTOs (or model/<thing>.rs when large)
    error.rs                  # <Name>Error
    service.rs                # only when there is real logic
```

## Types

| Role | Pattern | Examples |
| --- | --- | --- |
| Handler | `<Area>GrpcHandler` | `CatalogGrpcHandler` |
| Repository | `<Thing><Tech>Repository` | `ProductSeaOrmRepository` |
| Config, state | `AppConfig`, `AppState` | |
| Error enum | `<Area>Error` | `CatalogError`, `ProjectError` |
| Result alias | `<Area>Result<T>` | `ProjectsResult<T>` |
| JSON body / gRPC message in | `<Verb><Noun>Request` | `CreateProjectRequest` |
| Query string | `<Verb><Noun>Query` | `ListProjectsQuery` |
| Grouped path params | `<Verb><Noun>Path` | `GetMemberPath` |
| Out | `<Verb><Noun>Response`, or the plain entity inside `Response<T>` | `ListProductsResponse`, `Project` |
| Into a repository or service | `<Verb><Noun>Params` | `CreateProjectParams`, `ListProductsParams` |
| Checked or stored data | plain noun | `Project`, `ProductAsset`, `category::Model` |

The verb + noun matches the handler: `list_products` → `ListProductsQuery` → `ListProductsParams`. `List` takes a plural noun, `Create`/`Get`/`Update`/`Delete` a singular one. Don't prefix checked data with `Validated`: once a value of the type exists, it is valid.

### Typed ids

One empty enum per entity, next to its id alias, in `types::ids`:

```rust
pub enum Product {}
pub type ProductId = Unid<Product>;
```

An empty enum can never be constructed, so it is clearly a type-level marker and needs no `Marker` suffix. Don't use `struct ProductMarker;`.

## Functions

snake_case, verb first.

- Repositories: `get` (one, returns `Option`), `list` (returns `(items, total)`), `create`, `update`, `delete` (returns `bool`: did it hit a row), `find_*` (lookup by something other than the id), `ensure_*` (get or create).
- Input helpers: `parse_*` (text to a type, can fail), `validate_*` (checks only, returns `()` or the cleaned value), `required_*` (must be present and non-empty).
- Conversions: `From` / `TryFrom` first. Otherwise `from_*` / `to_*` (`from_status`, `to_timestamp`) or `<thing>_with_<extra>` (`product_with_assets`).
- Constructors: `new`; alternatives say what they take (`from_stored`, `connect_lazy`).

## Variables

Full words named after what they hold: `project_id`, `category_repo`, `asset_models`, `page_size`. Short names only for the usual ones: `req`, `err`, `txn`, `db`, `cfg` in `main`.

## Constants

`SCREAMING_SNAKE_CASE`, at the top of the file that uses them, or in `consts.rs` when shared across a service. Limits and defaults use a prefix: `MAX_PAGE_SIZE`, `MAX_NAME_LEN`, `MIN_SUBDOMAIN_LEN`, `DEFAULT_PAGE_SIZE`.

## Booleans

- Stored state is a bare adjective or participle: `published`, `ready`, `pending`, `archived`.
- Computed answers and methods are questions: `is_owner`, `is_image()`, `has_assets()`.
- Optional query flags read the same way and get a default from a method: `include_archived: Option<bool>` with `fn include_archived(&self) -> bool`.

## Modules

- Every module starts with a one-sentence `//!` line.
- All `use` statements go at the top of the file, grouped std, external, then `crate::` (rustfmt reorders within groups).
- Long files may split into sections with a `// --- Section ---` comment line; a file that needs more than two or three is ready to become a module folder.
