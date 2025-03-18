# container (src/cpi)

Path: `src/cpi/container.rs`

## Table of Contents

* [enum CpiCommandType](#enum-CpiCommandType)
* [struct Container](#struct-Container)
* [struct ContainerList](#struct-ContainerList)
* [struct CpiCommand](#struct-CpiCommand)
* [struct CpiApi](#struct-CpiApi)

## Public Items

### enum CpiCommandType

#### Definition

```rust
pub enum CpiCommandType {
    #[serde(rename = "create_container")]
    CreateContainer {
        image: String,
        name: String,
        ports: Vec<String>,
        env: HashMap<String, String>,
    },
    #[serde(rename = "delete_container")]
    DeleteContainer {
        name: String,
    },
    #[serde(rename = "start_container")]
    StartContainer {
        name: String,
    },
    #[serde(rename = "stop_container")]
    StopContainer {
        name: String,
    },
    #[serde(rename = "restart_container")]
    RestartContainer {
        name: String,
    },
    #[serde(rename = "inspect_container")]
    InspectContainer {
        name: String,
    },
    #[serde(rename = "list_containers")]
    ListContainers,
}
```

### struct Container

#### Definition

```rust
pub struct Container {
    pub id: String,
    pub state: String,
    pub image: String,
    pub name: String,
}
```

### struct ContainerList

#### Definition

```rust
pub struct ContainerList {
    pub containers: Vec<Container>,
}
```

### struct CpiCommand

#### Definition

```rust
pub struct CpiCommand {
    pub config: String,
}
```

### struct CpiApi

#### Definition

```rust
pub struct CpiApi {
    cmd: CpiCommand,
```

