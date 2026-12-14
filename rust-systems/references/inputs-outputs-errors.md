# Inputs, outputs and errors

How data enters a Rust service, how it leaves, and how failures are reported.

## Inputs: parse at the edge

Untrusted input is turned into typed values once, at the handler, and nothing past that point sees raw strings.

### HTTP

Handlers take the `web` extractors. They deserialize, run `validator` rules, and turn any failure into a `VALIDATION_FAILED` error with field paths before the handler body runs.

```rust
pub async fn create_project(
    auth: AuthUser,
    State(state): State<AppState>,
    ValidatedJson(input): ValidatedJson<CreateProjectRequest>,
) -> AppResult<Response<Project>> { ... }
```

```rust
#[derive(Debug, Clone, Deserialize, Validate, ToSchema)]
pub struct CreateProjectRequest {
    /// Surrounding whitespace is trimmed, so a blank name is rejected.
    #[serde(deserialize_with = "trimmed")]
    #[validate(length(min = 1, max = 128, message = "name must be 1-128 characters"))]
    pub name: String,
    #[validate(custom(function = "validate_subdomain"))]
    pub subdomain: String,
    pub project_type_id: ProjectTypeId,
}
```

- Clean while deserializing: `trimmed` / `trimmed_opt` for text.
- PATCH over a nullable column uses `Option<Option<T>>` with `#[serde(default, deserialize_with = "double_option")]`: absent keeps the value, `null` clears it, a value sets it.
- Query structs are all `Option` fields; defaults come from methods (`query.page()`), and limits are `validator` ranges or `clamp` with `MAX_`/`DEFAULT_` constants.

### gRPC

Proto fields are strings and `i32`s. `request.rs` turns them into domain types first thing in the handler, returning `Status::invalid_argument` with the field name:

```rust
let req = request.into_inner();
let project_id = parse_id::<ProjectId>(&req.project_id, "project_id")?;
let parent_id = parse_optional_id::<CategoryId>(req.parent_id.as_deref(), "parent_id")?;
let status = parse_status(req.status)?; // i32 -> ProductStatus enum
```

## Outputs

- REST always answers with the `Response<T>` envelope (`data`, `meta`, `timestamp`) through `Response::ok(data, meta)` or `Response::created(data)`. Lists put pagination in `Meta`.
- gRPC answers with the generated `<Verb><Noun>Response`.
- Conversions are `From` / `TryFrom` impls in `mapping.rs` (service) or next to the DTO (gateway).
- Data from another service that doesn't parse (`upstream::parse::id`, `parse::time`) is a broken upstream: an `anyhow` error, so a 500, never a 400.

## Repositories

- Take typed ids and `…Params`; return `<Area>Result<T>`.
- `get` returns `Option<T>`; `delete` returns `bool`. The handler decides whether `None` / `false` means a not-found error.
- The repository is the only layer that knows which constraint a write hit, so it turns known violations into domain errors itself:

```rust
.map_err(|err| {
    if is_unique_violation(&err) {
        ProjectsError::SubdomainTaken { subdomain: input.subdomain.clone() }
    } else {
        err.into()
    }
})?;
```

- Multi-row writes that must succeed together run in one transaction inside one repository method (`create_with_assets`).

## Errors

### One enum per slice

```rust
//! Catalog's domain codes, sent as `{"code": ...}` in status details.

#[derive(Debug, thiserror::Error, Serialize)]
#[serde(tag = "code", content = "details", rename_all = "SCREAMING_SNAKE_CASE")]
pub enum CatalogError {
    #[error("category not found")]
    CategoryNotFound,

    #[error("slug \"{slug}\" is already taken")]
    SlugTaken { slug: String },
}

impl rpc::RpcDomainError for CatalogError {
    fn grpc_code(&self) -> Code {
        match self {
            Self::CategoryNotFound => Code::NotFound,
            Self::SlugTaken { .. } => Code::AlreadyExists,
        }
    }
}
```

- Always `thiserror`. Don't hand-write `code()`, `message()` and `details()` matches.
- The `#[error]` text is the English fallback message; the `code` is what clients branch on.
- The status mapping is an exhaustive `match` with no `_` arm, so a new variant can't ship without a status.
- HTTP slices implement `web::ApiError` (`fn status(&self) -> StatusCode`) instead; cross-cutting codes live in `web::CommonError`.

### Internal errors

- Anything the caller can't act on (database down, bad upstream data) is `anyhow::Error`.
- It is logged and reported once, where it becomes a response: `rpc::internal("Failed to get category")` in gRPC, `AppError::internal` in HTTP. The caller sees only an opaque `INTERNAL_ERROR`.
- Don't log and then also return the same error; that reports it twice.

```rust
let category = self
    .category_repo
    .get(project_id, category_id)
    .await
    .map_err(rpc::internal("Failed to get category"))?
    .ok_or(CatalogError::CategoryNotFound)?;
```

### Errors from another service

A gateway maps the codes it documents with a `from_status` per slice, and sends anything else through `upstream::unexpected`, which becomes a 500 and is not reported twice.

### `expect`

Only on an invariant that can't fail, with the reason as the message:

```rust
// Serializing a derived enum of plain data can't fail.
serde_json::to_value(&err).expect("RpcDomainError serializes to JSON")
```
