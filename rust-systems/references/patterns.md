# Patterns

The idioms to reach for. Most are already how Shopzoon is written.

## Newtypes and typed ids

Wrap a primitive when mixing it up would be a bug: `Unid<Product>` instead of `Uuid`, `Slug` instead of `String`. A newtype that validates in its constructor (`Slug::normalize`) means every value of it is valid.

## Enums for domain states

Model states as enums, with data on the variants that need it:

```rust
pub enum ProjectStatus { Draft, Published, Archived, Suspended }

pub enum Upload {
    SinglePut { url: String },
    Multipart { upload_id: String, parts: Vec<PartUrl> },
}
```

Illegal states (a multipart upload with no `upload_id`) can't be built.

## Traits for what may be swapped

Define a small trait when a dependency has, or will soon have, a second implementation, or tests need a fake:

```rust
//! Where theme templates come from.
pub trait TemplateLoader: Send + Sync {
    /// The template's source, or `None` when no template has that name.
    fn load_template(&self, template_name: &str) -> Option<String>;
}
```

Hold it as `Arc<dyn TemplateLoader>` in state, or a generic `T: TemplateLoader` when it is on a hot path. Don't make a trait for a type that has one implementation and no tests needing a fake.

## `Result` and `Option` combinators

```rust
value.map(str::trim).filter(|s| !s.is_empty()).ok_or_else(|| Status::invalid_argument("name is required"))
value.map(parse_status).transpose()   // Option<Result<T>> -> Result<Option<T>>
values.into_iter().map(parse).collect::<Result<Vec<_>, _>>()  // stops at the first error
```

`?` for propagation, `let ... else` for early returns:

```rust
let Some(domain) = DomainError::of(&status) else {
    return unexpected(status);
};
```

## Iterators

Prefer a chain to a loop that pushes. Group with `entry().or_default()`:

```rust
let mut by_category: HashMap<CategoryId, Vec<Asset>> = HashMap::new();
for asset in assets {
    by_category.entry(asset.category_id).or_default().push(asset);
}
```

A plain `for` loop is fine when it has side effects or reads more clearly than the chain.

## Ownership in signatures

- Read only: `&T`, `&str`, `&[T]`.
- Keeps it: `T`, `String`, `Vec<T>`.
- Consumes `self` for conversions (`into_inner`, `From`).
- Destructure params structs at the top of the function (`let ListProductsParams { project_id, .. } = params;`) so every field is used or visibly ignored.

## `From` / `TryFrom` for conversions

One impl per direction, in `mapping.rs`. `?` then converts errors for free, and call sites read `Project::try_from(proto)?`.

## Exhaustive `match`

No `_` arm on your own enums, so adding a variant shows every place that must handle it.

## Tests

- Unit tests in a `#[cfg(test)] mod tests` at the bottom of the file, named after the behaviour (`internal_errors_hide_the_cause`).
- Integration tests that need Postgres read the URL from an env var and skip with a notice when it is unset, so `cargo test` passes everywhere.
- Test through the public API, the way callers use it: call the gRPC handler, not the repository's internals.
