# push (src/commands)

Path: `src/commands/push.rs`

## Table of Contents

* [async fn push_interactive](#async-fn-push_interactive)

## Public Items

### async fn push_interactive

#### Definition

```rust
    pub async fn push_interactive(&self) -> Result<()> {
        let tag: String = Input::with_theme(&self.theme)
            .with_prompt("Enter image tag")
            .default("latest".into())
            .interact_text()?;
```

