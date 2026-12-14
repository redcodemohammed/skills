# Anti-patterns

What to avoid in Rust code, each with a short before and after. The first group was found in Shopzoon; the rest are common Rust traps.

## Swallowing errors with `let _ =`

A cleanup that fails silently leaves orphaned objects nobody hears about.

```rust
// Before
let _ = self.s3.delete_object(&model.object_key).await;

// After
if let Err(err) = self.s3.delete_object(&model.object_key).await {
    tracing::warn!(error = %err, key = %model.object_key, "failed to delete rejected upload");
}
```

`let _ =` is fine only where failure truly doesn't matter, such as loading an optional `.env` file.

## Strings standing in for enums

```rust
// Before
const PRODUCT_ASSET_KINDS: &[&str] = &["image", "video", "model_3d"];
if !PRODUCT_ASSET_KINDS.contains(&kind) { return Err(..) }

// After
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum AssetKind { Image, Video, Model3d }
```

A closed set of values is an enum. Parse the string once at the edge; past it, the compiler checks every use.

## Long positional argument lists

```rust
// Before
repo.list(project_id, parent_id, search, published, page, page_size).await

// After
repo.list(ListCategoriesParams { project_id, parent_id, search, published, page, page_size }).await
```

More than about four arguments, or two of the same type next to each other, means a `…Params` struct. Don't silence `clippy::too_many_arguments`; fix it.

## Copy-pasted twins

Two near-identical functions are fine. The third copy gets pulled into a generic helper or a shared crate.

## `match` just to rethrow

```rust
// Before
match self.repo.list(params).await {
    Ok((items, total)) => { /* ... */ }
    Err(err) => Err(rpc::internal("Failed to list categories")(err)),
}

// After
let (items, total) =
    self.repo.list(params).await.map_err(rpc::internal("Failed to list categories"))?;
```

## Commented-out code

Delete it. Git keeps the history.

## `use` in the middle of a file

All imports go at the top. A file that wants a second import block halfway down is two modules.

## Ignored warnings

CI runs `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` and `cargo test`. `#[allow(...)]` needs a comment saying why, and is never the fix for a design smell.

## IDE files in git

`.idea/`, `.vscode/` and similar go in `.gitignore`.

## `.clone()` to quiet the borrow checker

```rust
// Before
fn total(items: Vec<Item>) -> i64 { items.iter().map(|i| i.price).sum() }
let sum = total(cart.items.clone());

// After
fn total(items: &[Item]) -> i64 { items.iter().map(|i| i.price).sum() }
let sum = total(&cart.items);
```

Borrow when you only read, move when you're done with it. Cloning cheap handles (`Arc`, tonic clients, `Copy` ids) is fine. Don't reach for `Rc`/`Arc`/`Box` where a reference or an owned value works; `Arc` is for shared state like `AppState`.

## `unwrap`, `expect` and `panic!` outside tests

```rust
// Before
let id: ProjectId = req.project_id.parse().unwrap();

// After
let id = parse_id::<ProjectId>(&req.project_id, "project_id")?;
```

Libraries in `crates/` never panic on input; they return `Result`. The only exception is `expect` on an invariant, with the reason.

## Manual index loops

```rust
// Before
let mut ids = Vec::new();
for i in 0..categories.len() { ids.push(categories[i].id); }

// After
let ids: Vec<_> = categories.iter().map(|category| category.id).collect();
```

Don't `collect()` just to iterate again; pass the iterator on.

## `if`/`else if` chains on one value

```rust
// Before
if status == "draft" { .. } else if status == "published" { .. } else { .. }

// After
match status {
    ProjectStatus::Draft => ..,
    ProjectStatus::Published => ..,
    ProjectStatus::Archived | ProjectStatus::Suspended => ..,
}
```

`match` on an enum is exhaustive: adding a variant breaks the build where it must be handled.

## `String` where `&str` will do

Take `&str` when the function only reads the text. Take `String` when it stores it (constructors like `fn new(base_url: String)`), so the caller decides whether to clone.

## Bool flags that switch behaviour

```rust
// Before
repo.usage(project_id, true)

// After
repo.usage(project_id, UsageScope::ReadyOnly)
```

A `bool` argument is unreadable at the call site. Use an enum, or two functions.
