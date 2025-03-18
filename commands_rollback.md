# rollback (src/commands)

Path: `src/commands/rollback.rs`

## Table of Contents

* [async fn rollback_interactive](#async-fn-rollback_interactive)

## Public Items

### async fn rollback_interactive

#### Definition

```rust
    pub async fn rollback_interactive(&self) -> Result<()> {
        let versions = vec![
            "v1.2.3 (Current)",
            "v1.2.2 (2 days ago)",
            "v1.2.1 (5 days ago)",
            "v1.2.0 (1 week ago)",
        ];
```

