# config (src/commands)

Path: `src/commands/config.rs`

## Table of Contents

* [async fn config_view](#async-fn-config_view)
* [async fn config_edit](#async-fn-config_edit)
* [async fn config_reset](#async-fn-config_reset)

## Public Items

### async fn config_view

#### Definition

```rust
    pub async fn config_view(&self) -> Result<()> {
        let mut spinner = self.create_spinner("Loading configuration...");
```

### async fn config_edit

#### Definition

```rust
    pub async fn config_edit(&self) -> Result<()> {
        println!("\n{}", style("✏️  Edit Configuration").cyan().bold());
```

### async fn config_reset

#### Definition

```rust
    pub async fn config_reset(&self) -> Result<()> {
        let confirm = Confirm::with_theme(&self.theme)
            .with_prompt("⚠️  Are you sure you want to reset configuration to defaults?")
            .default(false)
            .interact()?;
```

