# vm (src/cpi)

Path: `src/cpi/vm.rs`

## Table of Contents

* [enum CpiCommandType](#enum-CpiCommandType)

## Public Items

### enum CpiCommandType

#### Definition

```rust
pub enum CpiCommandType {
    #[serde(rename = "create_vm")]
    CreateVM {
        guest_id: String,
        memory_mb: i32,
        os_type: String,
        resource_pool: String,
        datastore: String,
        vm_name: String,
        cpu_count: i32,
    },
    #[serde(rename = "delete_vm")]
    DeleteVM {
        vm_name: String,
    },
    #[serde(rename = "has_vm")]
    HasVM {
        vm_name: String,
    },
    ConfigureNetworks {
        vm_name: String,
        network_index: i32,
        network_type: String,
    },
    CreateDisk {
        size_mb: i32,
        disk_path: String,
    },
    AttachDisk{
        vm_name: String,
        controller_name: String,
        port: i32,
        disk_path: String,
    },
    DeleteDisk{
        vm_name: String,
        disk_path: String,
    },
    DetachDisk{
        vm_name: String,
        controller_name: String,
        port: i32,
    },
    HasDisk{
        vm_name: String,
        disk_path: String,
    },
    #[serde(rename = "set_vm_metadata")]
    SetVMMetadata{
        vm_name: String,
        key: String,
    // ... additional implementation
}
```

