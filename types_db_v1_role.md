# role (src/types/db/v1)

Path: `src/types/db/v1/role.rs`

## Table of Contents

* [struct Role](#struct-Role)

## Public Items

### struct Role

#### Definition

```rust
pub struct Role {
    pub id: i64,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub description: Option<String>,
```

