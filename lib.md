# lib (src)

Path: `src/lib.rs`

## Module Documentation

# LibOmni - Core OmniCloud Library

LibOmni defines the core types, structures, and utilities used throughout the OmniCloud platform.
This includes types for database models, API responses, volume management, and other shared structures.
These types are used across the platform to ensure consistency and type safety.

## Main Modules

- [`types`] - Core type definitions for the platform
- [`db`] - Database-related types and models
- [`volume`] - Volume management types and enums
- [`auth`] - Authentication and authorization types

## Table of Contents

* [mod types](#mod-types)
* [mod prelude](#mod-prelude)

## Public Items

### mod types

#### Definition

```rust
pub mod types;

// Re-export commonly used types for convenience
pub use types::db;
pub use types::volume;

// Re-export authentication types at the top level for easier access
pub use types::db::auth;

// Re-export database v1 types for convenient access
pub use types::db::v1;

// Volume types that are commonly used
pub use types::volume::{Volume, VolumeMetadata, VolumeStatus, AccessMode};

// Platform types
pub use types::db::v1::platform::Platform;
pub use types::db::v1::user::{User, UserMeta, UserPii, UserSession};
pub use types::db::v1::app::{App, AppWithInstanceCount, AppWithInstances};
pub use types::db::v1::instance::Instance;
pub use types::db::v1::region::Region;

// Authentication and authorization
pub use types::db::auth::{AuthConfig, Claims};

// Logging - Re-export chrysalis for logging convenience
pub use chrysalis_rs as omni_log;

/// Prelude module containing the most commonly used types and traits.
/// 
/// This module is intended to be glob-imported to bring the most essential
/// LibOmni types into scope quickly.
pub mod prelude {
    pub use crate::auth::{AuthConfig, Claims};
    pub use crate::volume::{Volume, VolumeStatus, AccessMode};
    pub use crate::{Platform, User, App, Instance, Region};
    pub use crate::types::db::v1::app::{AppWithInstanceCount, AppWithInstances};
    pub use crate::types::db::v1::user::{UserMeta, UserPii, UserSession};
```

### mod prelude

#### Definition

```rust
pub mod prelude {
    pub use crate::auth::{AuthConfig, Claims};
    pub use crate::volume::{Volume, VolumeStatus, AccessMode};
    pub use crate::{Platform, User, App, Instance, Region};
    pub use crate::types::db::v1::app::{AppWithInstanceCount, AppWithInstances};
    pub use crate::types::db::v1::user::{UserMeta, UserPii, UserSession};
```

#### Documentation

Prelude module containing the most commonly used types and traits.  This module is intended to be glob-imported to bring the most essential LibOmni types into scope quickly.

