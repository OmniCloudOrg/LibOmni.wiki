# region (src/types/db/v1)

Path: `src/types/db/v1/region.rs`

## Table of Contents

* [struct Region](#struct-Region)

## Public Items

### struct Region

#### Definition

```rust
pub struct Region {
    pub id: i64,
    pub name: String,
    pub provider: i64, // enum in DB: 'kubernetes' or 'custom'
    pub created_at: DateTime<Utc>,
}
```

