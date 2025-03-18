# models (src)

Path: `src/models.rs`

## Table of Contents

* [struct ComponentStatus](#struct-ComponentStatus)

## Public Items

### struct ComponentStatus

#### Definition

```rust
pub struct ComponentStatus {
    #[tabled(rename = "Component")]
    pub name: String,
    #[tabled(rename = "Status")]
    pub status: String,
    #[tabled(rename = "Replicas")]
    pub replicas: String,
    #[tabled(rename = "CPU")]
    pub cpu: String,
    #[tabled(rename = "Memory")]
    pub memory: String,
}
```

