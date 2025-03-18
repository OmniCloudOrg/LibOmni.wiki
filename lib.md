# lib (src)

Path: `src/lib.rs`

## Table of Contents

* [mod cpi](#mod-cpi)
* [mod parser](#mod-parser)
* [mod prelude](#mod-prelude)

## Public Items

### mod cpi

#### Definition

```rust
pub mod cpi;
```

### mod parser

#### Definition

```rust
pub mod parser;
```

### mod prelude

#### Definition

```rust
pub mod prelude {

    use crate::cpi::container::CpiCommandType as ContainerCommand;
    use crate::cpi::vm::CpiCommandType as VMCommandType;
```

