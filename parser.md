# parser (src)

Path: `src/parser.rs`

## Table of Contents

* [struct OutputParser](#struct-OutputParser)
* [fn new](#fn-new)
* [fn parse](#fn-parse)

## Public Items

### struct OutputParser

#### Definition

```rust
pub struct OutputParser {
    rules: Option<ParseRules>,
    table_formats: HashMap<String, TableFormat>,
}
```

### fn new

#### Definition

```rust
    pub fn new(action: &Action, table_formats: HashMap<String, TableFormat>) -> Self {
        let rules = match action {
    // ... function body
}
```

### fn parse

#### Definition

```rust
    pub fn parse(&self, output: &str, action: &Action) -> Result<Value> {
        if let Some(rules) = &self.rules {
    // ... function body
}
```

