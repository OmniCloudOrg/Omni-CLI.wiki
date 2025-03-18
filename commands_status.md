# status (src/commands)

Path: `src/commands/status.rs`

## Table of Contents

* [async fn status_interactive](#async-fn-status_interactive)

## Public Items

### async fn status_interactive

#### Definition

```rust
    pub async fn status_interactive(&self) -> Result<()> {
        let mut spinner = self.create_spinner("Fetching application status...");
```

