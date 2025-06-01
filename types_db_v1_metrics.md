# metrics (src/types/db/v1)

Path: `src/types/db/v1/metrics.rs`

## Table of Contents

* [struct Metric](#struct-Metric)

## Public Items

### struct Metric

#### Definition

```rust
pub struct Metric {
    pub id: i64,
    pub app_id: Option<i64>,
    pub metric_name: String,
    pub metric_value: f64,
    pub labels: Option<Value>,
    pub timestamp: Option<NaiveDateTime>,
```

