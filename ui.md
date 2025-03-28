# ui (src)

Path: `src/ui.rs`

## Table of Contents

* [struct PremiumUI](#struct-PremiumUI)
* [fn new](#fn-new)
* [fn display_welcome](#fn-display_welcome)
* [fn create_spinner](#fn-create_spinner)
* [fn create_progress_bar](#fn-create_progress_bar)
* [fn deploy_with_progress](#fn-deploy_with_progress)

## Public Items

### struct PremiumUI

#### Definition

```rust
pub struct PremiumUI {
    pub term: Term,
    pub multi_progress: MultiProgress,
    pub theme: ColorfulTheme,
    pub api_client: ApiClient,
}
```

### fn new

#### Definition

```rust
    pub fn new() -> Self {
        Self {
    // ... function body
}
```

### fn display_welcome

#### Definition

```rust
    pub fn display_welcome(&self) -> Result<()> {
        self.term.clear_screen()?;
```

### fn create_spinner

#### Definition

```rust
    pub fn create_spinner(&self, message: &str) -> Spinner {
        Spinner::with_timer(Spinners::Dots12, message.into())
    }

    pub fn create_progress_bar(&self, len: u64, message: &str) -> ProgressBar {
    // ... function body
}
```

### fn create_progress_bar

#### Definition

```rust
    pub fn create_progress_bar(&self, len: u64, message: &str) -> ProgressBar {
        let pb = self.multi_progress.add(ProgressBar::new(len));
```

### fn deploy_with_progress

#### Definition

```rust
    pub fn deploy_with_progress(&self, steps: u64) -> Result<()> {
        let pb = self.create_progress_bar(steps, "Deploying to cloud");
```

